Mountain Duck
====

:::{toctree}
:hidden:
:titlesonly:
installation/index
interface
connect/index
info
share
locking
versions
cryptomator
preferences
issues/index
support/index
:::

:::{image} https://cdn.mountainduck.io/images/mountainduck_y_256.png
:alt: Mountain Duck Application Icon
:width: 128px
:align: right
:::

Mountain Duck lets you mount server and cloud storage as a disk in Finder on macOS and File Explorer on Windows. Open remote files with any application and work like on a local volume. Files can be kept available offline with [Smart Synchronization](connect/sync.md) and changes are synchronized in the background.

Mountain Duck runs in the status bar on macOS and the taskbar on Windows and supports the same [protocols](../protocols/index.md) as Cyberduck, including SFTP, WebDAV, Amazon S3, Microsoft OneDrive & SharePoint, Google Drive, Dropbox and Nextcloud.

## Getting Started

1. **[Install](installation/index.md)** Mountain Duck and check the [system requirements](installation/index.md#system-requirements). On Windows, additional [extensions](installation/index.md#extensions) may be required.
2. **[Register](installation/index.md#registration-key)** your license or start with a [trial](support/licensing.md#trial-licenses).
3. **[Add a bookmark](interface.md#bookmarks)** from the status bar or taskbar menu for your server or cloud storage.
4. **[Choose a connect mode](connect/index.md)** that suits your workflow and available disk space.
5. **[Connect](interface.md#connect)** to mount the volume and find it in Finder or File Explorer.

## Connect Modes

Choose per bookmark how files are accessed and cached. Refer to the [feature comparison](connect/index.md#feature-comparison) for details.

| Connect Mode                                    | Use Case                                                                                                             |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **[Integrated](connect/integrated.md)**         | Synchronize files with native support from the File Provider on macOS and Cloud Files on Windows. Mountain Duck 5 required. |
| **[Smart Synchronization](connect/sync.md)**    | Cache files on the local disk for fast and offline access with changes uploaded in the background.                  |
| **[Online](connect/online.md)**                 | Access files directly on the server with no local cache. Changes are uploaded immediately when saving.             |

## Working with Files

- **[User Interface](interface.md)** — Manage bookmarks, follow [activity](interface.md#activity) and use the [context menu](interface.md#context-menu-in-finder-and-windows-file-explorer) in Finder and File Explorer to keep files offline, share files or open the info window.
- **[Info Window](info.md)** — Edit permissions and metadata and configure [CDN](../protocols/cdn/index.md) options.
- **[Share Files](share.md)** — Create shared links, pre-signed or temporary URLs to grant others access to files.
- **[File Locking](locking.md)** — Prevent conflicting edits from others while a document is open in an editor.
- **[File Versions](versions.md)** — Preview and revert to previous versions of a file and resolve [sync conflicts](versions.md#sync-conflicts).
- **[Cryptomator](cryptomator.md)** — Create and unlock [Cryptomator](../cryptomator/index.md) vaults for client-side encryption of data stored on any server or cloud storage.

## Settings

- **[Preferences](preferences.md)** — Configure the default [connect mode](preferences.md#connect-mode), [cache location](preferences.md#cache-location), notifications and connection profiles and find [hidden configuration options](preferences.md#hidden-configuration-options).

## Deployment and Licensing

- **[Licensing](support/licensing.md)** — Number of licenses required, multi-user and site licenses and usage on multiple machines.
- **[Windows Server, Terminal Services & Citrix](installation/windowsserver.md)** — Machine-wide installation using the MSIX installer package.
- **[Device Management](installation/index.md#installation-with-device-management-software)** — Install and configure defaults using device management software.

## Help and Troubleshooting

- **[Known Issues & Workarounds](issues/index.md)** — [Performance considerations](issues/index.md#performance-considerations), filename restrictions and interoperability with third-party software and hosting providers.
- **[Support](support/index.md)** — Submit bug reports and feature requests and collect [log files](support/index.md#logging-output) and [crash reports](support/index.md#crash-reports).

## See Also

- **[Cyberduck](../cyberduck/index.md)** — Server and cloud storage browser for transferring and synchronizing files.
- **[Cyberduck CLI](../cli/index.md)** — Command line interface for macOS, Windows and Linux for scripting and automation.
- **[Supported Protocols](../protocols/index.md)** — Connection details and provider specific notes for all protocols, with a [feature comparison](../protocols/features.md).
