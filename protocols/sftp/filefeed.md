FileFeed
====

> [FileFeed](https://www.filefeed.io/) is a hosted SFTP service. Each login has its own private folder.

## Connecting

FileFeed allows both password and public-key authentication. The username of a login is on the *Connections* page of the FileFeed dashboard.

To connect using username and password, create a new [bookmark](../../cyberduck/bookmarks.md) and enter the following information:

- **Protocol**: `SFTP (SSH File Transfer Protocol)`
- **Server**: `sftp.filefeed.io`
- **Port**: `22`
- **Username**: Username of the login
- **Password**: Password set on the login

To connect using public key authentication, add the public key to the login in FileFeed first. Then create a new [bookmark](../../cyberduck/bookmarks.md) and enter the following information:

- **Protocol**: `SFTP (SSH File Transfer Protocol)`
- **Server**: `sftp.filefeed.io`
- **Port**: `22`
- **Username**: Username of the login
- **SSH Private Key**: Path to the private key that matches the public key

Verify the RSA host key fingerprint on the first connection:

`SHA256:NN0/nVPL0oMRXIidcO3n9Sumqgrr8azAFBAa7XHsJVE`

## References

- [Connect to hosted SFTP](https://docs.filefeed.io/automated-flows/sftp-clients)
- [Host, port and host key](https://docs.filefeed.io/automated-flows/addresses-and-keys)
