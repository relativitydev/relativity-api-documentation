# Relativity.Transfer.SDK Version Compatibility

[![nuget](https://img.shields.io/nuget/v/Relativity.Transfer.SDK.svg)](https://www.nuget.org/packages/Relativity.Transfer.SDK)

The Relativity Transfer .NET SDK package.

## v4.11.1

### Release Notes

#### New Features and Improvements:
- Added a public `MaxHttpConnections` option to the transfer options (`UploadDirectoryOptions`, `UploadFileOptions`, `UploadListOfItemsOptions`, `DownloadDirectoryOptions`, `DownloadFileOptions`) — allows limiting the number of concurrent HTTP connections used by a transfer, down to a single connection, in network environments with a limited number of TCP connections or ports (for example restrictive firewalls or NAT devices). The default is `Environment.ProcessorCount * 8`; a value outside the range from `1` to the default throws `ArgumentOutOfRangeException`.
- Reduced peak memory usage during enumeration of large directory trees and improved enumeration performance for unevenly shaped trees.
- Fixed directory download counting one empty directory too many and reporting an extra item for the source root.
- Fixed the file path reported for failed items in transfers to a fileshare.
- Improved error categorization — more precise classification of downloads to unsupported network drives, OneDrive and cloud-sync provider failures, Azure Storage operation timeouts and `ERROR_GEN_FAILURE` I/O errors.
- Updated `Azure.Storage.Files.DataLake` to version 12.25.0.
- Security: pinned `System.Text.RegularExpressions` to version 4.3.1, remediating the Regular Expression Denial of Service advisory GHSA-cmhx-cq75-c4mj.

### Supported Relativity Version Range

Lowest Version | Highest Version
--- | ---
13.2.0.0 | Latest

## v4.6.3

### Release Notes

#### New Features and Improvements:
- Introduced Relativity-to-Relativity (R1→R1) transfer support — allows transferring files directly between Relativity instances using reference tokens.
- Added configurable network timeout for transfer operations.
- Added `SkipTopLevelDirectory` and `JobCancellationToken` options for cloud upload.
- Improved download reliability — item-level retry for transient failures such as expired tokens and file sharing violations.
- Added potential issues detection during transfer enumeration.
- Improved error categorization — more precise classification of network, disk, access, and system errors.
- Enhanced diagnostics for forbidden-response failures to aid troubleshooting of firewall and VPN-related issues.

### Supported Relativity Version Range

Lowest Version | Highest Version
--- | ---
13.2.0.0 | Latest

## v4.2.2

### Release Notes

#### New Features and Improvements:
- Introduced interface for Cloud to RelativityOne Transfers. Allowing users to transfer from Azure Blob Storage to Relativity via SasUrl.
- Introduced new infrastructure — improved system stability and resilience.
- Added automatic retrying of internal requests during transient issues — improved resilience and overall application stability.
- Enhanced transfer metrics — expanded the scope and accuracy of data collected for transfer analysis and investigation.
- Improved exception handling and error categorization — introduced more precise error classification and more reliable exception capture to strengthen diagnostics and robustness.

### Supported Relativity Version Range

Lowest Version | Highest Version
--- | ---
13.2.0.0 | Latest
