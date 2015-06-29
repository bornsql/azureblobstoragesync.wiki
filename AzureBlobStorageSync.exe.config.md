The **AzureBlobStorageSync.exe.config** file includes a user-configurable section called `<appSettings>`, which looks similar to this:

    <appSettings>
        <add key="Container" value="name_of_container" />
        <add key="DeleteFilesFromAzure" value="False" />
        <add key="LocalPath" value="C:\SQLData\Backup" />
    </appSettings>

###Container

This is the name of the Azure Blob Storage Container you create in the Azure Portal. Note that this is not the same as the Storage Account, which is configured in the _connections.config_ file.

###DeleteFilesFromAzure

This is a Boolean setting which, if `True`, will delete all files in the Azure Blob Storage Container that do not exist on the local storage path, as specified in _LocalPath_.

If this setting is `False`, the behaviour will match the Infinite Lease, and no files will be deleted from the Container.

###LocalPath

This is the location of your on-premises SQL Server database backups. This value will also accept a UNC path if you wish to run the Sync tool from a separate machine.

This value will be the same as the default Backup location specified when you configure [Ola Hallengren's Maintenance Solution](https://ola.hallengren.com/), usually in the form `C:\SQLData\Backup`.