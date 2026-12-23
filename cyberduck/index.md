Cyberduck
====

:::{toctree}
:hidden:
:titlesonly:
installation
bookmarks
connection
browser
transfer
edit
share
info
cryptomator
preferences
notifications
spotlight
support
faq
:::

:::{image} https://cdn.cyberduck.io/img/cyberduck-icon-rect-128.png
:alt: Cyberduck Application Icon
:width: 128px
:align: right
:::

Cyberduck is a libre server and cloud storage browser for macOS and Windows. Connect to FTP, SFTP, WebDAV, Amazon S3, OpenStack Swift, Backblaze B2, Microsoft Azure & OneDrive, Google Drive, Dropbox and [many more](../protocols/index.md) to browse remote files, transfer and synchronize folders, edit documents with your preferred editor and share files with others.

Cyberduck is free software licensed under the GPL. Refer to the [FAQ](faq.md#is-cyberduck-free) for donations, registration keys and the Mac App Store version.

<div class="admonition tip cd-sponsor">
<small class="cd-sponsor-muted cd-sponsor-label">For organizations</small>
<h3>Your company relies on Cyberduck? Become a sponsor.</h3>
<ul class="check-list">
<li>Volume registration keys for your organization</li>
<li>Priority support with response times <small>(Silver and Gold)</small></li>
<li>Compliance documents for procurement <small>(Silver and Gold)</small></li>
<li>Invoice billing and purchase orders</li>
</ul>
<p><a class="cd-btn cd-btn-success" href="https://cyberduck.io/sponsor/">Sponsor Cyberduck</a></p>
<p><small class="cd-sponsor-muted">Bronze, Silver and Gold plans</small></p>
</div>

## Getting Started

1. **[Install](installation.md)** Cyberduck and check the [system requirements](installation.md#system-requirements).
2. **[Open a connection](connection.md)** using the *Open Connection* toolbar button or [Quick Connect](connection.md#quick-connect) and choose the [protocol](../protocols/index.md) of your server or cloud storage provider.
3. **[Save a bookmark](bookmarks.md#add-new-bookmark)** to store connection settings such as the path, port and transfer options for next time.
4. **[Browse](browser.md)** the remote files and **[download](download.md)** or **[upload](upload.md)** files using drag and drop.

## Connect to Servers and Cloud Storage

- **[Opening Connections](connection.md)** — Connect with the toolbar, [Quick Connect](connection.md#quick-connect), [History](connection.md#history), bookmark files in Finder and third-party applications. Troubleshoot [connection problems](connection.md#problems-connecting) and configure a [proxy](connection.md#proxy-configuration).
- **[Bookmarks](bookmarks.md)** — Organize servers with [labels and groups](bookmarks.md#labels--groups), [import bookmarks](bookmarks.md#importing-bookmarks) from other applications and [share them](bookmarks.md#sharing-bookmarks-between-different-computers) between computers.
- **[Spotlight](spotlight.md)** — Find and open bookmarks using Spotlight on macOS.
- **[Connection Profiles](../protocols/profiles/index.md)** — Preconfigured settings for third-party providers and custom deployments.

## Work with Remote Files

- **[Browser](browser.md)** — Navigate folders in a [list or outline view](browser.md#list-and-outline-view) with tabs, [filter and search](browser.md#filter-and-search) and [rename, move, duplicate or delete](browser.md#working-with-files-and-folders) files. Follow background tasks in the [activity](browser.md#activity) window.
- **[Edit Files](edit.md)** — Open remote files in an [external editor](edit.md#default-editor) of your choice and upload changes automatically when saving. Previous versions are kept for recovery.
- **[Info Window](info.md)** — Edit [UNIX permissions](info.md#unix-permissions) and [access control lists](info.md#access-control-list-acl), set [metadata](info.md#metadata-http-headers), revert to [previous versions](info.md#versions) and configure [CDN distributions](info.md#cdn-panel).
- **[Share Files](share.md)** — Create shared links, pre-signed or temporary URLs to grant others access to files. Refer to [Providers](share.md#providers) for the options available per protocol.
- **[Cryptomator](cryptomator.md)** — Create and unlock [Cryptomator](../cryptomator/index.md) vaults for client-side encryption of data stored on any server or cloud storage.

## Transfer Files

- **[File Transfers](transfer.md)** — [Resume](transfer.md#resume-and-reload) interrupted transfers, limit [bandwidth](transfer.md#bandwidth) and [parallel connections](transfer.md#connections) and choose how to handle [existing files](transfer.md#overwrite-prompt).
- **[Download](download.md)** files and folders to your computer, optionally using [segmented downloads](download.md#segmented-downloads) for large files.
- **[Upload](upload.md)** files and folders using drag and drop, copy & paste or the Services menu on macOS.
- **[Synchronize](sync.md)** a local folder with a server by mirroring changes or only uploading or downloading files.
- **[Copy](copy.md)** files and folders directly between two servers.

## Settings

- **[Preferences](preferences.md)** — Configure defaults for the browser, transfers, editor and protocols and find [hidden configuration options](preferences.md#hidden-configuration-options).
- **[Notifications](notifications.md)** — Choose which events such as completed transfers are shown in the system notification center.

## Help and Troubleshooting

- **[FAQ](faq.md)** — System requirements, [registration keys](faq.md#registration-keys), [snapshot and beta builds](faq.md#snapshot-and-beta-builds) and known [incompatibilities](faq.md#incompatibilities).
- **[Support](support.md)** — Submit [bug reports and feature requests](support.md#get-support) and collect [log files](support.md#logging-output) and [crash reports](support.md#crash-reports).

## See Also

- **[Mountain Duck](../mountainduck/index.md)** — Mount server and cloud storage as a disk in Finder on macOS and File Explorer on Windows.
- **[Cyberduck CLI](../cli/index.md)** — Command line interface for macOS, Windows and Linux with the same protocol support for scripting and automation.
- **[Supported Protocols](../protocols/index.md)** — Connection details and provider specific notes for all protocols, with a [feature comparison](../protocols/features.md).
