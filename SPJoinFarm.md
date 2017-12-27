# SPJoinFarm

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **FarmConfigDatabaseName** | Key | string | The name of the config database to connect to ||
| **DatabaseServer** | Key | string | The server that hosts the config database ||
| **Passphrase** | Required | PSCredential | The passphrase that should be used to join the farm ||
| **ServerRole** | Write | string | SharePoint 2016 only - the MinRole role to enroll this server as |Application, ApplicationWithSearch, Custom, DistributedCache, Search, SingleServer, SingleServerFarm, WebFrontEnd, WebFrontEndWithDistributedCache|
| **InstallAccount** | Write | PSCredential | POWERSHELL 4 ONLY: The account to run this resource as, use PsDscRunAsCredential if using PowerShell 5 ||

## Description

WARNING: This resource has been removed. Please use SPFarm instead.
See http://aka.ms/SPDsc-SPFarm for details.


