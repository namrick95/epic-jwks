# Connecting a Genesys Cloud Agentic Virtual Agent to Epic: sandbox account and backend app setup

**Author:** Nathan Hamrick · **Last tested:** December 2026, against Epic's public FHIR sandbox (fhir.epic.com) and Genesys Cloud prod (us-east-1)

**Use this when** you want a demo or lab where a Genesys Cloud agentic virtual agent (AVA) reads and writes real Epic data through Epic's FHIR APIs. You don't need a customer's Epic instance, Epic's approval or a paid Epic program. Everything below runs against Epic's free public sandbox and its synthetic test patients.

---

## How the pieces fit together

```
Patient ⇄ Genesys Web Messenger ⇄ AVA ⇄ Function Data Action ⇄ Epic FHIR APIs
                                        (signs in as your registered backend app)
```

- **The Epic "app" is a registration, not software.** On fhir.epic.com it's a client ID, a list of allowed APIs and a public key. It tells Epic who is calling and what that caller may do. Nothing runs inside it, and no traffic passes through it.
- **The Function Data Action is the piece in the middle.** It signs a JWT with your private key, swaps it for an Epic access token, calls the FHIR API and hands a trimmed result back to the AVA.
- **The AVA never signs in to Epic itself.** Its tools are the Data Actions.

> **Why a Function Data Action?** Epic backend apps authenticate with a **signed JWT** (`private_key_jwt`), and new apps must publish their public key at a JWK Set URL. A standard Genesys web services Data Action can send a client ID and secret, but it can't sign a JWT. So you need a Function Data Action, or a small service you host in between.

---

## Before you start

- A Genesys Cloud org with **AI Studio / Virtual Agent** and **Function Data Actions** enabled
- Somewhere public to host one small JSON file over HTTPS. GitHub Pages is fine for the sandbox.
- `openssl` and Python 3 on your machine
- About 1–2 hours, most of it waiting for Epic's sandbox to sync

---

## Step 1: Create your Epic on FHIR account

1. Sign up at **https://fhir.epic.com** with your Genesys email.
2. **Expect an approval email.** Genesys already has an organization account on Epic on FHIR. Signing up with a Genesys address adds you to it, and the org administrator has to approve you. The "Log in to Epic on FHIR" link in that email is for the administrator. It doesn't mean you need an Epic instance.
3. Ask the Genesys org admin to approve you. While you're talking to them, ask whether a reusable backend app or key setup already exists.

**Personal account vs the Genesys org account:**

| | Personal account | Genesys org account |
|---|---|---|
| Sandbox testing | Fine, and no wait for approval | Fine |
| Giving a client ID to a customer | **Don't.** The app belongs to you, not Genesys. | **Required.** The client ID stays with Genesys. |

If you start on a personal account to save time, register the app again under the Genesys org before any customer requests your client ID. Use the same API list and a **new** key pair.

---

## Step 2: Generate a key pair and JWK Set

Epic checks your JWT signatures against a public key it downloads from your **JWK Set URL**.

```bash
mkdir epic-keys && cd epic-keys
openssl genrsa -out private-key.pem 2048
chmod 600 private-key.pem
```

Build the JWK Set file from the public key (requires `pip install cryptography`):

```python
# make_jwks.py: writes public/jwks.json and prints the key ID (kid)
import base64, hashlib, json, os
from cryptography.hazmat.primitives import serialization

def b64u(b): return base64.urlsafe_b64encode(b).rstrip(b"=").decode()
def int_b64u(i): return b64u(i.to_bytes((i.bit_length() + 7) // 8, "big"))

key = serialization.load_pem_private_key(open("private-key.pem", "rb").read(), password=None)
pub = key.public_key().public_numbers()
jwk = {"kty": "RSA", "n": int_b64u(pub.n), "e": int_b64u(pub.e)}
kid = b64u(hashlib.sha256(json.dumps(jwk, separators=(",", ":"), sort_keys=True).encode()).digest())
jwk.update({"kid": kid, "alg": "RS384", "use": "sig"})

os.makedirs("public", exist_ok=True)
json.dump({"keys": [jwk]}, open("public/jwks.json", "w"), indent=2)
print("kid:", kid)
```

- **`private-key.pem` never leaves your control.** Don't put it in a repo, email or chat. Add `*.pem` to `.gitignore`.
- **`public/jwks.json` is safe to publish.** That's the point of it: a public key can only *verify* signatures.

---

## Step 3: Host the JWK Set

The quickest option is GitHub Pages:

1. Create a **public** repo, for example `epic-jwks`, and upload **only** `jwks.json` to its root.
2. Go to **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. Check that `https://<github-user>.github.io/epic-jwks/jwks.json` returns the JSON and your `kid`.

**Gotchas:**
- **The first Pages deploy can sit "Queued" for 10–25 minutes.** While you wait, you can use the raw URL, which works as soon as the file is uploaded: `https://raw.githubusercontent.com/<user>/epic-jwks/main/jwks.json`. Switch to the Pages URL later. Epic lets you change the JWK Set URL.
- **Include `https://`** when you paste the URL into Epic.

**Security:** anyone who can edit that repo could swap in their own key and pose as your app. A personal GitHub account with two-factor authentication on is fine for the sandbox. For a customer environment, host the JWK Set somewhere Genesys owns, and keep the private key in a secret store.

---

## Step 4: Register a backend app on fhir.epic.com

Go to **Build Apps → Create** and fill in:

| Field | Value | Why |
|---|---|---|
| Application audience | **Backend Systems** | No patient or clinician signs in, and you don't need a redirect URL |
| Use case | **General** | The other choices are for CMS payer and prior-authorization rules |
| Incoming APIs | Only the APIs you'll call (lists below) | The customer's Epic team reviews this list. Keep it minimal. |
| SMART on FHIR version | **R4** | Most APIs are R4. STU3-only APIs such as `$find` and `$book` still work with this setting. |
| SMART scope version | **SMART v1** | Gives scopes like `system/Patient.read`. Tested and working. |
| FHIR ID generation scheme | **Use Unconstrained FHIR IDs** | Sandbox IDs, especially proposed-appointment IDs, are longer than 64 characters |
| Non-production JWK Set URL | Your URL from Step 3 | |
| Production JWK Set URL | Leave blank | |

Click **Save**. **Don't mark the app "Ready for Production."** Doing so locks the API list.

### Which APIs to select

Choose the exact versions named below. The picker lists several versions of most APIs.

> **Note:** These are example API sets for three common use cases: verifying a patient, finding a doctor and booking an appointment. Select only the ones your use case needs, and add others from the Epic catalog as required.

**Patient verification (every use case)**
- `Patient.$match (Patient Match) (R4)`
- `Patient.Read (Demographics) (R4)`

**Find a doctor**
- `Practitioner.Search (Organizational Directory) (R4)`
- `PractitionerRole.Search (Organizational Directory) (R4)`
- `Location.Search (Organizational Directory) (R4)`

**Book an appointment**
- `Appointment.Search (Appointments) (R4)`
- `Appointment.$find (STU3)`
- `Appointment.$book (STU3)`

Copy the **non-production client ID** from the app page.

---

## Step 5: Wait for the sandbox to sync, then confirm it

- **New app:** for roughly 15–30 minutes, token requests return `invalid_client`. That's normal.
- **Adding APIs to an existing app:** sometimes this shows up within minutes, and sometimes it gets stuck for an hour or more.

**Check the token, not the UI.** The token response includes a `scope` field, such as `system/Patient.read system/Appointment.read …`. If an API you added is missing from `scope`, the change hasn't reached Epic yet, even if the app page shows it as selected. Its calls will return **403 `insufficient_scope`**.

**If an API change stays stuck:** create a second backend app with the full API list and the same JWK Set URL. A fresh app activated in about 15 minutes in testing, while the original app's update took far longer.

---

## Step 6: Get a token and test a call

Sandbox endpoints:

| | URL |
|---|---|
| Token | `https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token` |
| FHIR R4 | `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4` |
| FHIR STU3 (`$find`, `$book`) | `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/STU3` |

The JWT must have:
- `alg` **RS384**, with your `kid` in the header
- `iss` and `sub` both set to your client ID
- `aud` set to the **exact token URL**
- a unique `jti`
- `exp` **no more than 5 minutes** in the future

```python
# test_epic.py (pip install pyjwt cryptography requests)
import json, time, uuid, jwt, requests

CLIENT_ID = "<non-production client ID>"
KID = "<kid from make_jwks.py>"
BASE = "https://fhir.epic.com/interconnect-fhir-oauth"
TOKEN_URL = f"{BASE}/oauth2/token"

now = int(time.time())
assertion = jwt.encode(
    {"iss": CLIENT_ID, "sub": CLIENT_ID, "aud": TOKEN_URL, "jti": str(uuid.uuid4()),
     "iat": now, "nbf": now, "exp": now + 240},
    open("private-key.pem").read(), algorithm="RS384", headers={"kid": KID, "typ": "JWT"})

tok = requests.post(TOKEN_URL, data={
    "grant_type": "client_credentials",
    "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    "client_assertion": assertion}).json()
print("scope:", tok.get("scope") or tok)

# Patient.$match: both onlyCertainMatches and the phone 'use' are required
body = {"resourceType": "Parameters", "parameter": [
    {"name": "resource", "resource": {"resourceType": "Patient",
        "name": [{"family": "Lopez", "given": ["Camila"]}], "birthDate": "1987-09-12",
        "telecom": [{"system": "phone", "value": "469-888-8888", "use": "home"}]}},
    {"name": "onlyCertainMatches", "valueBoolean": True}]}
r = requests.post(f"{BASE}/api/FHIR/R4/Patient/$match", json=body,
                  headers={"Authorization": f"Bearer {tok['access_token']}",
                           "Accept": "application/fhir+json"})
print(r.status_code, json.dumps(r.json())[:500])
```

A working setup returns one match for Camila Lopez, with FHIR ID `erXuFYUfucBZaryVksYEcMg3`.

---

## Step 7: Wire it into Genesys Cloud

### Function Data Actions

> **Note:** You don't need to build these by hand. Drop this Markdown file into Cursor, then ask Cursor to create the Function Data Actions in your Genesys Cloud org through an MCP harness connected to that org. Give it your Epic client ID, key ID (`kid`) and the location of your private key, and tell it which tools your AVA needs.

- Write one function per tool, for example search clinics, providers at clinic, verify patient, find open slots and book.
- Each function should:
  1. sign the JWT
  2. cache the Epic token for about 4–5 minutes
  3. make the FHIR call
  4. return a **flat, trimmed** result, such as `count` plus a short list of names and IDs. Don't return raw FHIR bundles to the AVA. They waste context and confuse the model.
- Store the **private key in the integration's credentials**, never in the AVA's instructions, the function code or a repo.
- **Once a Data Action is published, you can't change its input schema.** To add an input, create a new action (for example `…_v2`) and point the AVA at it.

---

## References

- Epic on FHIR: https://fhir.epic.com (Build Apps, API specifications, sandbox test patients)
- Epic backend OAuth guide: https://fhir.epic.com/Documentation?docId=oauth2&section=BackendOAuth2Guide
- Epic sandbox test patients: https://fhir.epic.com/Documentation?docId=testpatients
- open.epic developer resources: https://open.epic.com/DeveloperResources
- Genesys: Call Agentic Virtual Agent action: https://help.genesys.cloud/articles/call-agentic-virtual-agent-action/
- Genesys: Connect agentic virtual agents to Architect flows: https://help.genesys.cloud/articles/connect-agentic-virtual-agents-to-architect-virtual-agent-flows/
