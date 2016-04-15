**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | string | The name of the BCS service app | |
| **ApplicationPool** | Required | String | The application pool it should run in | |
| **DatabaseName** | Write | string | Name of the database to create for the service app | |
| **DatabaseServer** | Write | String | Name of the database server to host the database on | |
| **Ensure** | Write | string | Present ensures service app exists, absent ensures it is removed | Present, Absent|
| **InstallAccount** | Write | String | POWERSHELL 4 ONLY: The account to run this resource as, use PsDscRunAsAccount if using PowerShell 5 | |

**Description**

This resource is used to provision and manage an instance of the Business Connectivity Services Service Application.
It will identify an instance of the BCS app through the application display name.
Currently the resource will provision the app if it does not yet exist, and will change the service account associated to the app if it does not match the configuration.
Database names or server name will not be changed if the configuration does not match, these parameters are only used for the initial provisioning of the service application.

**Example**

    xSPBCSServiceApp BCSServiceApp
    {
        Name            = "BCS Service Application"
        ApplicationPool = "SharePoint Service Applications"
        DatabaseName    = "SP_BCS"
        DatabaseServer  = $DatabaseServer
        InstallAccount  = $InstallAccount
        Ensure          = "Present"
    }

