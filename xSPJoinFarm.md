**Parameters**

 - DatabaseServer (key, string)
 - FarmConfigDatabaseName (key, string)
 - Passphrase (required, string)
 - FarmAccount (required, PSCredential)
 - InstallAccount (required, PSCredential)
 - WaitTime (write, uint32)
 - WaitCount (write, uint32)

**Description**

This resource will be responsible for joining a server to an existing SharePoint farm.
To create a new farm use the [xSPCreateFarm](xSPCreateFarm) resource on a different server to begin with, and then pass the same database server and configuration database name parameters to the additional servers using this resource.
The resource will attempt to join the farm immediately, however in the case that it does not yet exist (such as the process of creating the farm is still taking place on another server) this resource will wait for a period (specific by the WaitTime parameter) and then try again, up to a maximum (specified by the WaitCount parameter).
After the server has joined the farm, the process will wait for 5 minutes to allow farm specific configuration to take place on the server, before allowing further DSC configuration to take place.

**Example**

    xSPJoinFarm JoinSPFarm
    {
        DatabaseServer           = $DatabaseServer
        FarmConfigDatabaseName   = "SP_Config"
        Passphrase               = $FarmPassPhrase
        FarmAccount              = $FarmAccount
        InstallAccount           = $InstallAccount
    }