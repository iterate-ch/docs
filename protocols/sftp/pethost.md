Pethost
====

> [Pethost](https://pethost.dev/) runs web apps, APIs, bots and databases as Docker Compose projects. Its SSH gateway gives SFTP access into the running container of each service.

## Connecting

### Connection Profile

:::{note}
Connection profiles can be installed from *Preferences → Profiles*.
:::

{download}`Download<https://profiles.cyberduck.io/Pethost%20(SFTP).cyberduckprofile>` the *Pethost (SFTP) Connection Profile* for preconfigured settings.

:::{tip}
Set *Server* to the hostname of your machine, like `<machine>.pethost.network`, and *Username* to `<service>.<project>` of the container to connect to. In the [Pethost panel](https://console.pethost.dev/), open the project's *Services* tab and select the service. Its *Shell* view shows the address as `<service>.<project>@<machine>.pethost.network`.
:::

### SSH Keys

Pethost allows public key authentication only.

1. Log in to the [Pethost panel](https://console.pethost.dev/) and open the *Settings* of your workspace.
2. Under *SSH keys*, paste your public key and click *Add key*. A key opens every container of the workspace.
3. Create a new [bookmark](../../cyberduck/bookmarks.md) with the *Pethost (SFTP)* profile, enter *Server* and *Username*, and choose the matching private key for *SSH Private Key*.

## Limitations

- Password and keyboard-interactive authentication are not supported.
- New files and folders are owned by `root` in the container. Folders are created with mode `755`.
- Only files in volumes are kept when a deploy recreates the container. Files written elsewhere in the container are lost.
- The project's own files mounted into the container are read-only. Uploading to them fails with *read-only file system*.
- A stopped service cannot be connected to.
- Removing the SSH key in the workspace's *Settings*, or ending the session there, closes the connection.

## References

- [Connect over SFTP](https://pethost.dev/docs/connect-over-sftp/)
- [Pethost CLI reference](https://pethost.dev/docs/cli/)
