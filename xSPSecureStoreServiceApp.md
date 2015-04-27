**Parameters**

 - Name (Key, string)
 - ApplicationPool (Required, string)
 - AuditingEnabled (Required, boolean)
 - AuditlogMaxSize (Write, uint32)
 - DatabaseCredentials (Write, PSCredential)
 - DatabaseName (Write, string) 
 - DatabasePassword (Write, string)
 - DatabaseServer (Write, string)
 - DatabaseUsername (Write, string)
 - FailoverDatabaseServer (Write, string)
 - PartitionMode (Write, boolean)
 - Sharing (Write, boolean)
 - InstallAccount (Required, PSCredential)

**Description**

This resource is responsible for provisioning and configuring the secure store service application. 
The parameters passed in (except those related to database specifics) are validated and set when the resource is run, the database values are only used in provisioning of the service application. 

**Example**

    xSPSecureStoreServiceApp SecureStoreServiceApp
    {
        Name            = "Secure Store Service Application"
        ApplicationPool = "SharePoint Service Applications"
        AuditingEnabled = $true
        AuditlogMaxSize = 30
        DatabaseName    = "SP_SecureStore"
        InstallAccount  = $InstallAccount
    }