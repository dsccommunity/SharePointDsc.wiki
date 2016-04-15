**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | string | The name of the service application | |
| **ApplicationPool** | Required | string | The name of the application pool to run the service app in | |
| **DatabaseServer** | Required | string | The name of the database server to host Access Services databases | |
| **Ensure** | Write | string | Present ensures service app exists, absent ensures it is removed | Present, Absent|
| **InstallAccount** | Write | String | POWERSHELL 4 ONLY: The account to run this resource as, use PsDscRunAsAccount if using PowerShell 5 | |

**Description**

This resource is responsible for creating Access Services Application instances within the local SharePoint farm.
The resource will provision and configure the Access Services Service Application.

**Example**

    xSPAccessServiceApp AccessServices
    {
        Name            = "Access Services Service Application"
        ApplicationPool = "SharePoint Web Services"
        DatabaseServer  = "sql.contoso.local"
        InstallAccount  = $InstallAccount
    }


