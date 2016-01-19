The **AzureBlobStorageSync.exe.config** file includes a user-configurable section called `<appSettings>`, which looks similar to this:

    <appSettings>
        <add key="Container" value="name_of_container" />
        <add key="LocalPath" value="C:\SQLData\Backup" />
		<add key="CopyFilesToAzure" value="True" />
		<add key="DownloadFilesFromAzure" value="False" />
		<add key="DeleteMissingFilesFromAzure" value="False" />
		<add key="DeleteExplicitFilesFromAzure" value="False" />
		<add key="ExplicitFilesToDeleteMatchingString" value="file_name_string" />
    </appSettings>

###Container

This is the name of the Azure Blob Storage Container you create in the Azure Portal. Note that this is not the same as the Storage Account, which is configured in the _connections.config_ file.

###LocalPath

This is the location of your on-premises SQL Server database backups. This value will also accept a UNC path if you wish to run the Sync tool from a separate machine.

This value will be the same as the default Backup location specified when you configure [Ola Hallengren's Maintenance Solution](https://ola.hallengren.com/), usually in the form `C:\SQLData\Backup`.

###CopyFilesToAzure

This is a boolean setting which, if `True`, will upload any files to the Azure Blob Storage Container that exist on the local storage path, as specified in _LocalPath_, that do not appear in the Container (the default condition).

The default value is `True`. If `False`, no files will be uploaded. This may be useful for when using the Sync tool for downloads only.

###DownloadFilesFromAzure

This is a boolean setting which, if `True`, will download all files from the Azure Blob Storage Container that do not exist on the local storage path, as specified in _LocalPath_.

This setting is useful when migrating to a new server, to allow downloading the entire Container's contents.

###DeleteMissingFilesFromAzure

This is a Boolean setting which, if `True`, will delete all files in the Azure Blob Storage Container that do not exist on the local storage path, as specified in _LocalPath_.

If this setting is `False`, the behaviour will match the Infinite Lease, and no files will be deleted from the Container.

###DeleteExplicitFilesFromAzure

This is a Boolean setting which, if `True`, will delete all files in the Azure Blob Storage Container that match the substring specified in _ExplicitFilesToDeleteMatchingString_.

If this setting is `False`, no files will be deleted from the Container that match _ExplicitFilesToDeleteMatchingString_, even if this value is set.

###ExplicitFilesToDeleteMatchingString

This is a String setting, which is used by _DeleteExplicitFilesFromAzure_ to delete all files in the Azure Blob Storage Container that match the value specified, as a substring. Any part of the file name that matches this string, will be deleted.

Please use this setting with caution. There is no Undo.

If this setting contains a value, no files will be deleted from the Container if _DeleteExplicitFilesFromAzure_ is set to `False`.
