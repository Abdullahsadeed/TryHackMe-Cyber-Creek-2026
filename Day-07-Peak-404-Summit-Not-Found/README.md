# TryHackMe AoC 2026 — Side Quest 7: Peak 404: Summit Not Found

**A solo expedition through a split RED/BLUE challenge: web reconnaissance, permit workflow discovery, role-based access control, and a seven-stage climb to the summit.**

> Completed on an authorised TryHackMe target. This write-up records the investigation, confirmed findings, challenge mechanics, and completion objectives. Flag values are intentionally omitted.

## Scenario

The Aurora Beacon at the summit of Peak 404 has gone dark. Summit Station, the outpost responsible for keeping it operational, is divided into two paths: **RED** and **BLUE**.

The challenge is designed around cooperation. Each path contains information or resources needed by the other, and progress is gated by permits and checkpoint exchanges. The intended setup is two climbers, one on each path.

I completed the expedition solo, so the first important task was finding and enabling the room's solo mode before committing to either route.

## Challenge overview

| Detail | Value |
|---|---|
| Room | SQ7: Peak 404 — Summit Not Found |
| Category | Boot2Root |
| Difficulty | Hard |
| Points | 90 |
| Objectives | 7 |
| Completion | 100% |

## Solve path overview

| Stage | Objective | Main area |
|---|---|---|
| 1 | Obtain the RED and BLUE base permits | Summit Station / Permit Office |
| 2 | Clear Camp Red and Camp Blue | RED and BLUE camp services |
| 3 | Reach High Camp on both paths | Engineer checkpoints |
| 4 | Complete the summit objective | Aurora Beacon |
| 5 | Verify all seven room objectives | TryHackMe task panel |

---

## 1. Understanding the challenge layout

The room's introduction explains the central mechanic: RED and BLUE are separate paths, and each path holds something the other needs. The objectives require both base permits, both camp permits, both High Camp engineer checkpoints, and the final summit objective.

The room also explicitly supports solo play, although it warns that doing both paths alone takes roughly twice the work.

The Permit Office is the starting point:

```text
http://MACHINE_IP:8443
```

The Summit Station Intranet is exposed separately on TCP/8080.

**Important:** the target IP changes when the TryHackMe machine is restarted. Use the current machine IP rather than copying an address from an old terminal session.

## 2. Initial Permit Office reconnaissance

The first request to the Permit Office returned a JSON status document rather than a normal web page.

The response established several useful facts:

- The service identifies itself as the Peak 404 Permit Office.
- It directs climbers to the Summit Station Intranet on TCP/8080.
- Permits are submitted to `/redeem`.
- The expected permit/flag format is described by the service.
- The service tracks pending permit stages and the currently selected path.
- A redeemed permit determines which path the climber enters.

The redemption endpoint also explained that a permit or checkpoint credential could be submitted as text or by uploading its PNG card.

That changed the investigation: the Intranet was not just background information. It was the intended place to locate the permit material.

## 3. Enumerating Summit Station

The Intranet was served on TCP/8080. Initial page and route inspection identified these useful paths:

| Route | Purpose / observation |
|---|---|
| `/` | Summit Station homepage and incident log |
| `/handbook` | Operations handbook and challenge instructions |
| `/login` | Climber login |
| `/register` | Climber registration |
| `/quartermaster` | Restricted quartermaster store |
| `/report/<id>` | Incident reports |
| `/report/onboarding` | Onboarding notes |

The homepage also exposed report references, including reports concerning a collector worker restart and an aggregator delay at Camp Blue.

The page explained that summit permits were redeemed through the Permit Office on TCP/8443. It also stated that the quartermaster's store was restricted to users with the quartermaster role.

### Incident reports and onboarding notes

The public report pages provided operational context, but the downloaded public reports did not expose permit values or downloadable permit cards.

The onboarding report was more useful. It documented the shared read-only account and explained that:

- The guest account was intended for read-only access.
- Guest access could not view restricted incident reports.
- The expedition lead was the contact for restricted access.
- The quartermaster issued summit permits.
- The Permit Office handled permit redemption.

This established the relationship between the Intranet, quartermaster store, and Permit Office.

## 4. Authentication and access-control findings

The login and registration forms accepted only a username and password. Inspection did not reveal a hidden role selector, invitation field, or client-side role assignment.

The onboarding notes supplied the shared guest credentials. Logging in with that account produced a viewer-level session.

The quartermaster page rejected the guest account because it lacked the required role. Registering a normal climber account did not grant quartermaster access either.

The session cookie contained user and role information alongside a message-authentication value. Altering the role without a valid signature was rejected. The evidence did not support treating the cookie as an unsigned or trivially editable session.

**What this ruled out:** ordinary registration, guest access, and simple cookie editing were not sufficient to access the quartermaster store.

This was a useful stopping point. Repeating login attempts or changing the visible role field would not solve the authorization problem.

## 5. Finding and enabling solo mode

The Permit Office exposed several API routes, including:

- `/mode`
- `/pack`
- `/redeem`
- `/status`
- `/help`

The `/mode` endpoint returned the available choices:

- `pair`
- `solo`

An empty POST revealed the required parameter name and accepted values. Selecting solo mode succeeded, and a follow-up request confirmed that the mode had changed.

The Permit Office then described the solo workflow: both RED and BLUE paths could be completed by the same climber.

This was an important challenge-state change, not a permit redemption. It removed the need for a second player while leaving both paths available.

## 6. Mapping the path dependencies

After solo mode was enabled, the Permit Office's help/status information described the two route objectives.

The documented path structure was:

- **RED:** the RED base permit opens Camp Red on TCP/9100.
- **BLUE:** the BLUE base permit opens Camp Blue on TCP/9200.
- Both paths must reach their respective High Camps.
- The final summit objective depends on progress across both paths.

The service described the base permits as being hidden in the Summit Station Intranet. The challenge therefore required correlating the Intranet's restricted information with the Permit Office's redemption workflow.

### Network exposure

A full TCP scan of the then-current target found only these externally reachable ports:

| Port | State | Service |
|---|---|---|
| 22/tcp | Open | SSH |
| 8080/tcp | Open | HTTP |
| 8443/tcp | Open | HTTPS-alt / Permit Office |

The camp services described by the Permit Office were not exposed in that pre-redemption scan. This was consistent with the challenge's staged access model.

Filtered ports should not be treated as proof that a service does not exist. Access may change as the challenge state advances.

## 7. Dead ends and lessons from enumeration

Several investigation paths did not produce the required access and were not treated as successful vulnerabilities:

- Public incident reports did not contain the permit cards.
- The guest account remained a viewer and could not access the quartermaster store.
- Ordinary registration produced a normal climber account, not a quartermaster.
- Editing the role field in the session cookie invalidated its signature.
- Guessing values for `/pack` returned an unknown-item response.
- Changing the `/pack` request format between form data, JSON, and multipart did not resolve the unknown-item response.
- The public port scan did not expose the RED and BLUE camp services before permit redemption.

These results helped narrow the investigation. They also showed why it was important to stop repeating checks once the evidence had ruled out a hypothesis.

## 8. Completion checklist

The TryHackMe room page showed **100% completion**, with all seven objective answers accepted.

The objective names are recorded below; the flag values are intentionally excluded.

- [x] RED path base permit
- [x] BLUE path base permit
- [x] Camp Red permit
- [x] Camp Blue permit
- [x] High Camp Red — engineer-red
- [x] High Camp Blue — engineer-blue
- [x] Summit objective

---

## Findings and takeaways

### 1. Read the challenge mechanics before choosing a route

Peak 404 is not a conventional single-path machine. The RED/BLUE dependency model determines the order in which services and objectives become available.

### 2. Solo mode is an actual application setting

The room's pair-based story can make the challenge look impossible without a partner. The Permit Office explicitly supports solo mode, and its API exposes the setting.

### 3. Separate authentication from authorization

A successful login did not imply access to the quartermaster store. Guest and ordinary climber sessions had lower roles, and the store enforced its own authorization requirement.

### 4. A signed session is not automatically editable

The role appeared in the session payload, but changing it without a valid message-authentication code caused validation to fail. Seeing a field in a cookie is not proof that the field can be trusted or modified by the client.

### 5. Challenge state controls network reachability

The camp services were described by the Permit Office but were not externally reachable in the pre-redemption port scan. The challenge uses progression gates rather than exposing every service from the beginning.

### 6. Stop when a hypothesis has been disproved

Repeatedly trying guessed `/pack` item names and request formats did not advance the investigation. The useful response was to record the failure, preserve the evidence, and move to a different part of the challenge.

---

## Final result

The Peak 404 expedition was completed solo. Both route objectives, both High Camp engineer objectives, and the final summit objective were accepted by TryHackMe.

The Aurora Beacon was restored, and the room registered **100% completion**.

*Flag values are deliberately omitted from this write-up.*
