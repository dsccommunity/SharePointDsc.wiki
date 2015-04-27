**Parameters**
 - Account (Required, PSCredential)
 - InstallAccount (Required, PSCredential)
 - EmailNotification (write, uint32)
 - PreExpireDays (write, uint32)
 - Schedule (string)
 - AccountName (Key, string)

**Description**

This resource will ensure a managed account is provisioned in to the SharePoint farm.
The Account object specific the credential to store (including username and password) to set as the managed account. 
The settings for EmailNotification, PreExpireDays and Schedule all relate to enabling automatic password change for the managed account, leaving these option out of the resource will ensure that no automatic password changing from SharePoint occurs.

**Example**

    xSPManagedAccount WebPoolManagedAccount
    {
        AccountName    = $WebPoolManagedAccount.UserName
        Account        = $WebPoolManagedAccount
        InstallAccount = $InstallAccount
    }