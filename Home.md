# Remote Storage Sync and Restore

There are two major components to this tool (and two assemblies for each component):

- ***Sync*** - command-line tool that synchronises any SQL Server backup folder with a remote storage location (currently supporting Azure Blob Storage, and UNC paths).

- ***Restore*** - command-line tool that restores a SQL Server database from a remote storage location (currently supporting Azure Blob Storage, and UNC paths), knowing just the database name.

## Sync Component

- [_AzureBlobStorageSync_][1] - command-line tool that synchronises any SQL Server backup folder with Azure Blob Storage.

- [_FileStorageSync_][2] - command-line tool that synchronises any SQL Server backup folder with a UNC path (e.g. `\\SERVER\share`).

## Restore Component

- [_AzureBlobStorageRestore_][3] - command-line tool that restores a SQL Server database from Azure Blob Storage, only knowing the database name.

- [_FileStorageRestore_][4] - command-line tool that restores a SQL Server database from a UNC path (e.g. `\\SERVER\share`), only knowing the database name.

### Important Note

This tool would not be possible without [Ola Hallengren's Maintenance Solution][5], which provides a well-known, strong, naming convention for SQL Server database backup files.

If you do not use Ola's solution, the Sync and Restore tools may not work as advertised.

[1]:	https://github.com/bornsql/azureblobstoragesync/wiki/AzureSync
[2]:	https://github.com/bornsql/azureblobstoragesync/wiki/FileSync
[3]:	https://github.com/bornsql/azureblobstoragesync/wiki/AzureRestore
[4]:	https://github.com/bornsql/azureblobstoragesync/wiki/FileRestore
[5]:	https://ola.hallengren.com/