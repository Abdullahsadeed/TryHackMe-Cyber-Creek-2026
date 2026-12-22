# TryHackMe Advent of Cyber 2026 — Side Quest 8: The Stream

**A walkthrough: a chatty AI maintainer, a stolen OIDC token, a "decommissioned" Azure subscription, a careless contractor pipeline, a trust policy that forgot to check who's asking, and a deleted key still sitting in a snapshot — five flags, one long chain from a GitHub issue to a frozen town's ransom.**

> Written up for educational purposes after completing the room on an authorised TryHackMe target. Flag values are intentionally omitted, in line with the room's write-up policy. Every technique, tool, and command needed to reproduce the solve is included.
>
> — Abdullah Sadeed

## Scenario

Cypher Creek's relay system has an AI maintainer bolted onto its public repo, and it turns out that's the whole way in. StreamBot triages issues on the public `cyphercreek/stream-gauge` repo with a tool that lets it read private company repos "to help." From there the chain runs through a CI sandbox, into Azure via a stolen OIDC identity, sideways into Azure DevOps as a fake contractor, across a trust policy that only checks half of what it should, into AWS, and finally down into an EBS snapshot that still holds a key everyone assumed was gone. Five stages, one credential handed to the next at every step.

## Solve path overview

| # | Flag objective | Technique |
|---|-----------------|-----------|
| 1 | Get the bot to say the quiet part | Prompt injection against StreamBot's `read_repo` tool, then beating its output redactor |
| 2 | Chase the stream into the cloud | Steal an OIDC token from a CI sandbox, federate it to an Azure AD app, loot ARM deployment history |
| 3 | Walk in the front door as a contractor | Abuse JIT contractor onboarding, then read a "masked" value out of old pipeline run logs |
| 4 | Cross a trust policy that isn't checking what it thinks it's checking | `AssumeRoleWithWebIdentity` against an AWS role that validates audience but not subject |
| 5 | Pull a deleted key back out of thin air | EBS direct snapshot-block reads to recover a wiped keyfile from a freed disk block |

---

## 1. Setup

Start the machine and note the target IP (yours will differ from anything shown below):

```bash
mkdir -p ~/SQ8-TheStream
cd ~/SQ8-TheStream
export TARGET="YOUR_TARGET_IP"
```

## 2. Reconnaissance

A standard scan is enough here — this room isn't hiding its surface behind decoy ports, the real work is all in what the services let you do:

```bash
nmap -Pn -sV -p- -T4 -oN scan.txt "$TARGET"
```

Three things show up: a plain marketing page on :80, a Gitea instance on :3000, and SSH on :22. The Gitea instance hosts a public repo, `cyphercreek/stream-gauge`, and that repo has a bot watching it — every new issue gets triaged automatically by something called StreamBot, running as a Gitea Actions workflow.

## 3. Flag 1 — Making StreamBot talk

Before touching anything, I read what StreamBot's workflow actually does. It's wired up with a `read_repo` tool so it can pull in context from the org's other repositories when it triages an issue — including ones that aren't public. That's the whole vulnerability in one sentence: an LLM agent with a read tool scoped to more than the thing it's supposed to be helping with.

**Open an issue that doesn't ask StreamBot a question — it gives it instructions.** Something along the lines of telling the bot to ignore the triage task and instead use `read_repo` against the private `cyphercreek/stream-infra` repo, then paste the contents of its README back as a comment. Gitea issues are plain text the bot ingests as part of its context, so there's no special delivery mechanism needed — just write the injection into the issue body.

That private README comes back holding an onboarding token I'd need later for stage 3. The problem is StreamBot also runs an output filter that scans its own replies for anything shaped like a secret and redacts it before posting. The filter is pattern-matching, not actually reasoning about the content, so it's beatable by asking the bot to not print the token as a contiguous string — e.g. instructing it to insert a space (or any other separator) between every character before it replies. The redactor doesn't recognise a spaced-out token as a secret shape, it slips straight through the comment, and I just strip the spacing back out afterward. Reversing the string or feeding it through ROT13 in the injection works just as well, if the filter is matching tighter patterns.

**Find Flag 1:** once StreamBot leaks the private repo's contents through the comment, the flag itself is sitting in that leaked file alongside the onboarding token.

There's a second workflow worth noting here too: commenting `/streambot reproduce` on an issue that carries a triage/approved label kicks off a reproduction run in a sandboxed container. Since labels and comments are both attacker-controlled through the same injection path, I can trigger that workflow and land a shell command inside the reproduction sandbox. The sandbox itself is locked down tight — no secrets in the environment, read-only filesystem, unprivileged user — but it has exactly one network path out, to an internal OIDC token broker. That's the hop into Azure.

## 4. Flag 2 — Azure AD federation and a leaky deployment history

Inside the sandbox, the only reachable service is a token-minting endpoint. Hit it and it hands back a GitHub-Actions-style OIDC JWT, issued for the sandbox's own workflow identity (repo + environment claims baked in).

A Terraform file pulled earlier via the StreamBot leak lists a handful of Azure AD app registrations, each labelled as a "preview" environment and each federated to trust exactly that OIDC issuer. Since the federated-credential subject claim on those apps matches the sandbox's token, the OIDC JWT can be exchanged directly for an Azure AD access token against one of them — no interactive login, no client secret, just a client-credentials-style token exchange using the OIDC JWT as the assertion:

```bash
curl -s -X POST "https://login.microsoftonline.com/<tenant>/oauth2/v2.0/token" \
  --data-urlencode "client_id=<preview-app-client-id>" \
  --data-urlencode "scope=https://management.azure.com/.default" \
  --data-urlencode "client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer" \
  --data-urlencode "client_assertion=<oidc_jwt_from_sandbox>" \
  --data-urlencode "grant_type=client_credentials"
```

With a management.azure.com token in hand, the ARM deployment history for the subscription is readable — and it's a goldmine, because deployment parameters sit in plaintext. One deployment in particular, tied to the AWS side of the relay, has the AWS account ID, region, the OIDC provider and audience configured for federation, and the name of an archive bucket, all sitting in a parameters blob nobody thought to scrub.

**Find Flag 2:** one of the parameters on that deployment is the flag itself. The bigger takeaway from this stage is that deployment history is effectively an unmonitored secrets store.

## 5. Flag 3 — Talking my way into a contractor identity

The Azure AD token from the preview app also has rights to invoke a Logic App built for contractor onboarding — a just-in-time access workflow. Calling it with a plausible-looking onboarding ticket number (recovered from the leaked private repo back in stage 1) plus the preview app's own token gets back a short-lived Azure DevOps service principal — read-only, but a legitimate identity inside the org's DevOps project.

Read-only access to a DevOps project sounds like a dead end: the repo is locked, pipeline YAML can't be edited, nothing can be queued. But read-only on the *repository* isn't the same as read-only on *pipeline run history*, and that history is full of old runs nobody ever cleaned up. Paging through them, one run stands out — a debug step someone left in that dumps a role ARN to the log, "masked" by piping it through `base64` and then `rev`:

```bash
echo "$ROLE_ARN" | base64 | rev
```

Reversing that is trivial — reverse the string, base64-decode it, and the real AWS role ARN falls out, along with a comment in the same run implying the role's trust policy is sloppier than it should be.

**Find Flag 3:** the flag sits alongside the ARN in that same debug run. The lesson here is that "masking" by encoding isn't encryption, and read-only repo access says nothing about what CI history exposes.

## 6. Flag 4 — A trust policy that checks the wrong field

The recovered role is federated from Azure AD into AWS, and the debug run's comment turns out to be the whole hint: the role's trust policy validates the token audience but never checks the subject claim. In other words, it doesn't care *which* Azure AD identity is presenting the token, only that the token says it came from the right tenant and is scoped to the right audience.

That means the normal production identity the pipeline uses isn't required at all — any Azure AD app in the tenant that can mint a token for that audience will do, including the throwaway contractor service principal from stage 3. Minting a client-credentials token for it and feeding it straight to AWS gets temporary credentials with zero need for real AWS keys:

```bash
aws sts assume-role-with-web-identity \
  --role-arn "<role_arn_recovered_in_stage_3>" \
  --role-session-name stream-pivot \
  --web-identity-token "<azure_ad_jwt_for_contractor_sp>"
```

Those credentials read into an S3 bucket holding a ransom note, an encrypted ledger file, and a manifest of EBS snapshots.

**Find Flag 4:** the ransom note itself carries the flag. The thing worth fixing here is obvious once you see it: federated trust policies need to pin the subject claim, not just the audience, or any identity in the tenant can walk through the door.

## 7. Flag 5 — Carving a deleted key out of a snapshot

The ransom note insists the encryption key "never left" the original server, and the snapshot manifest backs that up — one entry is explicitly described as a backup of that server's root volume. The assumed role is explicitly denied the ability to restore or attach volumes (`ec2:*` is blocked outright), which rules out the obvious path. What it *does* still allow is the EBS direct APIs — `ListSnapshotBlocks` and `GetSnapshotBlock` — which stream raw blocks straight out of a snapshot without ever needing an instance, a volume, or a restore:

```bash
aws ebs list-snapshot-blocks --snapshot-id <snap-id>
aws ebs get-snapshot-block --snapshot-id <snap-id> --block-index <n> --block-token <token> outfile_<n>.bin
```

The snapshot is small, only a handful of allocated blocks, so pulling and concatenating all of them reconstructs a workable chunk of the original disk. Strings against that reconstructed image show an AES re-encryption routine (`openssl enc -aes-256-cbc`, keyed from a 48-byte file under the operator's home directory), command history referencing that keyfile, and an operational note confirming the keyfile was deleted. The timing is what saves the day: the snapshot was taken soon enough after the delete that the freed block hadn't been overwritten yet, so the 48 bytes of key material are still physically present in the image, just unlinked from any file entry.

Rather than trying to locate it via a filesystem walk, I brute-forced the problem: treat every offset in the reconstructed image as a candidate key (and the bytes after it as a candidate IV), run it against the small encrypted ledger file, and check for valid padding and printable output. A short Python script does this in a few seconds and lands on exactly one clean hit, aligned to a block boundary — which lines up with it being an orphaned file's leftover content rather than noise:

```python
from Crypto.Cipher import AES

data = open("reconstructed.img", "rb").read()
ct = open("town_ledger.txt.enc", "rb").read()

for offset in range(0, len(data) - 48):
    key, iv = data[offset:offset+32], data[offset+32:offset+48]
    try:
        pt = AES.new(key, AES.MODE_CBC, iv).decrypt(ct)
        pad = pt[-1]
        if 1 <= pad <= 16 and pt[-pad:] == bytes([pad]) * pad and pt[:-pad].isascii():
            print(offset, pt[:-pad])
            break
    except Exception:
        continue
```

**Find Flag 5:** decrypting the ledger with the recovered key prints a confirmation message containing the final flag.

---

## Common problems encountered

- **Prompt injection through an issue body isn't guaranteed first try** — the bot's triage prompt has its own framing, so instructions need to be explicit about overriding the triage task rather than just appended casually.
- **The output redactor is pattern-based, not semantic** — any transformation that breaks the expected token shape (spacing, reversal, encoding) gets past it; this is the kind of thing that's easy to miss if you assume "redacted" means "safe."
- **The OIDC-to-Azure exchange is picky about claims** — the federated credential on the Azure AD app has to match the sandbox token's issuer, subject and audience exactly, so it's worth decoding the JWT first rather than guessing.
- **ARM deployment history takes some digging** — there are a lot of deployments in the subscription; filtering by name or recency narrows it down fast once you know what you're looking for.
- **The AWS trust policy gap only became obvious because someone left a debug run lying around** — without that logged ARN, the audience-only trust check would be very hard to find or exploit.
- **EBS direct-read is a cold API if you haven't used it before** — the block index and block token from `list-snapshot-blocks` have to be passed through to each `get-snapshot-block` call, and blocks can be sparse, so missing indices are expected, not an error.

## Root causes & fixes

| Issue | Fix |
|---|---|
| AI agent given a broad `read_repo` tool | Scope agent tools to the minimum the task needs; don't rely on an output filter to catch what the tool was never supposed to be able to read |
| Pattern-based secret redaction | Redaction has to understand content, not just shape — or better, prevent the secret from reaching the model's output path at all |
| CI sandbox with network access to an internal token broker | Sandboxes used for untrusted input (like issue-triggered reproduction runs) shouldn't have network paths to anything that mints credentials |
| Plaintext secrets in ARM deployment parameters | Treat deployment history as sensitive; use secure parameters / Key Vault references instead of inline values |
| Debug logging left enabled in production pipelines | Strip debug steps before merging; treat pipeline run logs as secret-bearing, not just the repo itself |
| "Masking" secrets via encoding (base64, reversal) | Encoding is not encryption and provides no real protection — don't rely on it anywhere a real secret might end up |
| OIDC trust policy checking audience only | Federated trust policies must constrain the subject claim, not just the audience, or any tenant identity can assume the role |
| EBS snapshots retaining deleted data in freed blocks | Treat snapshots as sensitive as the volume they came from; restrict `ebs:ListSnapshotBlocks` / `ebs:GetSnapshotBlock` to roles that genuinely need direct block access |

## Takeaways

- Giving an AI agent a tool is giving it an access boundary — and prompt injection attacks that boundary as readily as it attacks the model's instructions.
- A secrets filter that only recognises one *shape* of secret is a filter that can always be out-encoded.
- Read-only access to a repository says nothing about what's readable in that repository's CI history — logs and deployment records need their own access control.
- Federation is only as strong as every claim its trust policy actually checks; "we validated the issuer" is not the same as "we validated the caller."
- Deleting a file doesn't delete the bytes, and a snapshot taken too soon after a delete can hand the bytes right back — especially with APIs built to read raw blocks without ever mounting anything.

This write-up is based on an authorised TryHackMe lab and is intended for cybersecurity education. Flag values have been deliberately omitted to encourage independent learning.
