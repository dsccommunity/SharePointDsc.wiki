# SPCreateFarm

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **FarmConfigDatabaseName** | Key | String | Name of the configuration database ||
| **DatabaseServer** | Key | String | Server that will host the configuration and admin content databases ||
| **FarmAccount** | Required | PSCredential | The account to use as the main farm account ||
| **Passphrase** | Required | PSCredential | The passphrase to use to allow servers to join this farm ||
| **AdminContentDatabaseName** | Required | String | The name of the admin content database ||
| **CentralAdministrationPort** | Write | uint32 | What port will Central Admin be provisioned to - default is 9999 ||
| **CentralAdministrationAuth** | Write | String | The authentication provider of the CentralAdministration web application |NTLM, Kerberos|
| **ServerRole** | Write | string | SharePoint 2016 only - the MinRole role to enroll this server as |Application, ApplicationWithSearch, Custom, DistributedCache, Search, SingleServer, SingleServerFarm, WebFrontEnd, WebFrontEndWithDistributedCache|
| **InstallAccount** | Write | PSCredential | POWERSHELL 4 ONLY: The account to run this resource as, use PsDscRunAsCredential if using PowerShell 5 ||

## Description

WARNING: This resource has been removed. Please use SPFarm instead.
See http://aka.ms/SPDsc-SPFarm for details.


