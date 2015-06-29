Welcome to the AzureBlobStorageSync wiki!

There are two major components to this tool:

- [_AzureBlobStorageSync_](https://github.com/bornsql/azureblobstoragesync/wiki/AzureBlobStorageSync) - command-line tool that synchronises any SQL Server backup folder with Azure Blob Storage.

- [_AzureBlobStorageRestore_](https://github.com/bornsql/azureblobstoragesync/wiki/AzureBlobStorageRestore) - command-line tool that restores a SQL Server database from Azure Blob Storage, only knowing the database name.

**Important Note**

This tool would not be possible without [Ola Hallengren's Maintenance Solution](https://ola.hallengren.com/), which provides a well-known, strong, naming convention for SQL Server database backup files.

If you do not use Ola's solution, the Sync and Restore tools may not work as advertised.