SFTP
====

:::{toctree}
:hidden:
:titlesonly:
providers
../../tutorials/sftp_publickeyauth
../../tutorials/sftp_publickeyauth_1password
../../tutorials/sftp_publickeyauth_bitwarden
../../tutorials/sftp_publickeyauth_yubikey
../../tutorials/sftp_publickeyauth_pageant
../../tutorials/sftp_publickeyauth_securitykey
../../tutorials/sftp_publickeyauth_pkcs11
../../tutorials/sftp_kerberos
../../tutorials/sftp_azure_blob_storage
:::

:::{image} ../_images/ftp.png
:alt: FTP Drive Icon
:width: 128px
:::

## Providers

Settings are specific to service [providers](providers.md).

:::{note}
Connection profiles can be installed from *Preferences → Profiles*.
:::

## Connecting

If you have access to a server using a secure shell ([SSH2](http://en.wikipedia.org/wiki/Secure_Shell_Protocol)), most probably `sftp-server` is also installed and configured, and you can connect using [SFTP](http://en.wikipedia.org/wiki/SSH_file_transfer_protocol).

### OpenSSH Configuration Interoperability

#### Public Key Fingerprints

Public key fingerprints are checked against and written to `~/.ssh/known_hosts` when accepted. This does not apply to the Mac App Store version which does store key fingerprints in the preferences.

#### Configuration File

The following configuration options from `~/.ssh/config` are supported for SFTP connections:

- *IdentityFile* for public key authentication.
- *IdentityAgent* for public key authentication. Specifies the UNIX-domain socket used to communicate with the authentication agent.
- *HostName* aliases.
- *Port* to connect to.
- *User* preference for login credentials.
- *ProxyJump* to connect via SSH tunnel through bastion server.
- *ProxyCommand* to connect through the standard input and output of a command.
- *PreferredAuthentications* to set the order of authentication methods tried to login. Methods not listed are still tried afterwards.
- *IdentitiesOnly*. Only try the private key set with *IdentityFile* in `~/.ssh/config` to authenticate but not all identities found in SSH agent or on a [smartcard](#smartcard-pkcs11-authentication). The key selected in the bookmark does not apply. With no *IdentityFile* set, no identity from the SSH agent or smartcard is offered. Resolves _Too many authentication failures_ errors with servers limiting the number of attempted authentication requests.
- *Include* to read other configuration files and *Match* blocks with the criteria `host` and `user`.
- *SecurityKeyProvider* for the middleware library signing with a [FIDO2 security key](../../tutorials/sftp_publickeyauth_securitykey.md) for `sk-ecdsa-sha2-nistp256@openssh.com` and `sk-ssh-ed25519@openssh.com` keys.
- *PKCS11Provider* for the module reading keys from a [smartcard](../../tutorials/sftp_publickeyauth_pkcs11.md). Set to `none` to not use a smartcard for the host.
- A [bookmark](../../cyberduck/bookmarks.md) will update its public key authentication setting from the *IdentityFile* configuration in `~/.ssh/config`. Also when opening a new [connection](../../cyberduck/connection.md#toolbar-button) using *File → Open Connection…, IdentityFile* and *User* parameters in the OpenSSH user config file are auto completed.

Arguments with spaces such as a path can be enclosed in quotes or have the space escaped with a backslash. A `#` at the start of an argument begins a comment.

Example `~/.ssh/config` configuration:

```
Host myhostname
	User myusername
	IdentityFile ~/.ssh/mykey-rsa
```

To use the same key for all hosts add a wildcard entry such as

```
Host *
	IdentityFile ~/.ssh/mykey-rsa
```

which is then used when configuring a new bookmark.

:::{important}
If you have a configuration in your `~/.ssh/config` make sure to specify the `Host` alias as _Server_ in your bookmark configuration. This is important for cases the `Host` alias is different from the `HostName`:

```
Host myhostalias
	HostName myverylonghostname.example.com
	User myusername
	IdentityFile ~/.ssh/mykey-rsa.pub
```

For the configuration above set `myhostalias` in the _Server_ field when editing a bookmark.
:::

#### Default Public Key Authentication Keys

You can enable the use of a default set of keys `~/.ssh/id_rsa` and `~/.ssh/id_dsa` (in this order) by setting the [hidden configuration option](../../tutorials/hidden_properties.md) `ssh.authentication.publickey.default.enable` to `true`.

```
ssh.authentication.publickey.default.enable=true
```

### Public Key Authentication

Private keys to authenticate with can be selected in the [Bookmark](../../cyberduck/bookmarks.md) or [Connection](../../cyberduck/connection.md) panel.

:::{admonition} Tutorial
:class: tip

Follow the [step-by-step instructions](../../tutorials/sftp_publickeyauth.md) to configure public key authentication with an OpenSSH server.
:::

#### PuTTY Key Format Interoperability

PuTTY private keys (`.ppk`) are supported for `rsa`, `dsa`, `ecdsa` and `ed25519` key types.

#### OpenSSH Key Format Interoperability

OpenSSH private keys of type `rsa`, `dsa`, `ecdsa` and `ed25519` (in OpenSSL `PEM` format) are supported. The new OpenSSH format (`openssh-key-v1`) is supported for `rsa`, `ecdsa` and `ed25519` but not for `dsa`.

##### OpenSSH User Certificate Authentication

Applies to SSH servers, which are configured with [`TrustedUserCAKeys`](https://man.openbsd.org/sshd_config#TrustedUserCAKeys), refer to your software vendor for configuration. To configure authentication with a User CA signed private key, configure the private key as described in [Configure Public Key Authentication](#public-key-authentication) step 3. The signed public key file _must_ reside next to the private key file, suffixed `-cert.pub` or `.pub`. The [`CertificateFile`](https://man.openbsd.org/ssh_config#CertificateFile) configuration directive in `~/.ssh/config` is not supported. Pay attention to the server configuration and [`PubkeyAcceptedAlgorithms`](https://man.openbsd.org/sshd_config#PubkeyAcceptedAlgorithms) specifically which determines the allowed private key algorithms to authenticate with.

#### Security Key (FIDO2) Authentication

:::{important}
* Cyberduck [9.7.0](https://cyberduck.io/changelog/) or later required
:::

Keys of type `sk-ecdsa-sha2-nistp256@openssh.com` and `sk-ssh-ed25519@openssh.com` created with `ssh-keygen -t ecdsa-sk` respectively `ssh-keygen -t ed25519-sk` are supported. The private key of such a key never leaves the authenticator, which is either the Secure Enclave of a Mac unlocked with _Touch ID_ or a hardware token such as a _YubiKey_ touched to confirm. The key file selected in the [Bookmark](../../cyberduck/bookmarks.md) holds the credential handle only.

Signing a login is delegated to the middleware library of the authenticator, set with the [`SecurityKeyProvider`](#configuration-file) directive in `~/.ssh/config`, the `SSH_SK_PROVIDER` environment variable or the [hidden configuration option](../../tutorials/hidden_properties.md) `ssh.authentication.securitykey.provider`. A value of the configuration directive beginning with `$` is read from the environment variable of that name. The value `internal` selecting the support built into OpenSSH is ignored. It defaults to `/usr/lib/ssh-keychain.dylib` for keys in the Secure Enclave on macOS. There is no default on Linux, where OpenSSH talks to a token with built-in USB HID support instead of a library that could be loaded. Add the key to an [SSH agent](#public-key-authentication-using-ssh-agent) there, which prompts to confirm the login and works with any token supported by OpenSSH, or set the directive or option to a middleware library for the token. Loading a middleware library is not supported on Windows, where the key must be added to an SSH agent.

:::{important}
The server must run _OpenSSH 8.2_ or later. Earlier versions do not know the `sk-*` key types and ignore the entry in `authorized_keys`.
:::

:::{admonition} Tutorial
:class: tip

Follow the [step-by-step instructions](../../tutorials/sftp_publickeyauth_securitykey.md) to create a key in the Secure Enclave or on a hardware token and connect with it.
:::

#### Smartcard (PKCS#11) Authentication

:::{important}
* Cyberduck [9.7.0](https://cyberduck.io/changelog/) or later required
:::

Private keys kept on a smartcard or a hardware token such as a _YubiKey_ with the _PIV_ application are read with the _PKCS#11_ module of the card, the equivalent of `ssh -I`. Every key on the card with a matching certificate is offered to the server in turn and the PIN is prompted for when required by the card. There is no prompt to choose a key. A key on a card without a certificate is not found. When more than one card is connected, only the first one found is used.

:::::{tabs}
::::{group-tab} macOS

The _OpenSC_ module bundled with the application is used by default and a supported card is found with no further configuration. Set a different module with the [`PKCS11Provider`](#configuration-file) directive in `~/.ssh/config` or the [hidden configuration option](../../tutorials/hidden_properties.md) `connection.keystore.pkcs11.library` to the absolute path of the module.

:::{note}
The module `/usr/lib/ssh-keychain.dylib` included with macOS for smartcards paired with `sc_auth` can only be loaded by `ssh` and is not supported. Use the bundled _OpenSC_ module or the module from the vendor of the card instead.
:::

::::
::::{group-tab} Windows

No module is bundled with the application and no module is used by default. Install [OpenSC](https://github.com/OpenSC/OpenSC/releases) for Windows (64-bit) and refer to the module with the [`PKCS11Provider`](#configuration-file) directive in `~/.ssh/config`. Write the path with forward slashes.

```
Host *
    PKCS11Provider C:/Program Files/OpenSC Project/OpenSC/pkcs11/opensc-pkcs11.dll
```

Alternatively set the [hidden configuration option](../../tutorials/hidden_properties.md) `connection.keystore.pkcs11.library.find` to `true` to use the module `opensc-pkcs11.dll` from the default installation folder `C:\Program Files\OpenSC Project\OpenSC\pkcs11` for all connections. This option also enables the module to read a [client certificate](../webdav/index.md#client-certificate-on-smartcard) from the smartcard.

```
connection.keystore.pkcs11.library.find=true
```

To use a module installed elsewhere or from the vendor of your card instead, set the [`PKCS11Provider`](#configuration-file) directive in `~/.ssh/config` or the [hidden configuration option](../../tutorials/hidden_properties.md) `connection.keystore.pkcs11.library` to the path of the module. Write the path with forward slashes.

```
connection.keystore.pkcs11.library=C:/Program Files/Vendor/pkcs11.dll
```

:::{note}
A card connected to the Windows computer is not available in a _Remote Desktop_ session. Connect the card to the computer running the Remote Desktop client instead and enable the redirection of smart cards.
:::

::::
:::::

Keys on the card are attempted after the identities from the [SSH agent](#public-key-authentication-using-ssh-agent) and before the private key file selected in the bookmark. When a password is saved for the bookmark, password authentication is attempted first.

- When a public key file is selected for _SSH Private Key_ in the [bookmark](../../cyberduck/bookmarks.md#edit-bookmark), only the matching key on the card is offered. No key is offered when none matches.
- When a private key file is selected in the bookmark, the card is not used and there is no prompt for the PIN.
- With [`IdentitiesOnly`](#configuration-file) in `~/.ssh/config`, only the key matching the public key file set with *IdentityFile* is offered. The card is not used when *IdentityFile* is missing or set to a private key file.
- When the prompt for the PIN is canceled, the card is skipped and the login continues with the next authentication method.

The option `connection.keystore.pkcs11.library` also sets the module used to read a [client certificate](../webdav/index.md#client-certificate-on-smartcard) from a smartcard.

To not use a smartcard for a host, set `PKCS11Provider none` in `~/.ssh/config`. Set the [hidden configuration option](../../tutorials/hidden_properties.md) `ssh.authentication.pkcs11.enable` to `false` to disable authentication with a smartcard for all connections.

:::{admonition} Tutorial
:class: tip

Follow the [step-by-step instructions](../../tutorials/sftp_publickeyauth_pkcs11.md) to authenticate with a key on a smartcard.
:::

#### Public Key Authentication Using SSH Agent
When connecting to a SSH server, Cyberduck will try the identities from the SSH agent to authenticate with the server. When a password is saved for the bookmark, password authentication is attempted first. When a private or public key is selected in the bookmark, only the identity in the agent matching this key is offered. If no identity matches, all identities are offered. Disable the use of the SSH agent with the [hidden configuration option](../../tutorials/hidden_properties.md) `ssh.authentication.agent.enable=false`.

:::{admonition} Mac App Store
:class: attention
The setting is not available in the version installed from the Mac App Store. Refer to [#13945](https://github.com/iterate-ch/cyberduck/issues/13945).
:::

::::{tabs}
:::{group-tab} macOS

The agent `ssh-agent` is running by default on macOS. You add private key identities to the authentication agent using the program `ssh-add`. The SSH agent is located using the `IdentityAgent` directive in `~/.ssh/config` or if missing from the environment variable `SSH_AUTH_SOCK`.

The following agents are supported:
 * OpenSSH `ssh-agent`.
 * [1Password SSH agent](https://developer.1password.com/docs/ssh/agent/compatibility/#cyberduck)
 * [Bitwarden](https://bitwarden.com/help/ssh-agent/#configure-bitwarden-ssh-agent)

Example `~/.ssh/config` configuration for 1Password:

```
Host myhostname
    # 1Password SSH agent
	IdentityAgent ~/.1password/agent.sock
```

Example `~/.ssh/config` configuration for Bitwarden:

```
Host myhostname
    # Bitwarden SSH agent
	IdentityAgent ~/.bitwarden-ssh-agent.sock
```

:::
:::{group-tab} Windows

SSH agents that provide a named pipe are supported, such as the OpenSSH agent, the [1Password SSH agent](https://developer.1password.com/docs/ssh/agent/compatibility/#cyberduck) and [Pageant](../../tutorials/sftp_publickeyauth_pageant.md). The OpenSSH agent pipe (`\\.\pipe\openssh-ssh-agent`) is used by default. Use `IdentityAgent` to set a different pipe if needed.

:::
::::

:::{tip}
When authenticating using Public Key Authentication with an SSH agent containing multiple identities, add `IdentitiesOnly yes` in `~/.ssh/config` to limit authentication attempts with this identity only. Otherwise, the server may deny the connection because of too many login failures, and you will receive the error _Too many authentication failures_.
:::

Since the private key is not always available on the filesystem, specifying a public key as `IdentifyFile` is also supported. This is particularly useful when the private key is saved in a password manager and only exposed by a custom SSH agent.

Example `~/.ssh/config` configuration:

```
Host myhostname
	User myusername
	IdentityFile ~/.ssh/mykey-rsa.pub
	IdentitiesOnly yes
```

Alternatively you can select the public key file in the [bookmark](../../cyberduck/bookmarks.md#edit-bookmark) configuration.

### Kerberos (GSSAPI) Authentication

:::{important}
* Cyberduck [9.7.0](https://cyberduck.io/changelog/) or later required
:::

Authentication with the method `gssapi-with-mic` using a _Kerberos_ ticket obtained with `kinit` is supported. The method is attempted after public key authentication and before prompting for a password when no password is saved for the bookmark. Without a valid ticket the login continues with the next authentication method. Connect using the fully qualified hostname matching the service principal of the server.

The Kerberos configuration is read from the default location such as `/etc/krb5.conf`. Without a configuration, the realm of the server is assumed to be the realm of your ticket and the KDC is looked up from DNS. On Windows, the ticket is read from [MIT Kerberos for Windows](https://web.mit.edu/kerberos/dist/) when installed. Disable Kerberos authentication with the [hidden configuration option](../../tutorials/hidden_properties.md) `ssh.authentication.gssapi.enable` set to `false`.

Map the hostname to the [realm of the server](../../tutorials/sftp_kerberos.md#kerberos-realm-of-the-server) in the Kerberos configuration when the server belongs to a different realm than your ticket.

:::{admonition} Tutorial
:class: tip

Follow the [step-by-step instructions](../../tutorials/sftp_kerberos.md) to authenticate with a Kerberos ticket.
:::

### One-Time Passcodes (2FA)

Using a challenge-response authentication with one-time password generators such as [*DUO*](https://duo.com/product/multi-factor-authentication-mfa), [*SecurID*](https://www.rsa.com/products/securid/) or [*Google Authenticator*](https://github.com/google/google-authenticator) is supported. After the initial login prompt for the username and password, a second login prompt is displayed to enter the one-time passcode.

#### Google Authenticator

A setup with a two-step verification such as [Google Authenticator](https://github.com/google/google-authenticator) is supported.

Use the following configuration steps:
1. Install `libpam-google-authenticator` on the server.
2. Run `google-authenticator` to create a new account and scan the 2D barcode using the Authenticator application on your phone. Refer to [Install Google Authenticator](https://support.google.com/accounts/answer/1066447?hl=en).
3. Make it required for SSH logins by running `echo 'auth required pam_google_authenticator.so' >> /etc/pam.d/sshd`.
4. Add `ChallengeResponseAuthentication yes` to `/etc/ssh/sshd_config` with `echo 'ChallengeResponseAuthentication yes' >> /etc/ssh/sshd_config`.

When logging in, enter the time-based token requested after providing username and password.

![Verification Code Prompt](../_images/Verification_Code_Prompt.png)

- [PAM Module Instructions](https://github.com/google/google-authenticator/wiki/PAM-Module-Instructions)
- [How To Set Up Multi-Factor Authentication for SSH on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-ubuntu-16-04)

### Verify Host Keys

Upon connecting to an SSH server for the first time, you will see a message to verify the host key uniquely identifying the server. You can ask your provider for the public fingerprint of the server to make sure you are connecting to the right host. Subsequent connections to the SSH server will make sure that the host key does not have changed to prevent spoofing attacks.

![Unknown Host Key](../_images/Unknown_host_key.png)

### Connect via SSH Tunnel Through Bastion Server

:::{important}
Cyberduck [7.7](https://cyberduck.io/changelog/) or later required
:::

Using the `ProxyJump` configuration directive in `~/.ssh/config` you can connect through a tunnel. The bookmark configuration refers to the target host in the internal network. We should find a `ProxyJump` directive in the OpenSSH configuration `~/.ssh/config` matching the hostname in the bookmark.

Sample configuration:

```{code-block}
Host internal
   	HostName server.lan
   	ProxyJump user-external@jump.example.org:2222
   	User user-internal
```

You can also work with aliases like

```{code-block}
Host bastion-host-nickname
    HostName bastion-hostname
    User username
    Port 2222

Host remote-host-nickname
    HostName remote-hostname
    ProxyJump bastion-host-nickname
```

## Open in Terminal

Open in *Terminal* allows you to open an SSH shell for the current working directory with a single click.

:::{admonition} Mac App Store
:class: attention
The setting is not available in the version installed from the Mac App Store. Refer to [#7664](https://github.com/iterate-ch/cyberduck/issues/7664).
:::

::::{tabs}
:::{group-tab} macOS

**Terminal.app**

Use *View → Customize Toolbar...* to add the *Terminal.app* toolbar icon to your browser.

![Terminal](../_images/Terminal.png)

**Customize SSH Command:**<br/>
You can change the SSH command using the [hidden configuration option](../../tutorials/hidden_properties.md)

```
terminal.command.ssh=\"ssh\ -t\ {0}\ {1}@{2}\ -p\ {3}\ \\\"cd\ {4}\ \&\&\ exec\ \\\\\$SHELL\ -l\\\"\"
```

where

- {0} is `-i <path to the private key>`
- {1} is the username from the login credentials
- {2} is the hostname
- {3} is the port number of the remote host
- {4} is the current working directory in the browser

Because of all the escaping of characters, it might be easier to edit the key using *Property List Editor* if you have the developer tools installed. You can then set the string for the key `terminal.command.ssh` to `ssh -t {0} {1}@{2} -p {3} "cd {4} && exec \$SHELL -l"`. Test the string in *Terminal.app* first if it is valid.

**Using [iTerm2](https://www.iterm2.com/)**

**Version 7.4 and later:**<br/>
No configuration change is required. Choose *iTerm2 → Make iTerm2 Default Term* and restart Cyberduck. To revert, set the default application for a file named `.command` to *Terminal.app* in *Finder → Info → Open With…*.

**Previous versions:**<br/>
You can change a [hidden configuration option](../../tutorials/hidden_properties.md) to use a third-party terminal application instead of Terminal.app.

- Example for iTerm2 Version 2
```
defaults write ch.sudo.cyberduck terminal.bundle.identifier com.googlecode.iterm2
defaults write ch.sudo.cyberduck terminal.command \"set\ t\ to\ \(make\ new\ terminal\)\\ntell\ t\\nset\ s\ to\ \(launch\ session\ \\\"Default\ Session\\\"\)\\ntell\ s\\nwrite\ text\ \\\"{0}\\\"\\nend\ tell\\nend\ tell\"
```
- Example for iTerm2 Version 3
```
defaults write ch.sudo.cyberduck terminal.bundle.identifier com.googlecode.iterm2
defaults write ch.sudo.cyberduck terminal.command \"set\ t\ to\ \(create\ window\ with\ default\ profile\)\\ntell\ t\\nset\ s\ to\ \(current\ session\)\\ntell\ s\\nwrite\ text\ \\\"{0}\\\"\\nend\ tell\\nend\ tell\"
```

To reset to the default settings use:

```
defaults delete ch.sudo.cyberduck terminal.bundle.identifier
defaults delete ch.sudo.cyberduck terminal.command
```

:::
:::{group-tab} Windows

**Disable WSL**

There is a [hidden configuration option](../../tutorials/hidden_properties.md) for toggling additional SSH-terminal applications. Currently implemented are `ssh.exe` (OpenSSH built-in to Windows 10 since version 1709), `bash.exe` (using WSL and invoking `ssh` there) as well as PuTTY.

- Disabling OpenSSH: `terminal.openssh.enable=false`
- Disabling WSL: `terminal.windowssubsystemlinux.enable=false`

**PuTTY.exe**

Use *View → Customize Toolbar...* to add the *Open in Putty* toolbar icon to your browser.

![Putty](../_images/putty.png)

**Location of the PuTTY installation:**<br/>
By default, the executable `putty.exe` must be located in your user home folder. You can change the install location by editing the [hidden configuration option](../../cyberduck/preferences.md#hidden-configuration-options) `terminal.command.ssh` to point to the path of the executable.

:::
::::

## Distribution (CDN)

You can enable custom origin [Amazon CloudFront (Content Delivery Network) distribution](../../protocols/cdn/cloudfront.md) using *File → Info → Distribution (CDN)*.

## Create and Expand ZIP or TAR Archives

The remote systems must have the archiving tools `tar` or `zip` installed respectively. Use *View → Customize Toolbar...* to add the Archive toolbar button to your browser window. It is not included in the default toolbar configuration.

:::{note}
_Send custom commands_ and _Create and expand ZIP/TAR Archives_ are limited to FTP and SFTP. 
:::

### Archive

Select one or more files to archive in the browser. For multiple files, a file with the name `Archive` with the given extension of the archive format will be created.

![Compress](../_images/Compress.png)

### Expand

Select one or more files to expand in the current working directory.

## Remote Commands

You can send any remote command to a remote SSH server. This is for example useful if you want a HTTP server to reload its configuration or changing the ownership of files using *chown* on a `UNIX` system.

:::{note}
The current working directory is always your use home. Determine using pwd to get the absolute path.
:::

:::{image} ../_images/command.png
:alt: Send Command
:width: 600px
:::

## Preferences

### Default Protocol Handler

You can set Cyberduck or a third-party application as the default application (protocol handler) for `SFTP` in *Preferences → SFTP*. When you click URLs in another application like your web browser, this application is opened to open the URL instead.

## Supported Algorithms

### Ciphers

`aes{128,192,256}-{cbc,ctr}`, `blowfish-{cbc,ctr}`, `3des-{cbc,ctr}`, `twofish{128,192,256}-{cbc,ctr}`, `twofish-cbc`, `serpent{128,192,256}-{cbc,ctr}`, `idea-{cbc,ctr}`, `cast128-{cbc,ctr}`, `arcfour`, `arcfour{128,256}`, `aes{128,256}-gcm@openssh.com`, `chacha20-poly1305@openssh.com`

### Key Exchange

`mlkem768x25519-sha256`, `curve25519-sha256`, `curve25519-sha256@libssh.org`, `diffie-hellman-group-exchange-sha256`, `ecdh-sha2-nistp521`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp256`, `diffie-hellman-group-exchange-sha1`, `diffie-hellman-group1-sha1`, `diffie-hellman-group14-sha1`, `diffie-hellman-group14-sha256`, `diffie-hellman-group15-sha512`, `diffie-hellman-group16-sha512`, `diffie-hellman-group17-sha512`, `diffie-hellman-group18-sha512`, `diffie-hellman-group14-sha256@ssh.com`, `diffie-hellman-group15-sha256`, `diffie-hellman-group15-sha256@ssh.com`, `diffie-hellman-group15-sha384@ssh.com`, `diffie-hellman-group16-sha256`, `diffie-hellman-group16-sha384@ssh.com`, `diffie-hellman-group16-sha512@ssh.com`, `diffie-hellman-group18-sha512@ssh.com`

:::{note}
The hybrid post-quantum key exchange `mlkem768x25519-sha256` combining ML-KEM-768 with X25519 is preferred when supported by the server.

- Cyberduck [9.7](https://cyberduck.io/changelog/) or later required
:::

### MAC

`hmac-sha2-256-etm@openssh.com`, `hmac-sha2-512-etm@openssh.com`, `hmac-sha2-256`, `hmac-sha2-512`, `hmac-sha1`, `hmac-sha1-etm@openssh.com`, `hmac-sha1-96`, `hmac-sha1-96@openssh.com`, `hmac-md5`, `hmac-md5-etm@openssh.com`, `hmac-md5-96`, `hmac-md5-96-etm@openssh.com`, `hmac-ripemd160`, `hmac-ripemd160-etm@openssh.com`, `hmac-ripemd160-96`, `hmac-ripemd160@openssh.com`

### SSH Key Types

`ssh-ed25519`, `sk-ssh-ed25519@openssh.com`, `sk-ecdsa-sha2-nistp256@openssh.com`, `ecdsa-sha2-nistp521`, `ecdsa-sha2-nistp384`, `ecdsa-sha2-nistp256`, `rsa-sha2-512`, `rsa-sha2-256`, `ssh-rsa`, `ssh-dss`

### SSH Certificate Key Types

`ssh-ed25519-cert-v01@openssh.com`, `ecdsa-sha2-nistp521-cert-v01@openssh.com`, `ecdsa-sha2-nistp384-cert-v01@openssh.com`, `ecdsa-sha2-nistp256-cert-v01@openssh.com`, `rsa-sha2-512-cert-v01@openssh.com`, `rsa-sha2-256-cert-v01@openssh.com`, `ssh-rsa-cert-v01@openssh.com`, `ssh-dss-cert-v01@openssh.com`

### Compression

Compression with `zlib` and `zlib@openssh.com` is supported.

### Private Key Files

`pkcs5`, `pkcs8`, `openssh-key-v1`, PuTTY `.ppk`

## Incompatibilities

### Serv-U MFT

Serv-U MFT does not fully implement SFTPv3. Files cannot be created, renamed, uploaded as a required flag is not implemented and results in error messages.

## Known Issues

### Too Many Authentication Failures

Running an SSH agent with many added identities or using a [smartcard](#smartcard-pkcs11-authentication) holding several keys can lead to the server error _Too many authentication failures_ when trying to authenticate with all available identities. 

- Select the identity in the [bookmark](../../cyberduck/bookmarks.md#edit-bookmark) with _SSH Private Key_.
- Increase the allowed authentication tries on the *server* by adjusting [`MaxAuthTries`](https://man.openbsd.org/sshd_config.5#MaxAuthTries).

Possible remedies using configuration in [OpenSSH configuration file](#openssh-configuration-interoperability):
- [`IdentitiesOnly`](https://man.openbsd.org/ssh_config.5#IdentitiesOnly) in client configuration file `~/.ssh/config`. Only try to authenticate with explicitly set private key instead of all identities retrieved from SSH agent or smartcard.
- Set [`PreferredAuthentications`](https://man.openbsd.org/ssh_config.5#PreferredAuthentications) in client configuration file `~/.ssh/config` to try another method such as `password` before public key authentication. Methods not listed are still tried afterwards.

### Illegal SFTP Packet Length: `Invalid packet: indicated length 1114795883 too large`

The error message `Invalid packet: indicated length 1114795883 too large` may indicate you have either:

- An `echo` statement in your shell init script like *.bashrc*. Make sure it does not output any text.
- Interoperability issue with Globalscape EFT Server (Issue [#5308](https://github.com/iterate-ch/cyberduck/issues/5308)).
- Possibly the server is printing a message similar to *Please login as the ubuntu user rather than root user*. Please verify the username for your connection.
- Enable SSH access on your server. Use the sftp command in a terminal to verify `sftp username@domain_name`. It'll ask for your password. If you don't have SSH access, you'll get "Received message too long", hence the error message.

### Kex Timeout

This error can occur if you are connecting the first time to a device with a slow processor. You can raise the tmeout value in *Preferences → Connection → Timeout*.

![Kex Timeout](../_images/Kex_Timeout.png)

### Malformed `known_hosts`

Cyberduck refuses to connect if there are malformed entries in your `known_hosts` file located under `~/.ssh`. Renaming this file and recreating it usually resolves this. An alternative requires manually editing the `known_hosts` file removing all malformed entries. Please refer to [sshd(8)](https://man.openbsd.org/sshd.8#SSH_KNOWN_HOSTS_FILE_FORMAT) for a valid format.

### Mountain Duck

#### Symbolic Link not Accessible

Symbolic links are only resolved as such when the target points to a location on the mounted volume.

::::{tabs}
:::{group-tab} macOS

Symlinks can only be displayed as such if the target is pointing to a location on the mounted volume. Otherwise, they are displayed as a regular file or folder.

:::
:::{group-tab} Windows

Symlink is displayed as a regular file or folder.

:::
::::

#### File Permissions Reset when Saving File

:::{admonition} macOS
:class: note 

Mountain Duck will forward all permission changes from Finder or any other application to the SFTP server. There is a [hidden configuration option](../../tutorials/hidden_properties.md) `fs.setattr.chmod=false` to disable the writing of permissions.
:::

#### File Owner Reset When Saving File

:::{admonition} macOS
:class: note 

Some editors save files using an *Atomic Save* feature that writes changes to a file to a temporary file later replacing the edited file by renaming the temporary file to the name of the edited file. This works well on local filesystems, where there is support to retain the owner of the file that is different from the editing user using a special [function call](https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man2/exchangedata.2.html). This does not work for volumes mounted with Mountain Duck and the file owner will be reset to the default owner for new files created on the server by the logged-in user. As a workaround, try to find a setting for the editor to disable the *Atomic Save* feature.
:::

:::{seealso}
- [TextMate Atomic Saving](https://github.com/textmate/textmate/blob/master/Applications/TextMate/about/Changes.md#atomic-saving)
:::

#### Free Space Calculation is Incorrect

The available space for a volume mounted over SFTP is determined using quota features of the SSH protocol. Technically using the `space-available` extension of the SFTP protocol or the `statvfs@openssh.com` extension from OpenSSH. If the connected device returns an invalid value (e.g. from the disk the server is running instead of the data disk) you will get an incorrect calculation for the free space. You can work around the issue using one of the following options:
- Set a default path you want to connect to within the bookmark *Path* option.
- Disable the feature in Mountain Duck by setting the [hidden configuration option](../../tutorials/hidden_properties.md) `fs.quota.enable=false`.
