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
files.com
dracoon
irods
spectra
:::

All major server and cloud storage protocols are supported to connect to just about any server or cloud storage. Support for the listed protocols and [connection profiles](profiles/index.md) is available in [Cyberduck](../cyberduck/index.md), [Cyberduck CLI](../cli/index.md) and [Mountain Duck](../mountainduck/index.md).

## [FTP](ftp.md)

With support for secure TLS connections and custom origin [Amazon CloudFront (Content Delivery Network) distribution](../protocols/cdn/cloudfront) option.

## [Amazon S3](s3/index.md)

Transfer files to your S3 account and browse the S3 buckets and files in a hierarchical way. Supports Amazon Web Services (AWS) and many third party providers.

- [S3 providers](s3/providers.md)

## [Google Cloud Storage](googlecloudstorage.md)

Transfer files to your Google Storage account and browse files, manage ACLs and bucket configurations.

## [Backblaze B2](b2.md)

Backblaze B2 Cloud Storage is ¼ of the price of Amazon S3

## [WebDAV](webdav/index.md)

Connect to any WebDAV compliant server using both HTTP and HTTP/SSL and custom origin [Amazon CloudFront (Content Delivery Network) distribution](cdn/cloudfront.md) option.

- [WebDAV providers](webdav/index.md#providers)

## [SSH/SFTP](sftp/index.md)

Advanced configuration for SSH connections using public key authentication and custom origin [Amazon CloudFront (Content Delivery Network) distribution](cdn/cloudfront.md) option.

## [SMB](smb.md)

SMB (Server Message Block) is used to access Windows File Shares.

## [OpenStack Object Storage](openstack/index.md)

Connect to cloud storage providers using OpenStack Swift for the storage protocol. Includes support for [Rackspace Cloud Files](openstack/cloudfiles).

- [OpenStack Providers](openstack/index.md#third-party-providers)

## [Windows Azure](azure.md)

Massively scalable object storage for unstructured data.

## [Microsoft OneDrive](onedrive.md)

Access OneDrive without syncing to your computer.

## [Microsoft SharePoint](sharepoint.md)

Connect to SharePoint Server and SharePoint Online.

## [Google Drive](googledrive.md)

Access all your documents and upload files of any type to use your Google Drive account for storage.

## [Box](box.md)

Simple, secure file sharing and collaboration from anywhere.

## [Dropbox](dropbox.md)

Access Dropbox without syncing to your computer.

## [DRACOON](dracoon.md)

A highly secure, platform-independent enterprise filesharing solution

## [Files.com](files.com.md)

Files.com is Smart Cloud Storage for modern teams

## [iRODS](irods.md)

The Integrated Rule-Oriented Data System (iRODS) is an open source data management software used by research organizations and government agencies worldwide.

## [Spectra BlackPearl Deep Storage Gateway](spectra.md)

## Local Disk
Open a window to browse your local hard disk to drag files for download or upload to a remote server from within the application. You can browse [Cryptomator Vaults](../cryptomator/index.md#access-vaults-on-local-disk) stored on your computer.

:::{warning}
If folder contents are not shown, make sure to grant access from Mountain Duck in *System Settings → Privacy & Security → Files and Folders*.
:::

## Features

Refer to [Features](features.md) for an overview of optional features such as modification date retention, versioning or sharing supported by each protocol.
