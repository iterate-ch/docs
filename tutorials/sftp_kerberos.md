Configure Kerberos Authentication for SFTP
====

> Authentication with _Kerberos_ allows you to connect to a remote server without a password using the ticket you already obtained when logging in to your organization's realm with `kinit` or with your account on the Mac. The ticket is presented to the server using the SSH authentication method `gssapi-with-mic`, the equivalent of `ssh -o GSSAPIAuthentication=yes`.

:::{important}
* Cyberduck [9.7.0](https://cyberduck.io/changelog/) or later required
* Mountain Duck [6.0.0](https://mountainduck.io/changelog/) or later required
:::

Authentication with Kerberos is attempted after public key authentication and before prompting for a password when no password is saved for the bookmark. Without a valid ticket the method is skipped and the login continues with the next authentication method offered by the server. Kerberos authentication can be [disabled](#kerberos-configuration) with the hidden configuration option `ssh.authentication.gssapi.enable`.

## Requirements

- The server running OpenSSH is configured with `GSSAPIAuthentication yes` in `sshd_config` and has a keytab with the service principal `host/server.example.com@EXAMPLE.COM` for its fully qualified hostname. Refer to your administrator.
- Your principal such as `user@EXAMPLE.COM` is allowed to log in to the account on the server. By default the principal `user@EXAMPLE.COM` maps to the account `user`. Additional principals are listed in `~/.k5login` of the account on the server.
- The Key Distribution Center (KDC) of the realm of the server is found in the [Kerberos configuration](#kerberos-configuration) or can be looked up in DNS. The [realm of the server](#kerberos-realm-of-the-server) is determined from the Kerberos configuration or else is assumed to be the realm of your ticket.
- On Windows, [MIT Kerberos for Windows](https://web.mit.edu/kerberos/dist/) is installed to obtain the ticket.

## Setup

:::::{tabs}
::::{group-tab} macOS

1. Obtain a ticket for your principal. Enter the password of your Kerberos account when prompted.
   ```
   kinit user@EXAMPLE.COM
   ```

   :::{tip}
   Tickets obtained with _Ticket Viewer.app_ in `/System/Library/CoreServices/Applications` or when logging in to a Mac bound to a directory service with Kerberos are used as well.
   :::

2. Verify a ticket for the realm is listed and has not expired.
   ```
   klist
   ```

3. Verify the setup with OpenSSH before connecting with Cyberduck. Use the fully qualified hostname of the server.
   ```
   ssh -o GSSAPIAuthentication=yes -o PreferredAuthentications=gssapi-with-mic user@server.example.com
   ```

   A service ticket for `host/server.example.com@EXAMPLE.COM` is now listed with `klist`.

4. Add a new [Bookmark](../cyberduck/bookmarks.md) in Cyberduck or Mountain Duck. Enter the fully qualified hostname `server.example.com` in _Server_ and your account in _Username_. You do **not** need to set a value for _Password_ or select a _SSH Private Key_.

   :::{warning}
   The hostname must match the service principal in the keytab of the server. Connecting using an IP address or a short hostname may fail when it cannot be resolved to the fully qualified name.
   :::

5. Connect to the server. No prompt is displayed when the ticket is accepted.

::::
::::{group-tab} Windows

The ticket of _MIT Kerberos for Windows_ is kept in memory by its credentials cache server and cannot be read directly. When MIT Kerberos for Windows is installed, the ticket granting ticket is copied to a temporary credentials cache file for the login using the `klist.exe` and `kcpytkt.exe` tools of MIT Kerberos for Windows. The temporary file is deleted afterwards. The configuration `krb5.ini` of MIT Kerberos for Windows in `%ProgramData%\MIT\Kerberos5` is not read.

1. Install [MIT Kerberos for Windows](https://web.mit.edu/kerberos/dist/) in the default location. The tools are looked up in `MIT\Kerberos\bin` of the _Program Files_ folders `%ProgramW6432%`, `%ProgramFiles%` and `%ProgramFiles(x86)%`. For an installation in a different folder, set the [hidden configuration option](hidden_properties.md) `ssh.authentication.gssapi.mit.directory` to the folder containing `klist.exe` and `kcpytkt.exe`.

2. Obtain a ticket for your principal with _MIT Kerberos Ticket Manager_ or from the command line. Enter the password of your Kerberos account when prompted.
   ```
   "%ProgramFiles%\MIT\Kerberos\bin\kinit.exe" user@EXAMPLE.COM
   ```

3. Verify a ticket for the realm is listed and has not expired.
   ```
   "%ProgramFiles%\MIT\Kerberos\bin\klist.exe"
   ```

4. Add a new [Bookmark](../cyberduck/bookmarks.md). Enter the fully qualified hostname `server.example.com` in _Server_ and your account in _Username_. You do **not** need to set a value for _Password_ or select a _SSH Private Key_.

   :::{warning}
   The hostname must match the service principal in the keytab of the server. Connecting using an IP address or a short hostname may fail when it cannot be resolved to the fully qualified name.
   :::

5. Connect to the server. No prompt is displayed when the ticket is accepted.

::::
:::::

## Kerberos Realm of the Server

The service principal of the server such as `host/server.example.com@EXAMPLE.COM` is composed from the hostname and the realm of the server. The realm is determined in the following order.

1. The realm set for the bookmark with the property `ssh.authentication.gssapi.realm`.
2. The realm the hostname is mapped to in `[domain_realm]` or else the `default_realm` of the [Kerberos configuration](#kerberos-configuration).
3. The realm of your ticket such as `EXAMPLE.COM` for the principal `user@EXAMPLE.COM`.

Map the hostname to the realm in `[domain_realm]` of the [Kerberos configuration](#kerberos-configuration) when the server belongs to a different realm than your ticket. Alternatively set the realm for a single bookmark with the property `ssh.authentication.gssapi.realm` in a [`.duck` bookmark file](hidden_properties.md#in-duck-bookmark-files) or in a [connection profile](#connection-profiles). The KDC of the realm is looked up in `[realms]` of the Kerberos configuration or from DNS SRV records. The realm only applies to this connection and the Kerberos configuration is not changed.

## Kerberos Configuration

A Kerberos configuration is optional when the realm of the server matches the realm of your ticket and the KDC can be looked up from DNS SRV records. The Kerberos configuration is read from

- macOS: `~/Library/Preferences/edu.mit.Kerberos`, `/Library/Preferences/edu.mit.Kerberos` or `/etc/krb5.conf`
- Linux: `/etc/krb5.conf`
- Windows: `krb5.ini` in the Windows directory such as `C:\Windows\krb5.ini`

A minimal configuration for the realm `EXAMPLE.COM` looks like
```
[libdefaults]
    default_realm = EXAMPLE.COM

[realms]
    EXAMPLE.COM = {
        kdc = kdc.example.com
    }

[domain_realm]
    .example.com = EXAMPLE.COM
```

Omit the `[realms]` section and add `dns_lookup_kdc = true` to `[libdefaults]` to look up the KDC from `_kerberos._tcp` and `_kerberos._udp` DNS SRV records of the realm instead.

The following [hidden configuration options](hidden_properties.md) can be set for all connections or for a single bookmark.

| Option                                         | Description                                                                                                                                                                                                                  |
|------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ssh.authentication.gssapi.enable`             | Set to `false` to disable Kerberos authentication. Defaults to `true`.                                                                                                                                                       |
| `ssh.authentication.gssapi.ticketcache`        | Path to a credentials cache file to read the ticket from instead of the default cache. Obtain a ticket written to the file with `kinit -c /path/to/file user@EXAMPLE.COM`.                                                   |
| `ssh.authentication.gssapi.realm`              | Realm of the server for a single bookmark. Refer to [Kerberos Realm of the Server](#kerberos-realm-of-the-server).                                                                                                           |
| `ssh.authentication.gssapi.mit`                | Windows only. Set to `false` to not copy the ticket from the credentials cache of MIT Kerberos for Windows. Defaults to `true`. Has no effect when MIT Kerberos for Windows is not installed.                                |
| `ssh.authentication.gssapi.mit.directory`      | Windows only. Folder containing `klist.exe` and `kcpytkt.exe` of MIT Kerberos for Windows. Defaults to `MIT\Kerberos\bin` in _Program Files_ when installed. Only read from the application settings, never from a bookmark. |
| `ssh.authentication.gssapi.mit.directory.find` | Windows only. Set to `false` to not look up MIT Kerberos for Windows in _Program Files_. Defaults to `true`.                                                                                                                 |

Example to disable Kerberos authentication for Cyberduck on macOS.
```
defaults write ch.sudo.cyberduck ssh.authentication.gssapi.enable false
```

## Connection Profiles

There is no field to enter the realm in the bookmark for SFTP connections by default. Show the _Kerberos Realm_ field in the bookmark for a [connection profile](../protocols/profiles/index.md) based on SFTP by setting `Kerberos Configurable` to `true`. The field is found in the _More Options_ tab on macOS. Alternatively set the realm for all bookmarks using the connection profile with the property `ssh.authentication.gssapi.realm` in `Properties`.

## Require Public Key and Kerberos Authentication

Servers can require authentication with both a private key and a Kerberos ticket with `AuthenticationMethods publickey,gssapi-with-mic` in `sshd_config`. Select the private key in _SSH Private Key_ of the bookmark. After the key has been accepted, login completes with the Kerberos ticket.

## Troubleshooting

:::{warning}
When you are prompted for a password instead, no ticket was found or the server did not accept it. Verify with `klist` that the ticket for the realm has not expired and obtain a new ticket with `kinit` otherwise. Verify the login with `ssh -v -o GSSAPIAuthentication=yes user@server.example.com` which prints the reason why the method failed.
:::

:::{warning}
The message _Server not found in Kerberos database_ printed by `ssh -v` indicates no service principal matches the hostname used to connect. Connect using the fully qualified hostname matching the keytab of the server.
:::

:::{warning}
Authentication fails when the clock of your computer differs by more than five minutes from the KDC or the server. Enable _Set time and date automatically_ in _System Settings → General → Date & Time_.
:::

:::{warning}
On Windows, when you are prompted for a password, verify `klist.exe` of MIT Kerberos for Windows lists a ticket granting ticket `krbtgt/EXAMPLE.COM@EXAMPLE.COM` for your realm. MIT Kerberos for Windows installed in a folder other than `MIT\Kerberos\bin` in _Program Files_ is only found with the hidden configuration option `ssh.authentication.gssapi.mit.directory` set.
:::

:::{note}
The `GSSAPIAuthentication` directive in `~/.ssh/config` is not required. The authentication method is always attempted when offered by the server. Change the order in which methods are tried with [`PreferredAuthentications`](../protocols/sftp/index.md#configuration-file) instead. Methods not listed are still tried afterwards.
:::

## References

- [`GSSAPIAuthentication` in ssh_config](https://man.openbsd.org/ssh_config#GSSAPIAuthentication)
- [`GSSAPIAuthentication` in sshd_config](https://man.openbsd.org/sshd_config#GSSAPIAuthentication)
- [RFC 4462: GSS-API Authentication and Key Exchange for SSH](https://www.rfc-editor.org/rfc/rfc4462)
- [MIT Kerberos: krb5.conf](https://web.mit.edu/kerberos/krb5-latest/doc/admin/conf_files/krb5_conf.html)
- [Java Kerberos Requirements](https://docs.oracle.com/en/java/javase/21/security/kerberos-requirements1.html) for the lookup of the configuration file.
