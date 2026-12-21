Features
====

Not all features are available for every protocol. Features depend on the capabilities of the protocol and in some cases on the server or account type. The tables below list optional features and their support by protocol.

| Symbol | Description |
|:---:|---|
| ✅ | Supported |
| ☑️ | Limited support or depending on server configuration. Refer to the footnote for details. |
| ❌ | Not supported |

## Files and Folders

- **Server-Side Copy**: Copy files on the server without downloading and uploading the file contents again.
- **Recursive Copy, Move and Delete**: Copy, move or delete a folder including its contents with a single request. Otherwise every file contained in the folder is processed individually.
- **Trash**: Move files to the trash of the account instead of deleting them permanently.
- **Symbolic Links**: Display and create symbolic links.
- **Server-Side Search**: Search for files using the search function of the server. Otherwise the search is performed by recursively listing folders.

| Protocol | Server-Side Copy | Recursive Copy | Recursive Move | Recursive Delete | Trash | Symbolic Links | Server-Side Search |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [Local Disk](index.md#local-disk) | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| [SFTP](sftp/index.md) | ☑️[^sftp-copy] | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ |
| [FTP](ftp.md) | ❌ | ❌ | ✅ | ☑️[^ftp-rmdir] | ❌ | ☑️[^ftp-symlink] | ❌ |
| [SMB](smb.md) | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [WebDAV](webdav/index.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Nextcloud](webdav/nextcloud.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [ownCloud & OpenCloud](webdav/nextcloud.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Amazon S3](s3/index.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [Google Cloud Storage](googlecloudstorage.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [OpenStack Swift](openstack/index.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [Windows Azure](azure.md) | ✅ | ❌ | ☑️[^azure-hns] | ☑️[^azure-hns] | ❌ | ❌ | ❌ |
| [Backblaze B2](b2.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [Dropbox](dropbox.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| [Google Drive](googledrive.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| [Microsoft OneDrive](onedrive.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Microsoft SharePoint](sharepoint.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Box](box.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Files.com](files.com.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [DRACOON](dracoon.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| [iRODS](irods.md) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Spectra BlackPearl](spectra.md) | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |

## Transfers

- **Modification Date**: Retain the modification date of files uploaded.
- **Resume Download**: Resume interrupted downloads and read from arbitrary offsets in files.
- **Random Write**: Write at arbitrary offsets in existing files without uploading the complete file.
- **Multipart Upload**: Upload large files in multiple segments in parallel.
- **Server-Side Checksum Verification**: The checksum of the file is calculated prior to the upload and sent with the request for the server to verify the integrity of the file received.
- **Client-Side Checksum Verification**: The checksum of the file is calculated while uploading and compared with the checksum returned by the server when the upload is complete.
- **Transfer Acceleration**: Use [Amazon S3 Transfer Acceleration](s3/index.md#transfer-acceleration) for uploads and downloads.

:::{admonition} Mountain Duck
:class: attention

Protocols with limited support for modification dates only allow to set the modification for new files uploaded but not changing it later.
:::

| Protocol | Modification Date | Resume Download | Random Write | Multipart Upload | Server-Side Checksum Verification | Client-Side Checksum Verification | Transfer Acceleration |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [Local Disk](index.md#local-disk) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| [SFTP](sftp/index.md) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| [FTP](ftp.md) | ☑️[^ftp-mtime] | ☑️[^ftp-rest] | ❌ | ❌ | ❌ | ❌ | ❌ |
| [SMB](smb.md) | ☑️[^mtime-upload] | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| [WebDAV](webdav/index.md) | ☑️[^dav-mtime] | ✅ | ☑️[^dav-iis] | ❌ | ❌ | ❌ | ❌ |
| [Nextcloud](webdav/nextcloud.md) | ☑️[^mtime-upload] | ✅ | ❌ | ☑️[^nc-chunking] | ✅ | ❌ | ❌ |
| [ownCloud & OpenCloud](webdav/nextcloud.md) | ☑️[^mtime-upload] | ✅ | ❌ | ☑️[^oc-tus] | ☑️[^oc-tus-checksum] | ❌ | ❌ |
| [Amazon S3](s3/index.md) | ☑️[^mtime-upload] | ✅ | ❌ | ✅ | ☑️[^multipart-checksum] | ☑️[^multipart-checksum] | ☑️[^s3-aws] |
| [Google Cloud Storage](googlecloudstorage.md) | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| [OpenStack Swift](openstack/index.md) | ❌ | ✅ | ❌ | ✅ | ☑️[^multipart-checksum] | ☑️[^multipart-checksum] | ❌ |
| [Windows Azure](azure.md) | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| [Backblaze B2](b2.md) | ☑️[^mtime-upload] | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ |
| [Dropbox](dropbox.md) | ☑️[^mtime-upload] | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| [Google Drive](googledrive.md) | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| [Microsoft OneDrive](onedrive.md) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [Microsoft SharePoint](sharepoint.md) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [Box](box.md) | ☑️[^mtime-upload] | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ |
| [Files.com](files.com.md) | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| [DRACOON](dracoon.md) | ✅ | ☑️[^sds-encrypted] | ❌ | ✅ | ❌ | ❌ | ❌ |
| [iRODS](irods.md) | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| [Spectra BlackPearl](spectra.md) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |

## Permissions and Metadata

- **UNIX Permissions**: Read and change UNIX file permissions in *File → Info → Permissions*.
- **Access Control (ACL)**: Read and change access control lists in *File → Info → Permissions*.
- **Metadata**: Read and edit custom metadata in *File → Info → Metadata*.
- **Content Type**: Set the MIME content type for files uploaded.
- **Locking**: Lock files on the server when opening documents for editing with [Mountain Duck](../mountainduck/locking.md).
- **Quota**: Display the used and available storage space.

| Protocol | UNIX Permissions | Access Control (ACL) | Metadata | Content Type | Locking | Quota |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| [Local Disk](index.md#local-disk) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [SFTP](sftp/index.md) | ✅ | ❌ | ❌ | ❌ | ❌ | ☑️[^sftp-quota] |
| [FTP](ftp.md) | ☑️[^ftp-chmod] | ❌ | ❌ | ❌ | ❌ | ❌ |
| [SMB](smb.md) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [WebDAV](webdav/index.md) | ❌ | ❌ | ✅ | ❌ | ✅ | ☑️[^dav-quota] |
| [Nextcloud](webdav/nextcloud.md) | ❌ | ❌ | ✅ | ❌ | ☑️[^nc-lock] | ☑️[^dav-quota] |
| [ownCloud & OpenCloud](webdav/nextcloud.md) | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ |
| [Amazon S3](s3/index.md) | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Google Cloud Storage](googlecloudstorage.md) | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [OpenStack Swift](openstack/index.md) | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| [Windows Azure](azure.md) | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Backblaze B2](b2.md) | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ |
| [Dropbox](dropbox.md) | ❌ | ❌ | ❌ | ❌ | ☑️[^dropbox-pro] | ✅ |
| [Google Drive](googledrive.md) | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ |
| [Microsoft OneDrive](onedrive.md) | ❌ | ❌ | ❌ | ❌ | ✅ | ☑️[^onedrive-quota] |
| [Microsoft SharePoint](sharepoint.md) | ❌ | ❌ | ❌ | ❌ | ✅ | ☑️[^sharepoint-quota] |
| [Box](box.md) | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| [Files.com](files.com.md) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| [DRACOON](dracoon.md) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| [iRODS](irods.md) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [Spectra BlackPearl](spectra.md) | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |

## Versioning and Sharing

- **File Versions**: List and revert to previous versions of a file.
- **Share Links**: Create a link to share a file or folder with others.
- **Thumbnails**: Display file thumbnails from the server.

| Protocol | File Versions | Share Links | Thumbnails |
|---|:---:|:---:|:---:|
| [Local Disk](index.md#local-disk) | ❌ | ❌ | ❌ |
| [SFTP](sftp/index.md) | ❌ | ❌ | ❌ |
| [FTP](ftp.md) | ❌ | ❌ | ❌ |
| [SMB](smb.md) | ❌ | ❌ | ❌ |
| [WebDAV](webdav/index.md) | ❌ | ❌ | ❌ |
| [Nextcloud](webdav/nextcloud.md) | ☑️[^nc-versions] | ✅ | ❌ |
| [ownCloud & OpenCloud](webdav/nextcloud.md) | ☑️[^nc-versions] | ✅ | ✅ |
| [Amazon S3](s3/index.md) | ✅ | ✅ | ❌ |
| [Google Cloud Storage](googlecloudstorage.md) | ✅ | ✅ | ❌ |
| [OpenStack Swift](openstack/index.md) | ❌ | ❌ | ❌ |
| [Windows Azure](azure.md) | ❌ | ❌ | ❌ |
| [Backblaze B2](b2.md) | ✅ | ✅ | ❌ |
| [Dropbox](dropbox.md) | ✅ | ✅ | ✅ |
| [Google Drive](googledrive.md) | ☑️[^drive-versions] | ✅ | ✅ |
| [Microsoft OneDrive](onedrive.md) | ✅ | ✅ | ✅ |
| [Microsoft SharePoint](sharepoint.md) | ✅ | ✅ | ✅ |
| [Box](box.md) | ❌ | ✅ | ✅ |
| [Files.com](files.com.md) | ❌ | ✅ | ❌ |
| [DRACOON](dracoon.md) | ✅ | ✅ | ❌ |
| [iRODS](irods.md) | ❌ | ❌ | ❌ |
| [Spectra BlackPearl](spectra.md) | ☑️[^spectra-revert] | ❌ | ❌ |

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

[^sftp-copy]: Requires support from server for the `copy-file` or `copy-data` SFTP extension. Otherwise files are copied by downloading and uploading the file again.
[^sftp-quota]: Requires support from server for the `space-available` or `statvfs@openssh.com` SFTP extension.
[^ftp-rmdir]: Requires support from server for `SITE RMDIR` such as with ProFTPD `mod_site_misc`.
[^ftp-symlink]: Requires support from server for `SITE SYMLINK`.
[^ftp-mtime]: Requires support from server for `MFMT`, `SITE UTIME` or `MDTM` extensions to set the modification date.
[^ftp-rest]: Requires support from server for `REST STREAM`.
[^ftp-chmod]: Not supported for servers with a Windows NT system type.
[^dav-mtime]: Saving the modification dates requires support from server storing metadata in custom namespace.
[^dav-iis]: Not supported for Microsoft IIS.
[^dav-quota]: Requires support from server for quota properties defined in RFC 4331.
[^mtime-upload]: Modification date can only be set for new files uploaded but not changed later.
[^azure-hns]: Only for storage accounts with hierarchical namespace enabled (Azure Data Lake Storage).
[^nc-chunking]: Requires chunked upload capability enabled on the server.
[^oc-tus]: Requires support for resumable uploads (TUS) on the server such as with ownCloud Infinite Scale and OpenCloud.
[^nc-lock]: Requires the *Files Lock* app (`files_lock`) installed and enabled on the server.
[^nc-versions]: Requires the versioning capability enabled on the server.
[^dropbox-pro]: Only available for Dropbox Professional, Standard, Advanced and Enterprise accounts.
[^drive-versions]: Previous versions can be listed but not reverted to.
[^sds-encrypted]: Not supported in encrypted data rooms.
[^spectra-revert]: Reverting to a previous version only.
[^multipart-checksum]: Not supported for multipart uploads of large files.
[^oc-tus-checksum]: For resumable uploads (TUS) requires the checksum extension supported by the server.
[^onedrive-quota]: Only supported when setting the *Path* in the bookmark configuration to a folder different from `/`.
[^sharepoint-quota]: Only supported when setting the *Path* in the bookmark configuration to a *Drives* folder in a SharePoint site folder.
[^s3-aws]: Only for Amazon Web Services (AWS) S3.
