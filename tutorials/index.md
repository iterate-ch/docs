Tutorials
====

:::{toctree}
:hidden:
:titlesonly:
s3_identitycenter
s3_iam_role_mfa
s3_iam_getsessiontoken_bucketpolicy_mfa
s3_microsoft_entra_oidc
s3_google_oidc
iam
s3_presigned_url
sftp_publickeyauth
sftp_publickeyauth_securitykey
sftp_publickeyauth_pkcs11
sftp_publickeyauth_1password
sftp_publickeyauth_bitwarden
sftp_publickeyauth_yubikey
sftp_publickeyauth_pageant
sftp_kerberos
azure_entra_id_permissions
sftp_azure_blob_storage
custom_oauth_client_id
owncloud_opencloud_oidc
vault_localdisk
hidden_properties
cli_github_action
:::

Step-by-step instructions for setting up authentication with cloud providers and servers, configuring advanced options and automating file transfers with [Cyberduck](../cyberduck/index.md), [Mountain Duck](../mountainduck/index.md) and [Cyberduck CLI](../cli/index.md). For general information about connecting to a server or cloud storage, refer to [Protocols](../protocols/index.md).

## Amazon S3

Authenticate with single sign-on or multi-factor authentication and manage access to [S3](../protocols/s3/index.md) buckets.

| Tutorial | Description |
|---|---|
| **[AWS IAM Identity Center](s3_identitycenter.md)** | Authenticate with single sign-on using AWS IAM Identity Center. |
| **[Assume Role with MFA](s3_iam_role_mfa.md)** | Require multi-factor authentication by assuming an IAM role with the AWS Security Token Service (STS). |
| **[Session Token with MFA](s3_iam_getsessiontoken_bucketpolicy_mfa.md)** | Connect to a bucket with a policy requiring MFA using temporary credentials from the AWS Security Token Service (STS). |
| **[Microsoft Entra ID](s3_microsoft_entra_oidc.md)** | Authenticate with Microsoft Entra ID configured as an OpenID Connect (OIDC) identity provider in AWS IAM. |
| **[Google](s3_google_oidc.md)** | Authenticate with Google configured as an OpenID Connect (OIDC) identity provider in AWS IAM. |
| **[AWS Identity & Access Management (IAM)](iam.md)** | Create credentials with limited permissions for third parties accessing your S3 account. |
| **[Pre-Signed URLs](s3_presigned_url.md)** | Share private objects with temporary links and choose when they expire. |

## SFTP and SSH

Connect to an [SFTP](../protocols/sftp/index.md) server without a password using a private key, a hardware token or a Kerberos ticket.

| Tutorial | Description |
|---|---|
| **[Public Key Authentication with OpenSSH](sftp_publickeyauth.md)** | Create a key pair and install the public key on the server using OpenSSH tools. Start here if you are new to public key authentication. |
| **[FIDO2 Security Key](sftp_publickeyauth_securitykey.md)** | Use an `sk-*` key in the Secure Enclave unlocked with Touch ID or on a hardware token such as a YubiKey. |
| **[PKCS#11 Smartcard](sftp_publickeyauth_pkcs11.md)** | Use a private key on a smartcard read with a PKCS#11 module such as OpenSC. |
| **[1Password SSH Agent](sftp_publickeyauth_1password.md)** | Use an SSH private key saved in 1Password. |
| **[Bitwarden SSH Agent](sftp_publickeyauth_bitwarden.md)** | Use an SSH private key saved in Bitwarden. |
| **[YubiKey](sftp_publickeyauth_yubikey.md)** | Use an SSH private key stored on a YubiKey with _yubikey-agent_. |
| **[Pageant](sftp_publickeyauth_pageant.md)** | Use an SSH private key loaded in Pageant from PuTTY. |
| **[Kerberos](sftp_kerberos.md)** | Authenticate with a Kerberos ticket obtained with `kinit` using GSSAPI. |

## Microsoft Azure

| Tutorial | Description |
|---|---|
| **[Permissions for Microsoft Entra ID](azure_entra_id_permissions.md)** | Assign the Azure RBAC roles required to connect to [Azure Blob Storage](../protocols/azure.md) with Microsoft Entra ID, using the Azure CLI or the Azure portal. |
| **[Azure Blob Storage with SFTP](sftp_azure_blob_storage.md)** | Connect using SFTP with a local user and a password or private key, or with an SSH certificate issued by Microsoft Entra ID. |

## OAuth and OpenID Connect

Register your own OAuth client or identity provider in a custom [connection profile](../protocols/profiles/index.md).

| Tutorial | Description |
|---|---|
| **[Custom OAuth Client ID for Google](custom_oauth_client_id.md)** | Register your own OAuth 2.0 client ID for [Google Drive](../protocols/googledrive.md) and [Google Cloud Storage](../protocols/googlecloudstorage.md), for example when access fails with a `This app is blocked` error. |
| **[ownCloud Infinite Scale & OpenCloud](owncloud_opencloud_oidc.md)** | Find the OAuth endpoints of your server from its OpenID Connect discovery document and write a custom connection profile. |

## Cryptomator

| Tutorial | Description |
|---|---|
| **[Vaults on Local Disk](vault_localdisk.md)** | Open [Cryptomator](../cryptomator/index.md) vaults stored on your computer, including in folders synchronized by Dropbox, Google Drive or OneDrive. |

## Configuration and Automation

| Tutorial | Description |
|---|---|
| **[Hidden Configuration Options](hidden_properties.md)** | Change settings in Cyberduck and Mountain Duck that are not available in _Preferences_. |
| **[Cyberduck CLI GitHub Action](cli_github_action.md)** | Upload, download and list files from a GitHub Actions workflow using Cyberduck CLI in a Docker container. |
