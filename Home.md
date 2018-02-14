## Welcome to the SharePointDsc wiki!

Here you will find all the information you need to make use of the SharePoint DSC resources, including details of the resources that are available, current capabilities and known issues, and information to help plan a DSC based implementation of SharePoint.

Please leave comments, feature requests, and bug reports in the [issues section](../issues) for this module.

### Getting started

To get started, download SharePointDsc from the [PowerShell Gallery](http://www.powershellgallery.com/packages/SharePointDsc/) and then unzip it to one of your PowerShell modules folders (such as $env:ProgramFiles\WindowsPowerShell\Modules). 
To install from the PowerShell gallery using PowerShellGet (in PowerShell 5.0), run the following command:

    Find-Module -Name SharePointDsc -Repository PSGallery | Install-Module

To confirm installation, run the below command and ensure you see the SharePoint DSC resources available:

    Get-DscResource -Module SharePointDsc

#### DSC requirements

To run PowerShell DSC, you need to have PowerShell 4.0 or higher (which is included in Windows Management Framework 4.0 or higher).
This version of PowerShell is shipped with Windows Server 2012 R2, and Windows 8.1 or higher.
To use DSC on earlier versions of Windows, install the Windows Management Framework 4.0.
It is strongly recommended that PowerShell 5.0 (or above) is used, however, as it adds support for the PsDscRunAsCredential parameter.
The logic behind this is explained on the page "[Remote sessions and the InstallAccount variable](Remote-sessions-and-the-InstallAccount-variable)" page. [PowerShell 5.1](https://www.microsoft.com/en-us/download/details.aspx?id=54616) includes significant improvements in Desired State Configuration and PowerShell Script Debugging.

#### Supported SharePoint versions

SharePointDsc currently supports SharePoint Server 2013 with Service Pack 1 (or a higher update level) installed, running on Windows Server 2008 R2, Windows Server 2012 or Windows Server 2012 R2.
It also supports SharePoint Server 2016 RTM (or higher) running on either Windows Server 2012 R2 or Windows Server 2016 TP4 (or higher).

For SharePoint 2013 to ensure correct provisioning of the User Profile Service and the User Profile Sync Service, the [February 2015 Cumulative Update](https://support.microsoft.com/en-us/kb/2920804) is also required. If you are installing SharePoint via the DSC resources, you can [slipstream it in to the update directory](http://www.toddklindt.com/blog/Lists/Posts/Post.aspx?ID=403) so it is applied during the initial installation.

SharePoint Foundation is not supported.

### Multilingual support

Where possible, resources in SharePointDsc have been written in a way that they should support working with multiple language packs for multilongual deployments. However due to constraints in how we set up and install the product, only English ISOs are supported for installing SharePoint.

### Included resources

The SharePointDsc module includes the following DSC resources

- [SPAccessServiceApp](SPAccessServiceApp)
- [SPAlternateUrl](SPAlternateUrl)
- [SPAntivirusSettings](SPAntivirusSettings)
- [SPAppCatalog](SPAppCatalog)
- [SPAppDomain](SPAppDomain)
- [SPAppManagementServiceApp](SPAppManagementServiceApp)
- [SPAppStoreSettings](SPAppStoreSettings)
- [SPBCSServiceApp](SPBCSServiceApp)
- [SPBlobCacheSettings](SPBlobCacheSettings)
- [SPCacheAccounts](SPCacheAccounts)
- [SPConfigWizard](SPConfigWizard)
- [SPContentDatabase](SPContentDatabase)
- [SPCreateFarm](SPCreateFarm)
- [SPDatabaseAAG](SPDatabaseAAG)
- [SPDesignerSettings](SPDesignerSettings)
- [SPDiagnosticLoggingSettings](SPDiagnosticLoggingSettings)
- [SPDiagnosticsProvider](SPDiagnosticsProvider)
- [SPDistributedCacheService](SPDistributedCacheService)
- [SPExcelServiceApp](SPExcelServiceApp)
- [SPFarm](SPFarm)
- [SPFarmAdministrators](SPFarmAdministrators)
- [SPFarmPropertyBag](SPFarmPropertyBag)
- [SPFarmSolution](SPFarmSolution)
- [SPFeature](SPFeature)
- [SPHealthAnalyzerRuleState](SPHealthAnalyzerRuleState)
- [SPInfoPathFormsServiceConfig](SPInfoPathFormsServiceConfig)
- [SPInstall](SPInstall)
- [SPInstallLanguagePack](SPInstallLanguagePack)
- [SPInstallPrereqs](SPInstallPrereqs)
- [SPIrmSettings](SPIrmSettings)
- [SPJoinFarm](SPJoinFarm)
- [SPLogLevel](SPLogLevel)
- [SPMachineTranslationServiceApp](SPMachineTranslationServiceApp)
- [SPManagedAccount](SPManagedAccount)
- [SPManagedMetaDataServiceApp](SPManagedMetaDataServiceApp)
- [SPManagedMetaDataServiceAppDefault](SPManagedMetaDataServiceAppDefault)
- [SPManagedPath](SPManagedPath)
- [SPMinRoleCompliance](SPMinRoleCompliance)
- [SPOfficeOnlineServerBinding](SPOfficeOnlineServerBinding)
- [SPOutgoingEmailSettings](SPOutgoingEmailSettings)
- [SPPasswordChangeSettings](SPPasswordChangeSettings)
- [SPPerformancePointServiceApp](SPPerformancePointServiceApp)
- [SPProductUpdate](SPProductUpdate)
- [SPProjectServerAdditionalSettings](SPProjectServerAdditionalSettings)
- [SPProjectServerADResourcePoolSync](SPProjectServerADResourcePoolSync)
- [SPProjectServerGlobalPermissions](SPProjectServerGlobalPermissions)
- [SPProjectServerGroup](SPProjectServerGroup)
- [SPProjectServerLicense](SPProjectServerLicense)
- [SPProjectServerPermissionMode](SPProjectServerPermissionMode)
- [SPProjectServerServiceApp](SPProjectServerServiceApp)
- [SPProjectServerTimeSheetSettings](SPProjectServerTimeSheetSettings)
- [SPProjectServerUserSyncSettings](SPProjectServerUserSyncSettings)
- [SPProjectServerWssSettings](SPProjectServerWssSettings)
- [SPPublishServiceApplication](SPPublishServiceApplication)
- [SPQuotaTemplate](SPQuotaTemplate)
- [SPRemoteFarmTrust](SPRemoteFarmTrust)
- [SPSearchAuthoritivePage](SPSearchAuthoritivePage)
- [SPSearchContentSource](SPSearchContentSource)
- [SPSearchCrawlerImpactRule](SPSearchCrawlerImpactRule)
- [SPSearchCrawlMapping](SPSearchCrawlMapping)
- [SPSearchCrawlRule](SPSearchCrawlRule)
- [SPSearchFileType](SPSearchFileType)
- [SPSearchIndexPartition](SPSearchIndexPartition)
- [SPSearchResultSource](SPSearchResultSource)
- [SPSearchServiceApp](SPSearchServiceApp)
- [SPSearchTopology](SPSearchTopology)
- [SPSecureStoreServiceApp](SPSecureStoreServiceApp)
- [SPSecurityTokenServiceConfig](SPSecurityTokenServiceConfig)
- [SPServiceAppPool](SPServiceAppPool)
- [SPServiceAppProxyGroup](SPServiceAppProxyGroup)
- [SPServiceAppSecurity](SPServiceAppSecurity)
- [SPServiceIdentity](SPServiceIdentity)
- [SPServiceInstance](SPServiceInstance)
- [SPSessionStateService](SPSessionStateService)
- [SPShellAdmins](SPShellAdmins)
- [SPSite](SPSite)
- [SPStateServiceApp](SPStateServiceApp)
- [SPSubscriptionSettingsServiceApp](SPSubscriptionSettingsServiceApp)
- [SPTimerJobState](SPTimerJobState)
- [SPTrustedIdentityTokenIssuer](SPTrustedIdentityTokenIssuer)
- [SPUsageApplication](SPUsageApplication)
- [SPUserProfileProperty](SPUserProfileProperty)
- [SPUserProfileSection](SPUserProfileSection)
- [SPUserProfileServiceApp](SPUserProfileServiceApp)
- [SPUserProfileServiceAppPermissions](SPUserProfileServiceAppPermissions)
- [SPUserProfileSyncConnection](SPUserProfileSyncConnection)
- [SPUserProfileSyncService](SPUserProfileSyncService)
- [SPVisioServiceApp](SPVisioServiceApp)
- [SPWeb](SPWeb)
- [SPWebAppAuthentication](SPWebAppAuthentication)
- [SPWebAppBlockedFileTypes](SPWebAppBlockedFileTypes)
- [SPWebAppGeneralSettings](SPWebAppGeneralSettings)
- [SPWebApplication](SPWebApplication)
- [SPWebApplicationAppDomain](SPWebApplicationAppDomain)
- [SPWebApplicationExtension](SPWebApplicationExtension)
- [SPWebAppPeoplePickerSettings](SPWebAppPeoplePickerSettings)
- [SPWebAppPermissions](SPWebAppPermissions)
- [SPWebAppPolicy](SPWebAppPolicy)
- [SPWebAppProxyGroup](SPWebAppProxyGroup)
- [SPWebAppSiteUseAndDeletion](SPWebAppSiteUseAndDeletion)
- [SPWebAppSuiteBar](SPWebAppSuiteBar)
- [SPWebAppThrottlingSettings](SPWebAppThrottlingSettings)
- [SPWebAppWorkflowSettings](SPWebAppWorkflowSettings)
- [SPWordAutomationServiceApp](SPWordAutomationServiceApp)
- [SPWorkflowService](SPWorkflowService)
- [SPWorkManagementServiceApp](SPWorkManagementServiceApp)

### Known issues
There are some known issues (and their solutions/workarounds) with SharePointDsc or PowerShell:
* [Error: Exceeded the configured MaxEnvelopeSize quota](Error-Exceeded-the-configured-MaxEnvelopeSize-quota)