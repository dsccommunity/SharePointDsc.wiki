## Welcome to the xSharePoint wiki!

Here you will find all the information you need to make use of the xSharePoint DSC resources, including details of the resources that are available, current capabilities and known issues, and information to help plan a DSC based implementation of SharePoint.

This module is provided AS IS, and is not supported through any Microsoft standard support program or service. The "x" in xSharePoint stands for experimental, which means that these resources will be fix forward and monitored by the module owner(s).

Please leave comments, feature requests, and bug reports in the [issues section](../issues) for this module.

> Pre-release module: The xSharePoint resource is not yet feature complete (as indicated by the 0.x version number) and represents the work in progress of the team and its contributors. While the module is capable of doing many basic tasks at present, there are many areas of SharePoint which can not yet be configured through DSC with these resources. The module is being worked on to develop these missing functions, but the current builds may be missing components you require. Please review the included resources to determine if the current status of the project is suitable to your needs.

### Getting started

To get started download xSharePoint.zip from the [releases section](../releases) and then unzip it to one of your PowerShell modules folders (such as $env:ProgramFiles\WindowsPowerShell\Modules). You can validate the installation by opening a new PowerShell session and running Get-DSCResource. Look for the resources in the xSharePoint module to confirm that it has been placed in the correct directory. xSharePoint can also be installed through PowerShell if PowerShell 5.0 is installed by executing the following command:

    Install-Module xSharePoint 

**DSC requirements**

To run PowerShell DSC you need to have PowerShell 4.0 or higher (which is included in Windows Management Framework 4.0 or higher). This version of PowerShell is shipped with Windows Server 2012 R2, and Windows 8.1 or higher. To use DSC on earlier versions of Windows install the Windows Management Framework 4.0. It is strongly recommended that PowerShell 5.0 is used however as it adds support for the PsDscRunAsCredentail parameter. The logic behind this is explained on the page "[Remote sessions and the InstallAccount variable](Remote-sessions-and-the-InstallAccount-variable)" page.

**Supported SharePoint versions**

As the xSharePoint module is still in pre-release phase, testing has been limited to SharePoint 2013 SP1 running on Windows Server 2012 R2. Further to this, to ensure correct provisioning of the User Profile Service and the User Profile Sync Service, the [February 2015 Cumulative Update](https://support.microsoft.com/en-us/kb/2920804) is required (if you are installing SharePoint via the DSC resources you can [slipstream it in to the update directory](http://www.toddklindt.com/blog/Lists/Posts/Post.aspx?ID=403) so it is applied during the initial installation). Work has been done to support the SharePoint 2016 preview, currently the supported version is beta 2. The present beta is supported by xSharePoint on Windows Server 2012 R2 (Windows Server 2016 Technical Preview 4 support will be added in a future release).

### Included resources

The xSharePoint module includes the following DSC resources

 - [xSPAccessServiceApp](xSPAccessServiceApp)
 - [xSPAlternateUrl](xSPAlternateUrl)
 - [xSPAntivirusSettings](xSPAntivirusSettings)
 - [xSPAppCatalog](xSPAppCatalog)
 - [xSPAppDomain](xSPAppDomain)
 - [xSPAppManagementServiceApp](xSPAppManagementServiceApp)
 - [xSPBCSServiceApp](xSPBCSServiceApp)
 - [xSPCacheAccounts](xSPCacheAccounts)
 - [xSPContentDatabase](xSPContentDatabase)
 - [xSPCreateFarm](xSPCreateFarm)
 - [xSPDatabaseAAG](xSPDatabaseAAG)
 - [xSPDesignerSettings](xSPDesignerSettings)
 - [xSPDiagnosticLoggingSettings](xSPDiagnosticLoggingSettings)
 - [xSPDistributedCacheService](xSPDistributedCacheService)
 - [xSPExcelServiceApp](xSPExcelServiceApp)
 - [xSPFarmAdministrators](xSPFarmAdministrators)
 - [xSPFarmSolution](xSPFarmSolution)
 - [xSPFeature](xSPFeature)
 - [xSPHealthAnalyzerRuleState](xSPHealthAnalyzerRuleState)
 - [xSPInstall](xSPInstall)
 - [xSPInstallPrereqs](xSPInstallPrereqs)
 - [xSPJoinFarm](xSPJoinFarm)
 - [xSPManagedAccount](xSPManagedAccount)
 - [xSPManagedMetadataServiceApp](xSPManagedMetadataServiceApp)
 - [xSPManagedPath](xSPManagedPath)
 - [xSPOutgoingEmailSettings](xSPOutgoingEmailSettings)
 - [xSPPasswordChangeSettings](xSPPasswordChangeSettings)
 - [xSPPerformancePointServiceApp](xSPPerformancePointServiceApp)
 - [xSPQuotaTemplate](xSPQuotaTemplate)
 - [xSPSearchContentSource](xSPSearchContentSource)
 - [xSPSearchIndexPartition](xSPSearchIndexPartition)
 - [xSPSearchServiceApp](xSPSearchServiceApp)
 - [xSPSearchTopology](xSPSearchTopology)
 - [xSPSecureStoreServiceApp](xSPSecureStoreServiceApp)
 - [xSPServiceAppPool](xSPServiceAppPool)
 - [xSPServiceAppSecurity](xSPServiceAppSecurity)
 - [xSPServiceInstance](xSPServiceInstance)
 - [xSPSessionStateService](xSPSessionStateService)
 - [xSPShellAdmins](xSPShellAdmins)
 - [xSPSite](xSPSite)
 - [xSPStateServiceApp](xSPStateServiceApp)
 - [xSPSubscriptionSettingsServiceApp](xSPSubscriptionSettingsServiceApp)
 - [xSPTimerJobState](xSPTimerJobState)
 - [xSPUsageApplication](xSPUsageApplication)
 - [xSPUserProfileProperty](xSPUserProfileProperty)
 - [xSPUserProfileSection](xSPUserProfileSection)
 - [xSPUserProfileServiceApp](xSPUserProfileServiceApp)
 - [xSPUserProfileSyncConnection](xSPUserProfileSyncConnection)
 - [xSPUserProfileSyncService](xSPUserProfileSyncService)
 - [xSPVisioServiceApp](xSPVisioServiceApp)
 - [xSPWebAppBlockedFileTypes](xSPWebAppBlockedFileTypes)
 - [xSPWebAppGeneralSettings](xSPWebAppGeneralSettings)
 - [xSPWebApplication](xSPWebApplication)
 - [xSPWebApplicationAppDomain](xSPWebApplicationAppDomain)
 - [xSPWebAppPolicy](xSPWebAppPolicy)
 - [xSPWebAppSiteUseAndDeletion](xSPWebAppSiteUseAndDeletion)
 - [xSPWebAppThrottlingSettings](xSPWebAppThrottlingSettings)
 - [xSPWebAppWorkflowSettings](xSPWebAppWorkflowSettings)
 - [xSPWordAutomationServiceApp](xSPWordAutomationServiceApp)
 - [xSPWorkManagementServiceApp](xSPWorkManagementServiceApp)
