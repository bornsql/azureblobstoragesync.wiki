To synchronise your on-premises SQL Server database files with Azure Blob Storage, you need an Azure Storage account, as well as a Container for storing the files.

Additionally, this tool is more effective with smaller SQL Server databases, as there is currently a 1 TB size limit with Azure Blob Storage.

If you have more than one database backing up to the same Container, with the same database name (e.g. different instances), this tool will fail. It is recommended that you back up each instance to a separate Container.

Once you have compiled the assembly, you will have the following files:

- **AzureBlobStorageHelper.dll** _(Library with all the sync and restore methods)_
- **AzureBlobStorageSync.exe** _(Command-line executable that runs the sync)_
- **AzureBlobStorageSync.exe.config** _(Configuration file for the command-line executable)_
- **connections.config** _(Configuration file containing the Azure Storage Primary Access Key)_
- **Microsoft.Windows.Azure.Storage.dll** _(Azure Storage Library, via NuGet))_

The command-line executable relies on the [_AzureBlobStorageSync.exe.config_](https://github.com/bornsql/azureblobstoragesync/wiki/AzureBlobStorageSync.exe.config) file for its settings.