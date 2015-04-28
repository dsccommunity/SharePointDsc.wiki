**Parameters**

 - Name (Key, string)
 - ApplicationPool (Required, string)
 - ApplicationPoolAccount (Required, string)
 - Url (Write, string)
 - AllowAnonymous (Write, boolean)
 - AuthenticationMethod (Write, string)
 - DatabaseName (Write, string)
 - DatabaseServer (Write, string)
 - HostHeader (Write, string)
 - Path (Write, string)
 - Port (Write, string)
 - InstallAccount (Required, PSCredential)

**Description**

This resource is responsible for creating a web application within the local SharePoint farm.
The resource will provision the web application with all of the current settings, and then ensure that it stays part of the correct application pool beyond that (additional checking and setting of properties will be added in future releases).

**Example**

    xSPWebApplication HostNameSiteCollectionWebApp
    {
        Name                   = "SharePoint Sites"
        ApplicationPool        = "SharePoint Sites"
        ApplicationPoolAccount = $WebPoolManagedAccount.UserName
        AllowAnonymous         = $false
        AuthenticationMethod   = "NTLM"
        DatabaseName           = "SP_Content_01"
        DatabaseServer         = $DatabaseServer
        Url                    = $WebAppUrl
        Port                   = 80
        InstallAccount         = $InstallAccount
    }