# SPSessionStateService

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DatabaseName** | Key | string | The name of the database for the service ||
| **DatabaseServer** | Key | string | The name of the database server for the database ||
| **Ensure** | Write | string | Present is the state service should be enabled, absent if it should be disabled |Present, Absent|
| **SessionTimeout** | Write | uint32 | What is the timeout on sessions ||
| **InstallAccount** | Write | PSCredential | POWERSHELL 4 ONLY: The account to run this resource as, use PsDscRunAsCredential if using PowerShell 5 ||

## Description

**Type:** Distributed
**Requires CredSSP:** No

This resource will provision a state service app to the local farm. Specify
the name of the database server and database name to provision the app with,
and optionally include the session timeout value. If session timeout is not

The default value for the Ensure parameter is Present. When not specifying this
parameter, the service application is provisioned.

## Examples

### Example 1

This example creates a new session state service on the local farm.

```powershell

    Configuration Example 
    {
        param(
            [Parameter(Mandatory = $true)]
            [PSCredential]
            $SetupAccount
        )
        Import-DscResource -ModuleName SharePointDsc

        node localhost {
            SPSessionStateService StateServiceApp
            {
                DatabaseName         = "SP_StateService"
                DatabaseServer       = "SQL.test.domain"
                Ensure               = "Present"
                PsDscRunAsCredential = $SetupAccount
            }
        }
    }
```

