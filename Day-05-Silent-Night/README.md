# TryHackMe AoC 2026 — Side Quest: Silent Night

**A walkthrough: Windows memory forensics, DLL proxy analysis, weak RSA key recovery, TLS decryption, and RC4 decryption.**

> Written up for educational purposes after completing the challenge on an authorised TryHackMe target. The final flag and the recovered flag-derived key material are intentionally omitted. Machine-specific values are included only where they are useful to reproduce the investigation.

## Scenario

The investigation combines a Windows memory image with a packet capture. The objective is to identify suspicious activity on the endpoint, recover the cryptographic material needed to inspect an encrypted network exchange, and use the recovered evidence to understand what was transferred.

The useful artefacts are:

- A Windows memory image: `memory.mem`
- A packet capture: `capture.pcapng`
- A suspicious process named `DepotView.exe`
- An application-local `version.dll`
- A TLS connection to `silent-night.thm`

## Solve path overview

| # | Stage | Technique |
|---|-------|-----------|
| 1 | Establish the forensic environment | Identify the memory image, PCAP, and available tools |
| 2 | Find the suspicious process | Volatility process enumeration and module inspection |
| 3 | Investigate the DLL proxy | Dump the application-local DLL and inspect its PE metadata, imports, exports, and strings |
| 4 | Recover the first cryptographic component | Inspect the process environment and reverse the DLL's XOR routine |
| 5 | Identify the encrypted network exchange | Follow the relevant TCP stream and inspect the TLS handshake |
| 6 | Recover the TLS private key | Extract the certificate public key and factor the weak RSA modulus |
| 7 | Decrypt the TLS session | Configure TShark with the recovered RSA private key |
| 8 | Recover the application data | Extract the HTTP response and decode the RC4-encrypted content |

---

## 1. Establishing the forensic environment

The investigation was performed from the TryHackMe AttackBox. The two main artefacts were stored under `~/transfer`.

```bash
ls -lh ~/transfer/
```

Confirm that the tools needed for the investigation are available:

```bash
vol -h
tshark --version
openssl version
python3 --version
```

The memory image is several gigabytes, so avoid dumping entire processes or large memory regions unless necessary. Large dumps can fill the AttackBox filesystem and interrupt later analysis.

## 2. Finding the suspicious process

Start by listing processes from the memory image:

```bash
vol -f ~/transfer/memory.mem windows.pslist
```

The process of interest was `DepotView.exe`, running under the logged-in user's context.

Use the process listing and command-line information to establish its PID and executable path:

```bash
vol -f ~/transfer/memory.mem windows.pslist
vol -f ~/transfer/memory.mem windows.cmdline
```

Then inspect its loaded DLLs:

```bash
vol -f ~/transfer/memory.mem windows.dlllist --pid <PID>
```

The important observation was that the process had loaded two copies of `version.dll`:

- An application-local copy from the `DepotView` application directory.
- The legitimate Windows copy from the system directory.

This is consistent with DLL proxying or DLL sideloading. A program may load a DLL from its own directory before the normal system copy, allowing an application-local DLL to intercept exported functions.

Check the loader's module lists as well:

```bash
vol -f ~/transfer/memory.mem windows.ldrmodules --pid <PID>
```

The application-local DLL appeared in the loader's lists, alongside the genuine system DLL. This established that the local DLL was loaded into the suspicious process.

## 3. Dumping and inspecting the application-local DLL

Use the virtual address/object information reported by `windows.dlllist` to dump the application-local DLL:

```bash
vol -f ~/transfer/memory.mem -o ~/transfer/dumped \
  windows.dumpfiles --virtaddr <DLL_OBJECT_OFFSET>
```

List the resulting files:

```bash
ls -lh ~/transfer/dumped/
```

Identify the dumped DLL and inspect its file type and strings:

```bash
file <DUMPED_DLL>
strings -a <DUMPED_DLL> | less
strings -el <DUMPED_DLL> | less
```

For PE metadata and imports/exports, use a PE inspection tool if available. The relevant findings were:

- The file was a 64-bit Windows DLL.
- It exported the normal `version.dll` functions:
  - `GetFileVersionInfoSizeW`
  - `GetFileVersionInfoW`
  - `VerQueryValueW`
- It imported Windows APIs used to locate and load the genuine system DLL and resolve its exports.
- It contained the string `DEPOT_SESSION`.
- It contained the resource-query path `\StringFileInfo\040904b0\DepotToken`.
- It contained a short static byte sequence that was later used by an XOR decoding routine.

These findings indicate that the DLL acts as a proxy for the genuine Windows `version.dll`, while adding custom behaviour to one specific version-resource query.

## 4. Understanding the DLL's XOR routine

The DLL first locates the genuine system `version.dll`, loads it, and resolves the original exported functions. Its wrapper around `VerQueryValueW` checks whether the caller is querying:

```text
\StringFileInfo\040904b0\DepotToken
```

When that particular resource value is requested, the DLL reads an environment variable named:

```text
DEPOT_SESSION
```

It validates the environment-variable length and uses its bytes to decode a static 23-byte blob. The operation is repeating-key XOR:

\[
P[i] = C[i] \oplus K[i \bmod |K|]
\]

Where:

- \(P\) is the decoded output.
- \(C\) is the static byte sequence embedded in the DLL.
- \(K\) is the environment-variable value.
- \(|K|\) is the length of that value.

The environment variable can be inspected with Volatility:

```bash
vol -f ~/transfer/memory.mem windows.envars --pid <PID>
```

Filter the output for the relevant variable:

```bash
vol -f ~/transfer/memory.mem windows.envars --pid <PID> \
  | grep -i DEPOT_SESSION
```

The value itself is intentionally not reproduced in this write-up because it contributes to the final flag material.

### Reproducing the XOR operation

After extracting the 23-byte blob from the dumped DLL and recovering the environment-variable value from the process, the decoding operation can be reproduced with Python:

```python
blob = bytes.fromhex("<23-byte-blob-hex>")
key = b"<DEPOT_SESSION_VALUE>"

decoded = bytes(
    value ^ key[index % len(key)]
    for index, value in enumerate(blob)
)

print(decoded)
```

The resulting bytes provide the first cryptographic component needed later. The decoded value is deliberately omitted.

A useful distinction during this stage: the DLL's output buffer was not necessarily populated in the memory snapshot. The presence of the environment variable and the decoder logic establishes how the value is produced, but a zero-filled output buffer alone does not prove that the function had already executed.

## 5. Identifying the relevant TLS stream

Next, inspect the packet capture:

```bash
tshark -r ~/transfer/capture.pcapng -q -z conv,tcp
```

Search for the challenge hostname and relevant TLS handshakes:

```bash
tshark -r ~/transfer/capture.pcapng \
  -Y 'tls.handshake.extensions_server_name == "silent-night.thm"' \
  -T fields \
  -e frame.number -e ip.src -e tcp.srcport \
  -e ip.dst -e tcp.dstport -e tcp.stream
```

The relevant connection was TCP stream `84`, between the client and the server at `192.168.1.141:443`.

Inspect the stream's TLS handshake:

```bash
tshark -r ~/transfer/capture.pcapng \
  -Y 'tcp.stream == 84 && tls' \
  -T fields \
  -e frame.number -e ip.src -e tcp.srcport \
  -e ip.dst -e tcp.dstport \
  -e tls.handshake.type \
  -e tls.handshake.version \
  -e tls.handshake.extensions_server_name
```

The handshake identified:

- Server name: `silent-night.thm`
- TLS version: TLS 1.2
- ALPN: `http/1.1`
- Cipher suite: `TLS_RSA_WITH_AES_128_GCM_SHA256`

The key detail is the RSA key-exchange cipher suite. With this key exchange, the server's RSA private key can be used to decrypt the captured ClientKeyExchange and derive the TLS session keys. This differs from ephemeral Diffie–Hellman key exchange, where the server's long-term RSA private key alone would not be sufficient to decrypt a recorded session.

## 6. Extracting the server certificate

Identify the server certificate in the handshake. In this capture, the certificate was present in frame `14240`.

Extract its DER-encoded certificate:

```bash
tshark -r ~/transfer/capture.pcapng \
  -Y 'frame.number == 14240 && tls.handshake.type == 11' \
  -T fields -e tls.handshake.certificate 2>/dev/null \
  | tr -d '\r\n' \
  | xxd -r -p > ~/transfer/silent-night.der
```

Inspect the certificate:

```bash
openssl x509 -inform DER \
  -in ~/transfer/silent-night.der \
  -noout -subject -issuer -dates -text
```

The certificate contained a 1024-bit RSA public key. A 1024-bit RSA modulus is obsolete and should not be considered secure. In this challenge, the weak key size made the modulus factorable.

Extract the public key:

```bash
openssl x509 -inform DER \
  -in ~/transfer/silent-night.der \
  -pubkey -noout > ~/transfer/server-public.pem
```

Inspect the public-key modulus:

```bash
openssl rsa -pubin -in ~/transfer/server-public.pem \
  -text -noout
```

## 7. Recovering the RSA private key

The RSA modulus was weak enough to factor using Fermat factorisation. Fermat's method is effective when the two prime factors are close to one another.

For an RSA modulus:

\[
n = p \times q
\]

Fermat's method searches for integers \(a\) and \(b\) such that:

\[
n = a^2 - b^2 = (a-b)(a+b)
\]

Therefore:

\[
p = a-b,\qquad q = a+b
\]

The following Python script demonstrates the factorisation method. It reads the modulus from the extracted certificate public key and searches for the factors:

```python
from math import isqrt
from cryptography.hazmat.primitives.serialization import load_pem_public_key
from cryptography.hazmat.primitives import serialization

with open("/root/transfer/server-public.pem", "rb") as f:
    public_key = load_pem_public_key(f.read())

numbers = public_key.public_numbers()
n = numbers.n
e = numbers.e

a = isqrt(n)
if a * a < n:
    a += 1

while True:
    b2 = a * a - n
    b = isqrt(b2)

    if b * b == b2:
        p = a - b
        q = a + b
        if p * q == n:
            break

    a += 1

print("p =", hex(p))
print("q =", hex(q))
print("Verified:", p * q == n)
```

If the `cryptography` package is unavailable, the same approach can be implemented using a big-integer library or a short pure-Python script. The important verification is that the two recovered factors multiply back to the certificate's modulus.

Calculate the private exponent using the RSA private-key relation:

\[
d \equiv e^{-1} \pmod{\lambda(n)}
\]

where:

\[
\lambda(n) = \operatorname{lcm}(p-1,q-1)
\]

A Python implementation can calculate the private exponent and construct a PEM-encoded RSA private key:

```python
from math import gcd, lcm
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization

# Insert the two factors recovered by Fermat factorisation.
p = int("<FACTOR_P>", 16)
q = int("<FACTOR_Q>", 16)

n = p * q
e = 65537
lam = lcm(p - 1, q - 1)
d = pow(e, -1, lam)

private_numbers = rsa.RSAPrivateNumbers(
    p=p,
    q=q,
    d=d,
    dmp1=d % (p - 1),
    dmq1=d % (q - 1),
    iqmp=pow(q, -1, p),
    public_numbers=rsa.RSAPublicNumbers(e, n),
)

private_key = private_numbers.private_key()

with open("/root/transfer/server.key", "wb") as f:
    f.write(private_key.private_bytes(
        encoding=serialization.Encoding.PEM,
        format=serialization.PrivateFormat.TraditionalOpenSSL,
        encryption_algorithm=serialization.NoEncryption(),
    ))

print("Private key written.")
```

On Python versions without `math.lcm`, calculate the least common multiple as:

```python
lam = ((p - 1) // gcd(p - 1, q - 1)) * (q - 1)
```

Validate the generated key:

```bash
openssl rsa -in ~/transfer/server.key -check -noout
```

The certificate's public modulus and the generated private key's modulus must match. If they do not, the recovered factors or key construction are incorrect.

## 8. Decrypting the TLS stream with TShark

TShark accepts an RSA private key through the `tls.keys_list` preference. The preference format is:

```text
IP,port,protocol,key-file
```

For this capture, use the server address, port, protocol, and recovered private-key path:

```bash
tshark -r ~/transfer/capture.pcapng \
  -o 'tls.keys_list:192.168.1.141,443,http,/root/transfer/server.key,' \
  -o 'tls.debug_file:/root/transfer/tls-debug.log' \
  -Y 'tcp.stream == 84' \
  -V > ~/transfer/tls-decrypted.txt 2>&1
```

The trailing comma is intentional. It separates the key-file field from the optional password field.

Check the output for decrypted HTTP content:

```bash
grep -Ei 'GET /|HTTP/1\.[01]|manifest|decrypted' \
  ~/transfer/tls-decrypted.txt
```

Then extract the HTTP request and response fields directly:

```bash
tshark -r ~/transfer/capture.pcapng \
  -o 'tls.keys_list:192.168.1.141,443,http,/root/transfer/server.key,' \
  -Y 'tcp.stream == 84 && http' \
  -T fields \
  -e frame.number \
  -e http.request.method \
  -e http.request.uri \
  -e http.response.code \
  -e http.file_data
```

The decrypted exchange contained a request for:

```text
GET /manifest/latest
```

The server returned a JSON manifest. Its relevant fields identified:

- The cipher: `rc4`
- The key description: `depot token`
- The encoding: `hex`
- A hexadecimal ciphertext field named `sealed`

The ciphertext and the full recovered key material are not reproduced here.

## 9. Decoding the RC4-protected application data

The manifest established that the `sealed` value was hexadecimal data encrypted with RC4. The key was the cryptographic component recovered from the DLL analysis.

RC4 is a stream cipher. Its key-scheduling algorithm (KSA) initializes and permutes a 256-byte state array. Its pseudo-random generation algorithm (PRGA) then generates a keystream, which is XORed with the ciphertext to recover the plaintext.

The following is a standalone Python implementation. Insert the recovered key and the hexadecimal ciphertext from the decrypted manifest when reproducing the challenge:

```python
key = b"<RECOVERED_KEY_MATERIAL>"
ciphertext = bytes.fromhex("<SEALED_HEX_VALUE>")

# RC4 Key-Scheduling Algorithm (KSA)
S = list(range(256))
j = 0

for i in range(256):
    j = (j + S[i] + key[i % len(key)]) % 256
    S[i], S[j] = S[j], S[i]

# RC4 Pseudo-Random Generation Algorithm (PRGA)
i = 0
j = 0
plaintext = bytearray()

for byte in ciphertext:
    i = (i + 1) % 256
    j = (j + S[i]) % 256
    S[i], S[j] = S[j], S[i]

    keystream_byte = S[(S[i] + S[j]) % 256]
    plaintext.append(byte ^ keystream_byte)

print(plaintext.decode(errors="replace"))
```

The decoded plaintext completes the challenge's cryptographic chain. The final flag is intentionally excluded from this write-up.

---

## Investigation notes and common pitfalls

### Volatility output and memory-dump size

A process or VAD dump can be much larger than expected. Check free space before dumping:

```bash
df -h
```

Do not use a small `--maxsize` value expecting Volatility to truncate a large VAD automatically. In this investigation, the VAD dump was skipped because the selected VAD exceeded the configured maximum size.

### YARA-related warnings

Warnings about unavailable `yara` or `yara_x` Python modules affect YARA-dependent Volatility plugins. They do not, by themselves, explain failures in unrelated plugins such as `windows.dumpfiles` or `windows.vadinfo`.

### TLS key preference syntax

The TLS key-list preference must be supplied in the correct comma-separated format. An incorrectly quoted or malformed entry can result in no decryption even when the private key is valid.

After generating the private key, verify that its modulus matches the certificate before troubleshooting TShark.

### RSA key exchange matters

A server RSA private key can decrypt a captured TLS 1.2 session when the handshake uses RSA key exchange. It does not provide the same capability for sessions negotiated with ephemeral Diffie–Hellman key exchange, such as DHE or ECDHE.

### RC4 is obsolete

RC4 is cryptographically broken and should not be used in modern applications. Its presence in the manifest was useful for identifying the final decryption step, not an endorsement of the cipher.

## Takeaways

- **Memory images can expose process secrets.** Environment variables and other process memory can retain sensitive material that is not obvious from files on disk.
- **DLL proxying deserves scrutiny.** An application-local DLL with the same name as a Windows system DLL can forward legitimate exports while adding custom behaviour.
- **A certificate is not the private key.** The certificate exposed the RSA public modulus; the weak modulus made it possible to recover the private key in this challenge.
- **TLS decryption depends on the negotiated key exchange.** The RSA key-exchange cipher suite made the recovered server private key useful against the recorded session.
- **Protocol metadata can reveal the next step.** Once the HTTP response was decrypted, the manifest identified the application-layer cipher, encoding, and encrypted field.
- **Cryptographic stages can be linked across artefacts.** The memory image supplied key material, while the packet capture supplied the encrypted data and the metadata needed to interpret it.

---

*Challenge completed in an authorised TryHackMe environment. The final flag and the recovered flag-derived key material have been deliberately omitted.*
