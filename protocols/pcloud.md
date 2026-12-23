pCloud
====

:::{image} _images/pcloud.png
:alt: pCloud Drive Icon
:width: 128px
:::

> [pCloud](https://www.pcloud.com/) is encrypted cloud storage, where you can store your personal files, backup your PC or share your business documents with your colleagues.

## Connecting

:::{important}
Cyberduck 9.8.0 or later is required. For previous versions, connect using [WebDAV](webdav/pcloud.md).
:::

:::{admonition} OAuth 2.0
:class: note
pCloud uses an OAuth 2.0 authorization code flow to grant access. Your pCloud password is not entered in the application.
:::

The *pCloud* connection profile is bundled by default.

1. Choose _[Open Connection…](../cyberduck/connection.md)_ or add a _[New Bookmark](../cyberduck/bookmarks.md)_ to save the connection settings. Select *pCloud* in the protocol dropdown.
2. No credentials must be entered for opening a connection, but instead you need to log in to your pCloud account and grant access in your web browser after choosing _Connect_.
3. Allow to _"Open Cyberduck"_ in your web browser to submit the authorization code used to retrieve the access token for authenticating with pCloud. Subsequent connections will not require authorization unless access is revoked.

:::{admonition} Multiple Accounts
:class: tip

You can connect to multiple accounts at the same time. Create a new bookmark for every account and run through the OAuth 2.0 flow. Make sure to log out in your browser prior to setting up a new bookmark to make sure the new bookmark is linked to a newly authenticated account.
:::

### Data Regions

pCloud keeps every account in either the *United States* or the *European Union* data region. The region is detected when you log in and saved in the bookmark. The same connection profile is used for both regions.

### WebDAV

Alternatively, connect using [WebDAV](webdav/pcloud.md) with a connection profile specific to the data region of your account. WebDAV access is only available for paid plans.

## Cyberduck CLI

You can list the root contents of your pCloud account with [Cyberduck CLI](https://duck.sh/) using

```
duck --list pcloud:/
```

Refer to the [Cyberduck CLI](../cli/index.md) documentation for more operations. For subsequent invocations make sure to include the `--username` parameter and set it to the email address registered with pCloud to allow the lookup of previously saved OAuth tokens.

## Share

Create a public [download link](../cyberduck/share.md#pcloud) for a file or folder by using *File → Share…*.

## Known Limitations

### Modification Date

The modification date retention is supported for new files uploaded but without the option to adjust the modification date later.

### Resume Uploads

Interrupted downloads can be resumed. Interrupted uploads start over, and partially uploaded files are not saved.

### Filenames

Names of files and folders cannot contain `/` or `\`.

## References

- [pCloud API](https://docs.pcloud.com/)
