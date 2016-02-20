**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | A name to assign to this resource - not really used. For example - AppFabricCachingService | |
| **Ensure** | Required | string | Present to ensure the current server should be running distributed cache, absent to ensure that it isn't running | Present, Absent|
| **CacheSizeInMB** | Required | UInt32 | How many MB should be used for the cache. The maximum supported is 16384 | |
| **ServiceAccount** | Required | String | The name of the service account to run the service as. This should already be registered as a managed account in SharePoint | |
| **CreateFirewallRules** | Required | Boolean | Should the Windows Firewall rules for distributed cache be created? | |
| **InstallAccount** | Write | String | POWERSHELL 4 ONLY: The account to run this resource as, use PsDscRunAsAccount if using PowerShell 5 | |

**Description**

This resource is responsible for provisioning the distributed cache to the service it runs on. 
This is required in your farm on at least one server (as the behavior of [xSPCreateFarm](xSPCreateFarm) and [xSPJoinFarm](xSPJoinFarm) is to not enroll every server as a cache server). 
The service will be provisioned or de-provisioned based on the Ensure property, and when provisioned the CacheSizeInMB property and ServiceAccount property will be used to configure it.
The property createFirewallRules is used to determine if exceptions should be added to the windows firewall to allow communication between servers on the appropriate ports.

**Example**

    xSPDistributedCacheService EnableDistributedCache
    {
        Name                = "AppFabricCachingService"
        Ensure              = "Present"
        CacheSizeInMB       = 8192
        ServiceAccount      = "DEMO\ServiceAccount"
        InstallAccount      = $InstallAccount
        CreateFirewallRules = $true
    }

