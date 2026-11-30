# Scope

- Categorize your secrets
- Use platform specific tooling
  - Automation Core / Das Schiff: Use Vault
- Secret logging 
- Prefer SSO
- Usability vs. Security

# External Links

# General

These are things you should be doing regardless of whether or not you are handling Telekom specific systems.

- What secrets do you have?
- What rules are already in place for handling secrets?

## Centralized secret storage
Secrets should be kept in a secure storage to which all people who need access to them have access to them.
This is especially important if one member of the team gets sick or is on vacation. 

## Encryption at rest and in transit
Secrets should be encrypted and only be decrypted when needed.
If systems need to communicate with each other, make sure that secrets needed for this communication are encrypted as well.
Keys for en- and decryption need to be handled like secrets as well and need to be stores securely.

## Implement least privilege access
Secrets should only have the access level they need to have. If you, for
example, want to read from the GitLab API, don't use a secret with read and write access;
instead, create a secret with only read access and use that.

## Secret rotation and expiry
Secrets should not be usable forever. Once an attacker gets access to such a secret, they will have access until it is revoked.
Instead, secrets should only be valid for a fixed amount of time.
Secret rotation should be automatic.

**Pitfall**: Your system needs to be able to detect changed secrets and update them as well.
The processes around secret rotation need to support this as well.

## Audit and monitor access to secrets
Secrets need to be on a need-to-know basis. Don't give secrets to people who do not need them.
This reduces the attack vector.

## Security as part of the design
Systems should be designed with security in mind. 
Components should only have access to secrets they need.
You should know which components need and have what access to which secrets.
Handle your system like any normal person: Secrets should be on a need-to-know basis for systems as well.

Ensure your system fulfills requirements placed by third parties from a design point of view.

## Secure secret access
Developing a system which secures access to secrets is a huge undertaking.
Don't do this. Instead, use an existing solution which implements secure
mechanisms like RBAC, service accounts or multi-factor authentication.

## Use strong secrets 
Use strong secrets! Take a look into the [PSA-Porta](https://psa-portal.telekom.de/intranet-ui/).

## Educate and train developers
Security is a volatile field. 
Keep up to date with changes. 
Sometimes changes in security can have wide reaching effects and need to be taken care of immediately.

## Use secrets in code via secure channels
Don't put secrets into your code!
When communicating with another system, make sure that communication happens via secure channels.
Use HTTPS instead of HTTP, for example.
This is also important when using a centralized secret storage.

## Don't log your secrets 
A secret should never appear in a log.
This is an attack vector.
Make sure that String representations of your secrets are either masked or that secrets never appear in your logs.

## Getting to know your secrets
You should be aware of what secrets you have and what can be done with them.
Knowing what scope your secrets have allows you to better manage who has access to them and to take precautions.

- Developer secrets, e.g. a Artifactory key used in your GitLab pipeline
- Production secrets, e.g. JumpHost passwords, DB passwords...

# Available tools in Telekom 
You need to adhere to the rules stated in the [PSA-Porta](https://psa-portal.telekom.de/intranet-ui/)

[T-PAM](https://wiki.telekom.de/display/TPAMKB/T-PAM+Knowledge+Base)

## SOPS
[SOPS](https://github.com/getsops/sops) is the default method for encrypting secrets for T-CaaS.

## Automation Core / T-CaaS
If you're using or want to use the [Automation Core](https://wiki.telekom.de/display/AUTOTSP/Automation+Core+Onboarding+Guide) / T-CaaS, your secret management solution will be the managed [Vault](https://cloudenabler.pages.devops.telekom.de/Dokumentation/Extern/content/vault/external/01_overview.html).
This should be used for storing your secrets.

[ZAM](https://zam.telekom.de)
