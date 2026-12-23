Protocols
====

:::{toctree}
:hidden:
:titlesonly:
ftp
sftp/index
smb
webdav/index
webdav/nextcloud
s3/index
googlecloudstorage
openstack/index
azure
b2
dropbox
googledrive
onedrive
sharepoint
box
pcloud
files.com
dracoon
irods
spectra
cdn/index
:::

Connect to just about any server or cloud storage using all major file transfer protocols, object storage APIs and file sharing services. All protocols are available in [Cyberduck](../cyberduck/index.md), [Cyberduck CLI](../cli/index.md) and [Mountain Duck](../mountainduck/index.md).

Choose the protocol when [opening a connection](../cyberduck/connection.md) or editing a [bookmark](../cyberduck/bookmarks.md). For many hosting and cloud storage providers, a [connection profile](profiles/index.md) with preconfigured settings is available from *Preferences → Profiles*.

:::{tip}
Not all features are available for every protocol. Refer to [Features](features.md) for an overview of support for modification dates, checksums, permissions, versioning, sharing and more by protocol.
:::

## File Transfer Protocols

Connect to your own server or web hosting account.

| Protocol | Description |
|---|---|
| **[FTP](ftp.md)** | File Transfer Protocol with support for secure connections using [TLS (FTPS)](ftp.md#tls-connections-ftps). |
| **[SFTP](sftp/index.md)** | SSH File Transfer Protocol with [public key authentication](../tutorials/sftp_publickeyauth.md), SSH agent support and [remote commands](sftp/index.md#remote-commands). Refer to [SFTP providers](sftp/providers.md). |
| **[WebDAV](webdav/index.md)** | Connect to any WebDAV compliant server using HTTP or HTTPS, including mutual TLS with client certificates. Refer to [WebDAV providers](webdav/providers.md). |
| **[SMB](smb.md)** | Server Message Block to access Windows file shares and network attached storage. |

## Object Storage

Store and distribute files in buckets or containers with access control, metadata and lifecycle configuration.

| Protocol | Description |
|---|---|
| **[Amazon S3](s3/index.md)** | Amazon Web Services (AWS) and the growing number of [S3 compatible providers](s3/providers.md). Includes support for [storage classes](s3/index.md#storage-class), [server-side encryption](s3/index.md#server-side-encryption-sse) and authentication using [OpenID Connect (OIDC)](profiles/aws_oidc.md). |
| **[Google Cloud Storage](googlecloudstorage.md)** | Manage buckets, ACLs, storage classes and access logging. |
| **[Microsoft Azure](azure.md)** | Azure Blob Storage, including hierarchical namespaces with Azure Data Lake Storage Gen2. |
| **[Backblaze B2](b2.md)** | B2 Cloud Storage with support for large file uploads and shared links. |
| **[OpenStack Swift](openstack/index.md)** | OpenStack Object Storage deployments and [third-party providers](openstack/index.md#third-party-providers). |
| **[Spectra BlackPearl](spectra.md)** | Spectra BlackPearl Deep Storage Gateway for tape and disk archives. |

## Cloud Storage and File Sharing

Access your files without syncing them to your computer. Use [Mountain Duck](../mountainduck/index.md) as an alternative to the desktop clients of these services.

| Service | Description |
|---|---|
| **[Microsoft OneDrive](onedrive.md)** | OneDrive Personal and OneDrive for Business. |
| **[Microsoft SharePoint](sharepoint.md)** | Document libraries in SharePoint Online and SharePoint Server. |
| **[Google Drive](googledrive.md)** | My Drive and shared drives. |
| **[Dropbox](dropbox.md)** | Dropbox with support to share and request files. |
| **[Box](box.md)** | Box with multi-factor authentication using the Box API. |
| **[pCloud](pcloud.md)** | pCloud accounts in the US and EU data regions using the pCloud API. |
| **[Nextcloud & ownCloud](webdav/nextcloud.md)** | Self-hosted or managed Nextcloud and ownCloud with support for sharing and versions. |
| **[DRACOON](dracoon.md)** | Enterprise file sharing from ISO 27001 certified data centers with end-to-end encryption. |
| **[Files.com](files.com.md)** | Files.com REST API with two-factor authentication. |

## Research Data Management

| Protocol | Description |
|---|---|
| **[iRODS](irods.md)** | Integrated Rule-Oriented Data System used by research organizations and government agencies. |

## Content Delivery Networks

Distribute files from edge locations all over the world. Configure [Amazon CloudFront](cdn/cloudfront.md) distributions for S3 buckets or with a custom origin for FTP, SFTP and WebDAV servers, and [Akamai](cdn/akamai.md) for Rackspace Cloud Files, from the [Info](../cyberduck/info.md#cdn-panel) window. Refer to [Content Delivery Networks](cdn/index.md).

## Connection Profiles

[Connection profiles](profiles/index.md) are plugins with preconfigured settings for a hosting provider or a custom deployment, such as a non-default port, path or authentication method. You can [contribute](profiles/index.md#contributing-connection-profiles) a profile for your service.

## Local Disk

Open a window to browse your local hard disk to drag files for download or upload to a remote server from within the application. You can browse [Cryptomator Vaults](../cryptomator/index.md#access-vaults-on-local-disk) stored on your computer.

:::{warning}
If folder contents are not shown, make sure to grant access from Mountain Duck in *System Settings → Privacy & Security → Files and Folders*.
:::
