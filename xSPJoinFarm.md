**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **FarmConfigDatabaseName** | Key | string | The name of the config database to connect to | |
| **DatabaseServer** | Key | string | The server that hosts the config database | |
| **Passphrase** | Required | string | The passphrase that should be used to join the farm | |
| **ServerRole** | Write | string | SharePoint 2016 only - the MinRole role to enroll this server as | Application, Custom, DistributedCache, Search, SingleServer, SingleServerFarm, SpecialLoad, WebFrontEnd|
| **InstallAccount** | Write | String | POWERSHELL 4 ONLY: The account to run this resource as, use PsDscRunAsAccount if using PowerShell 5 | |

**Description**

This resource will be responsible for joining a server to an existing SharePoint farm.
To create a new farm use the [xSPCreateFarm](xSPCreateFarm) resource on a different server to begin with, and then pass the same database server and configuration database name parameters to the additional servers using this resource.
After the server has joined the farm, the process will wait for 5 minutes to allow farm specific configuration to take place on the server, before allowing further DSC configuration to take place.

**Example**

    xSPJoinFarm JoinSPFarm
    {
        DatabaseServer           = $DatabaseServer
        FarmConfigDatabaseName   = "SP_Config"
        Passphrase               = $FarmPassPhrase
        PsDscRunAsCredential     = $InstallAccount
    }

