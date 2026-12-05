## [lockerless.com - your secret box](https://www.lockerless.com/)

Lockerless is Trusted single-use box for encrypted messages. 
the motto is: 
+ "Disposable Safe"
+ "Single-Use Vault"
+ "Your secret box"


Considering these impressions, **"Single-Use Vault"** may be the best choice if the emphasis is on strong security and the idea of each message being as secure as valuables in a bank vault. However, if the company wants to stress the temporary and disposable nature of the service more, **"Disposable Safe"** might be a better fit. **"One-Time Safe"** strikes a balance between the two and might be chosen if a compromise between security and disposability is desired. 

## Lockerless in the Heyasa ecosystem

Lockerless is the one place where Heyasa projects **fetch, store and share secrets**:
LLM provider API keys for [oqllm](https://github.com/oqllm), device and service
credentials shared across the [tellmesh](https://github.com/tellmesh) mesh, and
passwords people send each other once. Other projects lease a secret from here
instead of keeping their own vault.

| Repository | Role |
| --- | --- |
| [credential-vault](https://github.com/lockerless/credential-vault) | Core: `wellmanifest.secrets/envelope/v1` AES-256-GCM envelope and origin-bound `credential-lease.v1`, in JavaScript, Python and PHP |
| [lockerless-com](https://github.com/lockerless/lockerless-com) | lockerless.com: hosted vault, one-time share links, service tokens, REST, A2A agent; the `lockerless` command (`packages/cli`: CLI, MCP stdio, login, `lockerless import`, the one door for existing credentials) |
| [lockerless-py](https://github.com/lockerless/lockerless-py) | Python library: contract client, A2A client, URI Bus handlers (`proc://lockerless/*`, used by urtlog) and `lockerless-scan`, which turns keys found on a machine into records: `lockerless-scan \| lockerless import --file -` |
| [getv](https://github.com/lockerless/getv) | Environment and profile secret manager |
| [twinerd-browser-vault](https://github.com/lockerless/twinerd-browser-vault) | Browser credential vault |
| [llm-account-inventory](https://github.com/lockerless/llm-account-inventory), [llm-account-tool](https://github.com/lockerless/llm-account-tool) | Discovery and inventory of LLM accounts and keys |
| [clonerd-accounts](https://github.com/lockerless/clonerd-accounts) | Account credentials for clonerd workspaces |
| [tellmesh-passwords](https://github.com/lockerless/tellmesh-passwords) | Mesh password sharing for tellmesh |

**Sign-in** comes from [personauth.com](https://github.com/personauth) (OAuth 2.1 + PKCE for
the web, RFC 8628 device login for the CLI and agents). **One contract** drives every
interface, following [wellmanifest/nl-api-llm](https://github.com/wellmanifest/nl-api-llm)
and [wellmanifest/nl-dsl-llm](https://github.com/wellmanifest/nl-dsl-llm): the website,
REST, CLI, MCP, A2A and the URI Bus all call the same operations.

```
oqllm ─┐                    ┌─ REST /api/v1, /internal/vault/{id}/lease
tellmesh ─┼─ lease a key ──> lockerless.com ─┼─ MCP tools, A2A agent, proc://lockerless/*
agents ─┘                    └─ credential-vault core (envelope + lease)
                 sign-in: personauth.com
```

## LockerLess?

LockerLess is a user-friendly SaaS platform offering secure, encrypted communication and file exchange, with end-to-end encryption to ensure that messages and attachments can only be accessed by intended recipients. Users can conveniently encrypt their content on any device via a web interface or mobile app, share it through a secure link, and recipients can securely decrypt the message and files in the LockerLess securebox using a decryption key or password.

## How it works?
LockerLess is a SaaS (Software as a Service) platform designed for secure, encrypted communications with exchange files.
It provides users with a way to send messages and attachments that are protected with end-to-end encryption, ensuring that only the intended recipients can access and read them. 

Using LockerLess would typically involve either a web-based interface or a mobile app where users can create a message, 
attach any files if needed, and then encrypt the entire package with a simple "copy-paste/share" mechanism. Here’s how it would work across devices and get back the secure link (url).
Recipients of the secure link can then access the LockerLess securebox, where they will be able to decrypt the message and download any attachments using a decryption key or a password.

This process ensures that sensitive information remains confidential from the moment it's sent to when it's received.

1. **On a Computer:**
   - Access the LockerLess web platform.
   - Write your message and attach files.
   - Click on "Encrypt" to secure the content.
   - The service generates a secure link.
   - Copy the link and paste it into an email, chat, or any other form of communication.

2. **On a Mobile Device:**
   - Open the LockerLess app.
   - Enter your message and attach files directly from your device's storage.
   - Tap "Encrypt" and wait for the service to create a secure, shareable link.
   - Share the link via SMS, messaging apps, or email using the built-in share options in your device.



## Mission

Our mission at Lockerless is to provide top-notch, trustworthy encrypted messaging solutions. 
We are committed to enhancing communication security and confidentiality, ensuring your messages stay between you and your intended recipients.


## Vision

Our vision is to become the global leader in single-use trusted boxes for encrypted messages. 
We envision a digitally secure world where every message transferred is encrypted and kept safely, providing peace of mind to our users.


## Strategy

Our strategy involves four major thrusts: 


+ We will invest in advanced encryption technology and innovative security features, constantly enhancing our product.
+ We will form strategic alliances with top tech companies to increase our reach and adapt to the latest technologies.
+ Expand into new markets domestically and internationally, making our solutions accessible globally.
+ Continually improve the user experience, making our products seamless and easily integrated into other platforms.

