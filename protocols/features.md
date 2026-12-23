Features
====

Not all features are available for every protocol. Features depend on the capabilities of the protocol and in some cases on the server or account type. The tables below list optional features and their support by protocol.

| Symbol | Description |
|:---:|---|
| ✅ | Supported |
| ☑️ | Limited support or depending on server configuration. Refer to the notes below the table for details. |
| ❌ | Not supported |

## Files and Folders

- **Server-Side Copy**: Copy files on the server without downloading and uploading the file contents again.
- **Recursive Copy, Move and Delete**: Copy, move or delete a folder including its contents with a single request. Otherwise every file contained in the folder is processed individually.
- **Symbolic Links**: Display and create symbolic links.
- **Server-Side Search**: Search for files using the search function of the server. Otherwise the search is performed by recursively listing folders.

| Protocol | Server-Side Copy | Recursive Copy | Recursive Move | Recursive Delete | Symbolic Links | Server-Side Search |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| [Local Disk](index.md#local-disk) | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| [SFTP](sftp/index.md) | ☑️ | ❌ | ✅ | ❌ | ✅ | ❌ |
| [FTP](ftp.md) | ❌ | ❌ | ✅ | ☑️ | ☑️ | ❌ |
| [SMB](smb.md) | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ |
| [WebDAV](webdav/index.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Nextcloud](webdav/nextcloud.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [ownCloud & OpenCloud](webdav/nextcloud.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Amazon S3](s3/index.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [Google Cloud Storage](googlecloudstorage.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [OpenStack Swift](openstack/index.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [Windows Azure](azure.md) | ✅ | ❌ | ☑️ | ☑️ | ❌ | ❌ |
| [Backblaze B2](b2.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [Dropbox](dropbox.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| [Google Drive](googledrive.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| [Microsoft OneDrive](onedrive.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Microsoft SharePoint](sharepoint.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Box](box.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [pCloud](pcloud.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Files.com](files.com.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [DRACOON](dracoon.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| [iRODS](irods.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Spectra BlackPearl](spectra.md) | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |

:::{admonition} Limited Support
:class: attention

- **SFTP**: *Server-Side Copy* requires support from server for the `copy-file` or `copy-data` SFTP extension. Otherwise files are copied by downloading and uploading the file again.
- **FTP**: *Recursive Delete* requires support from server for `SITE RMDIR` such as with ProFTPD `mod_site_misc`. *Symbolic Links* requires support from server for `SITE SYMLINK`.
- **Windows Azure**: *Recursive Move* and *Recursive Delete* are only supported for storage accounts with hierarchical namespace enabled (Azure Data Lake Storage).
:::

## Transfers

- **Modification Date**: Retain the modification date of files uploaded.
- **Resume Download**: Resume interrupted downloads and read from arbitrary offsets in files.
- **Multipart Upload**: Upload large files in multiple segments in parallel.
- **Server-Side Checksum Verification**: The checksum of the file is calculated prior to the upload and sent with the request for the server to verify the integrity of the file received. Requires *Preferences → Transfers → Checksum → Uploads → Verify checksum* to be enabled unless the checksum is required by the server.
- **Client-Side Checksum Verification**: The checksum of the file is calculated while uploading and compared with the checksum returned by the server when the upload is complete. Requires *Preferences → Transfers → Checksum → Uploads → Verify checksum* to be enabled.

:::{admonition} Mountain Duck
:class: attention

Protocols with limited support for modification dates only allow to set the modification for new files uploaded but not changing it later.
:::

| Protocol | Modification Date | Resume Download | Multipart Upload | Server-Side Checksum Verification | Client-Side Checksum Verification |
|---|:---:|:---:|:---:|:---:|:---:|
| [Local Disk](index.md#local-disk) | ✅ | ✅ | ❌ | ❌ | ❌ |
| [SFTP](sftp/index.md) | ✅ | ✅ | ❌ | ❌ | ❌ |
| [FTP](ftp.md) | ☑️ | ☑️ | ❌ | ❌ | ❌ |
| [SMB](smb.md) | ☑️ | ✅ | ❌ | ❌ | ❌ |
| [WebDAV](webdav/index.md) | ☑️ | ✅ | ❌ | ❌ | ❌ |
| [Nextcloud](webdav/nextcloud.md) | ☑️ | ✅ | ☑️ | ✅ | ❌ |
| [ownCloud & OpenCloud](webdav/nextcloud.md) | ☑️ | ✅ | ☑️ | ☑️ | ❌ |
| [Amazon S3](s3/index.md) | ☑️ | ✅ | ✅ | ☑️ | ☑️ |
| [Google Cloud Storage](googlecloudstorage.md) | ✅ | ✅ | ❌ | ❌ | ✅ |
| [OpenStack Swift](openstack/index.md) | ❌ | ✅ | ✅ | ☑️ | ☑️ |
| [Windows Azure](azure.md) | ❌ | ✅ | ❌ | ✅ | ❌ |
| [Backblaze B2](b2.md) | ☑️ | ✅ | ✅ | ✅ | ✅ |
| [Dropbox](dropbox.md) | ☑️ | ✅ | ❌ | ❌ | ✅ |
| [Google Drive](googledrive.md) | ✅ | ✅ | ❌ | ❌ | ✅ |
| [Microsoft OneDrive](onedrive.md) | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Microsoft SharePoint](sharepoint.md) | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Box](box.md) | ☑️ | ✅ | ✅ | ✅ | ✅ |
| [pCloud](pcloud.md) | ☑️ | ✅ | ❌ | ❌ | ❌ |
| [Files.com](files.com.md) | ✅ | ✅ | ✅ | ❌ | ❌ |
| [DRACOON](dracoon.md) | ✅ | ☑️ | ✅ | ❌ | ❌ |
| [iRODS](irods.md) | ✅ | ✅ | ❌ | ✅ | ❌ |
| [Spectra BlackPearl](spectra.md) | ❌ | ❌ | ❌ | ✅ | ❌ |

:::{admonition} Limited Support
:class: attention

- **FTP**: *Modification Date* requires support from server for `MFMT`, `SITE UTIME` or `MDTM` extensions. *Resume Download* requires support from server for `REST STREAM`.
- **SMB**, **Nextcloud**, **ownCloud & OpenCloud**, **Amazon S3**, **Backblaze B2**, **Dropbox**, **Box**, **pCloud**: *Modification Date* can only be set for new files uploaded but not changed later.
- **WebDAV**: *Modification Date* requires support from server storing metadata in custom namespace.
- **Nextcloud**: *Multipart Upload* requires chunked upload capability enabled on the server.
- **ownCloud & OpenCloud**: *Multipart Upload* requires support for resumable uploads (TUS) on the server such as with ownCloud Infinite Scale and OpenCloud. *Server-Side Checksum Verification* for resumable uploads requires the checksum extension supported by the server.
- **Amazon S3**, **OpenStack Swift**: *Server-Side Checksum Verification* and *Client-Side Checksum Verification* are not supported for multipart uploads of large files.
- **Amazon S3**: *Server-Side Checksum Verification* is always enabled for buckets with Object Lock enabled.
- **Box**: *Server-Side Checksum Verification* is always enabled.
- **DRACOON**: *Resume Download* is not supported in encrypted data rooms.
:::

## Permissions and Metadata

- **UNIX Permissions**: Read and change UNIX file permissions in *File → Info → Permissions*.
- **Access Control (ACL)**: Read and change access control lists in *File → Info → Permissions*.
- **Metadata**: Read and edit custom metadata in *File → Info → Metadata*.
- **Content Type**: Set the MIME content type for files uploaded.
- **Locking**: Lock files on the server when opening documents for editing. Only available in [Mountain Duck](../mountainduck/locking.md).
- **Quota**: Display the used and available storage space as the disk space of the mounted volume. Only available in [Mountain Duck](../mountainduck/connect/index.md#quota-support).

| Protocol | UNIX Permissions | Access Control (ACL) | Metadata | Content Type | Locking | Quota |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| [Local Disk](index.md#local-disk) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [SFTP](sftp/index.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ☑️ |
| [FTP](ftp.md) | ☑️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [SMB](smb.md) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [WebDAV](webdav/index.md) | ❌ | ❌ | ✅ | ❌ | ✅ | ☑️ |
| [Nextcloud](webdav/nextcloud.md) | ❌ | ❌ | ✅ | ❌ | ☑️ | ☑️ |
| [ownCloud & OpenCloud](webdav/nextcloud.md) | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ |
| [Amazon S3](s3/index.md) | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Google Cloud Storage](googlecloudstorage.md) | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [OpenStack Swift](openstack/index.md) | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| [Windows Azure](azure.md) | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Backblaze B2](b2.md) | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Dropbox](dropbox.md) | ❌ | ❌ | ❌ | ❌ | ☑️ | ✅ |
| [Google Drive](googledrive.md) | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ |
| [Microsoft OneDrive](onedrive.md) | ❌ | ❌ | ❌ | ❌ | ✅ | ☑️ |
| [Microsoft SharePoint](sharepoint.md) | ❌ | ❌ | ❌ | ❌ | ✅ | ☑️ |
| [Box](box.md) | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| [pCloud](pcloud.md) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [Files.com](files.com.md) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| [DRACOON](dracoon.md) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [iRODS](irods.md) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [Spectra BlackPearl](spectra.md) | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |

:::{admonition} Limited Support
:class: attention

- **SFTP**: *Quota* requires support from server for the `space-available` or `statvfs@openssh.com` SFTP extension.
- **FTP**: *UNIX Permissions* are not supported for servers with a Windows NT system type.
- **WebDAV**, **Nextcloud**: *Quota* requires support from server for quota properties defined in RFC 4331.
- **Nextcloud**: *Locking* requires the *Files Lock* app (`files_lock`) installed and enabled on the server.
- **Dropbox**: *Locking* is only available for Dropbox Professional, Standard, Advanced and Enterprise accounts.
- **Microsoft OneDrive**: *Quota* is only supported when setting the *Path* in the bookmark configuration to a folder different from `/`.
- **Microsoft SharePoint**: *Quota* is only supported when setting the *Path* in the bookmark configuration to a *Drives* folder in a SharePoint site folder.
:::

## Versioning and Sharing

- **File Versions**: List and revert to previous versions of a file.
- **Download Share Links**: Create a link to [share](../cyberduck/share.md) a file or folder with others using *File → Share…*.
- **Upload Share Links**: Create a link for others to [upload](../cyberduck/share.md) files to a folder using *File → Request files…*.
- **Thumbnails**: Display file thumbnails from the server. Only available in [Mountain Duck](../mountainduck/index.md).

| Protocol | File Versions | Download Share Links | Upload Share Links | Thumbnails |
|---|:---:|:---:|:---:|:---:|
| [Local Disk](index.md#local-disk) | ❌ | ❌ | ❌ | ❌ |
| [SFTP](sftp/index.md) | ❌ | ❌ | ❌ | ❌ |
| [FTP](ftp.md) | ❌ | ❌ | ❌ | ❌ |
| [SMB](smb.md) | ❌ | ❌ | ❌ | ❌ |
| [WebDAV](webdav/index.md) | ❌ | ❌ | ❌ | ❌ |
| [Nextcloud](webdav/nextcloud.md) | ☑️ | ✅ | ✅ | ❌ |
| [ownCloud & OpenCloud](webdav/nextcloud.md) | ☑️ | ✅ | ✅ | ✅ |
| [Amazon S3](s3/index.md) | ✅ | ✅ | ❌ | ❌ |
| [Google Cloud Storage](googlecloudstorage.md) | ✅ | ✅ | ❌ | ❌ |
| [OpenStack Swift](openstack/index.md) | ❌ | ❌ | ❌ | ❌ |
| [Windows Azure](azure.md) | ❌ | ❌ | ❌ | ❌ |
| [Backblaze B2](b2.md) | ✅ | ✅ | ❌ | ❌ |
| [Dropbox](dropbox.md) | ✅ | ✅ | ✅ | ✅ |
| [Google Drive](googledrive.md) | ☑️ | ✅ | ❌ | ✅ |
| [Microsoft OneDrive](onedrive.md) | ✅ | ✅ | ❌ | ✅ |
| [Microsoft SharePoint](sharepoint.md) | ✅ | ✅ | ❌ | ✅ |
| [Box](box.md) | ❌ | ✅ | ❌ | ✅ |
| [pCloud](pcloud.md) | ❌ | ✅ | ❌ | ✅ |
| [Files.com](files.com.md) | ❌ | ✅ | ❌ | ❌ |
| [DRACOON](dracoon.md) | ✅ | ✅ | ✅ | ❌ |
| [iRODS](irods.md) | ❌ | ❌ | ❌ | ❌ |
| [Spectra BlackPearl](spectra.md) | ☑️ | ❌ | ❌ | ❌ |

:::{admonition} Limited Support
:class: attention

- **Nextcloud**, **ownCloud & OpenCloud**: *File Versions* requires the versioning capability enabled on the server.
- **Google Drive**: Previous versions can be listed but not reverted to.
- **Spectra BlackPearl**: *File Versions* is limited to reverting to a previous version.
:::

## Bucket and Container Configuration

Configuration options available in *File → Info* for buckets and containers of object storage protocols.

- **Region**: Choose the region for new buckets or containers.
- **Versioning Configuration**: Enable or suspend versioning for a bucket.
- **Lifecycle**: Configure lifecycle rules to transition or delete files after a given number of days.
- **Access Logging**: Enable server access logging.
- **Storage Class**: Choose the storage class for files.
- **Encryption**: Choose server-side encryption for files.
- **Restore from Archive**: Restore files archived in the *Glacier* storage class.

| Protocol | Region | Versioning Configuration | Lifecycle | Access Logging | Storage Class | Encryption | Restore from Archive |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [Amazon S3](s3/index.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Google Cloud Storage](googlecloudstorage.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [OpenStack Swift](openstack/index.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [Windows Azure](azure.md) | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| [Backblaze B2](b2.md) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Spectra BlackPearl](spectra.md) | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

## Other

- **Send Command**: Send arbitrary commands to the server is supported for [SFTP](sftp/index.md) and [FTP](ftp.md).
- **Archives**: Create and expand archives on the server is supported for [SFTP](sftp/index.md).
