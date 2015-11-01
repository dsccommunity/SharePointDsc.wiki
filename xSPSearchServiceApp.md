**Parameters**

 - Name (Key, string)
 - ApplicationPool (Required, string)
 - DatabaseName (Write, string)
 - DatabaseServer (Write, string)
 - InstallAccount (Write, String)

**Description**

This resource is responsible for provisioning the search service application. 
The current version lets you specify the database name and server, as well as the application pool.
If the application pool is changed the DSC resource will set it back as per what is set in the resource.
The database name parameter is used as the prefix for all search databases (so you will end up with one for the admin database which matches the name, and then "_analyticsreportingstore", "_crawlstore" and "_linkstore" databases as well).

In the current version of the module, it is not possible to apply a search topology via DSC, only provision the service application.
This is something that is coming in a future release.

**Example**

    xSPSearchServiceApp SearchServiceApp
    {  
        Name                  = "Search Service Application"
        DatabaseName          = "SP_Search"
        ApplicationPool       = "SharePoint Service Applications"
        PsDscRunAsCredential  = $InstallAccount
    }

