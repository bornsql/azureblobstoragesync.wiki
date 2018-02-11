### What?

When restoring your on-premises SQL Server database files from a UNC path, you need to know the path, a username and password to connect to the UNC path, and the name of the database.

If you have more than one database backing up to the same UNC path, with the same database name (e.g. different instances), this tool will fail. It is recommended that you back up each instance to a separate UNC path.

Once you have compiled the assembly, you will have the following files:

- **FileStorageRestore.exe** _(Command-line executable that runs the restore)_
- **FileStorageRestore.exe.config** _(Configuration file for the command-line executable)_
- **connections.config** _(Configuration file containing the Azure Storage Primary Access Key)_
- **Microsoft.Azure.KeyVault.Core.dll** _(Azure Keyvault Storage Library, via NuGet)_
- **Microsoft.Windows.Azure.Storage.dll** _(Azure Storage Library, via NuGet)_
- **RemoteStorageHelper.dll** _(Library with all the sync and restore methods)_

The command-line executable relies on the [_FileStorageRestore.exe.config_][1] file for its settings.

### How?

This tool can be run manually in the case of emergency, or as part of a process to test database backups.

As long as the working directory is set correctly, and that all requisite files are in that working directory, the testing process can be scripted in almost any manner, because the name of the generated restore script is fully customisable.

Files will download from smallest to largest, or in alphabetical order. A file is downloaded even if the local version exists, if the sizes do not match.

[1]:	https://github.com/bornsql/azureblobstoragesync/wiki/FileRestore-Configuration