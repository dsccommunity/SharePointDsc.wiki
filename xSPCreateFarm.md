**Parameters**

 - DatabaseServer (key, string)
 - FarmConfigDatabaseName (key, string)
 - Passphrase (required, string)
 - FarmAccount (required, PSCredential)
 - InstallAccount (required, PSCredential)
 - AdminContentDatabaseName (required, string)

**Description**

This resource is used to provision a new SharePoint farm.
It should only be used on the first server in the farm to create the configuration database, all servers to join the farm after the first server creates the configuration database should use [xSPJoinFarm](xSPJoinFarm). 
Once the config DB has been created, the resource will install local help collections, secure resources, activate features and provision the central admin site.

Currently the resource only permits central admin to be provisioned to port 9999 (this will change in a later release). 
This setting will not impact existing deployments that already have Central Admin provisioned on another port however.
Also when a farm is created, the current behavior is to not enroll the server as a cache server (which is the default behavior of SharePoint).
This means you need to use [xSPDistributedCacheService](xSPDistributedCacheService) on at least one server in the farm to designate it as a cache server.

**Example**

    xSPCreateFarm CreateSPFarm
    {
        DatabaseServer           = $DatabaseServer
        FarmConfigDatabaseName   = "SP_Config"
        Passphrase               = $FarmPassPhrase
        FarmAccount              = $FarmAccount
        InstallAccount           = $InstallAccount
        AdminContentDatabaseName = "SP_AdminContent"
    }