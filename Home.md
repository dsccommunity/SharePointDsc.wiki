# Welcome to the SharePointDsc wiki!

Here you will find all the information you need to make use of the SharePoint DSC resources, including details of the resources that are available, current capabilities and known issues, and information to help plan a DSC based implementation of SharePoint.

Please leave comments, feature requests, and bug reports in the [issues section](../issues) for this module.

## Topics

- [Getting Started](#gettingstarted)
- [Resource Structure](#resourcestructure)
- [Resource Overview](#resourceoverview)
- [Published Cmdlets](#publishedcmdlets)
- [Known Issues](#knownissues)

<a name="gettingstarted"></a>

## Getting started

To get started, download SharePointDsc from the [PowerShell Gallery](http://www.powershellgallery.com/packages/SharePointDsc/) and then unzip it to one of your PowerShell modules folders (such as $env:ProgramFiles\WindowsPowerShell\Modules).
To install from the PowerShell gallery using PowerShellGet (in PowerShell 5.0), run the following command:

    Find-Module -Name SharePointDsc -Repository PSGallery | Install-Module

To confirm installation, run the below command and ensure you see the SharePoint DSC resources available:

    Get-DscResource -Module SharePointDsc

### DSC requirements

To run PowerShell DSC, you need to have PowerShell 4.0 or higher (which is included in Windows Management Framework 4.0 or higher).
This version of PowerShell is shipped with Windows Server 2012 R2, and Windows 8.1 or higher.
To use DSC on earlier versions of Windows, install the Windows Management Framework 4.0.
It is strongly recommended that PowerShell 5.0 (or above) is used, however, as it adds support for the PsDscRunAsCredential parameter.
The logic behind this is explained on the page "[Remote sessions and the InstallAccount variable](Remote-sessions-and-the-InstallAccount-variable)" page. [PowerShell 5.1](https://www.microsoft.com/en-us/download/details.aspx?id=54616) includes significant improvements in Desired State Configuration and PowerShell Script Debugging.

### Supported SharePoint versions

SharePointDsc currently supports:
- SharePoint Server 2013 with Service Pack 1 (or a higher update level) installed, running on Windows Server 2008 R2, Windows Server 2012 or Windows Server 2012 R2.
- SharePoint Server 2016 RTM (or higher) running on either Windows Server 2012 R2 or Windows Server 2019.
- SharePoint Server 2019 RTM (or higher) running on either Windows Server 2016 or Windows Server 2019.

For SharePoint 2013 to ensure correct provisioning of the User Profile Service and the User Profile Sync Service, the [February 2015 Cumulative Update](https://support.microsoft.com/en-us/kb/2920804) is also required. If you are installing SharePoint via the DSC resources, you can [slipstream it in to the update directory](http://www.toddklindt.com/blog/Lists/Posts/Post.aspx?ID=403) so it is applied during the initial installation.

SharePoint Foundation is not supported.

### Preview version with support for SharePoint Server Subscription Edition

We have created a Preview version of SharePointDsc which has support for the new [SharePoint Server Subscription Edition](https://aka.ms/SharePoint/SPSE). This Preview module is not available via de PowerShell Gallery, but can be found [here](SharePointDsc_v5.0_SPSE-PublicPreview.zip).

## Multilingual support

Where possible, resources in SharePointDsc have been written in a way that they should support working with multiple language packs for multilongual deployments. However due to constraints in how we set up and install the product, only English ISOs are supported for installing SharePoint.

<a name="resourcestructure"></a>

# Resource Structure

Resources inside the SharePointDSC module are categorized into 4 main groups: Common Components, Specific Components, Distributed Components and Utility Components.

## Common Components

These components need to be defined within every node in the farm. The parameters specify for the resources associated with Common Components should be the same for each server (e.g. the same language packs need to be installed on all servers in the farm). As an example, the SPInstall resource, which installs the SharePoint binaries on a server, needs to be present within every node in the farm. It is not enough to have only one server with the binaries installed on in a multi-server farm. Common Components are identified in the list below with the mention ** Common **.

## Specific Components

Just like the Common Components, the Specific Components need to be included within every node in the farm. Their only difference, compare to Common Components, is that the resources' parameters may differ from one node to another in the farm. As an example, the SPServiceInstance resource, which allows us to enable specific services on a SharePoint Server, will be specified for each server in the farm, but with different "Ensure" value to allow certain services to be started on specific servers, but not on others. Specific Components are identified in the list below with the mention ** Specific **.

## Distributed Components

This category englobes the major part of the resources. Distributed Components should ONLY be defined within ONE node in the farm. As the name states it, those are distributed which means that components of this type are normally stored in a central database. Specifying these components on more than one node in the farm may introduce unexpected behaviors (race condition, performance issues, etc.). For example, if you wanted to create a new Web Application using the traditional PowerShell approach, you would pick one server and run the New-SPWebApplication cmdlet on it, you would not run it on each of the servers in the farm. To define these components, identify one server in your configuration (e.g. the first server to create/join the farm), and define all the Distributed Components within it. Distributed Components are identified in the list below with the mention ** Distributed **.

## Utility Components

Utility Components are components that do not generate an artefact per say. Their sole purpose is to help you initiate a check or apply a patch. As an example, the SPMinRoleCompliance resource simply returns true or false (in its Test-TargetResource function) if the services running on a server correspond to the services that are associated with its assigned MinRole. It does not enable, disable or even create any service instances. Utility Components are identified in the list below with the mention ** Utility **.

<a name="resourceoverview"></a>

# Resource Overview

The SharePointDsc module includes the following DSC resources

- [SPAccessServiceApp](SPAccessServiceApp) ** Distributed **
- [SPAccessServices2010](SPAccessServices2010) ** Distributed **
- [SPAlternateUrl](SPAlternateUrl) ** Distributed **
- [SPAntivirusSettings](SPAntivirusSettings) ** Distributed **
- [SPAppCatalog](SPAppCatalog) ** Distributed ** Requires CredSSP **
- [SPAppDomain](SPAppDomain) ** Distributed **
- [SPAppManagementServiceApp](SPAppManagementServiceApp) ** Distributed **
- [SPAppStoreSettings](SPAppStoreSettings) ** Distributed **
- [SPAuthenticationRealm](SPAuthenticationRealm) ** Distributed **
- [SPAzureAccessControlServiceAppProxy](SPAzureAccessControlServiceAppProxy) ** Distributed **
- [SPBCSServiceApp](SPBCSServiceApp) ** Distributed **
- [SPBlobCacheSettings](SPBlobCacheSettings) ** Specific **
- [SPCacheAccounts](SPCacheAccounts) ** Distributed **
- [SPConfigWizard](SPConfigWizard) ** Utility **
- [SPContentDatabase](SPContentDatabase) ** Distributed **
- [SPDatabaseAAG](SPDatabaseAAG) ** Distributed **
- [SPDesignerSettings](SPDesignerSettings) ** Distributed **
- [SPDiagnosticLoggingSettings](SPDiagnosticLoggingSettings) ** Distributed **
- [SPDiagnosticsProvider](SPDiagnosticsProvider) ** Distributed **
- [SPDistributedCacheClientSettings](SPDistributedCacheClientSettings) ** Distributed **
- [SPDistributedCacheService](SPDistributedCacheService) ** Specific **
- [SPDocIcon](SPDocIcon) ** Common **
- [SPExcelServiceApp](SPExcelServiceApp) ** Distributed **
- [SPFarm](SPFarm) ** Specific **
- [SPFarmAdministrators](SPFarmAdministrators) ** Distributed **
- [SPFarmPropertyBag](SPFarmPropertyBag) ** Distributed **
- [SPFarmSolution](SPFarmSolution) ** Distributed **
- [SPFeature](SPFeature) ** Distributed **
- [SPHealthAnalyzerRuleState](SPHealthAnalyzerRuleState) ** Distributed **
- [SPIncomingEmailSettings](SPIncomingEmailSettings) ** Distributed **
- [SPInfoPathFormsServiceConfig](SPInfoPathFormsServiceConfig) ** Distributed **
- [SPInstall](SPInstall) ** Common **
- [SPInstallLanguagePack](SPInstallLanguagePack) ** Common **
- [SPInstallPrereqs](SPInstallPrereqs) ** Common **
- [SPIrmSettings](SPIrmSettings) ** Distributed **
- [SPLogLevel](SPLogLevel) ** Distributed **
- [SPMachineTranslationServiceApp](SPMachineTranslationServiceApp) ** Distributed **
- [SPManagedAccount](SPManagedAccount) ** Distributed **
- [SPManagedMetaDataServiceApp](SPManagedMetaDataServiceApp) ** Distributed **
- [SPManagedMetaDataServiceAppDefault](SPManagedMetaDataServiceAppDefault) ** Distributed **
- [SPManagedPath](SPManagedPath) ** Distributed **
- [SPMinRoleCompliance](SPMinRoleCompliance) ** Utility **
- [SPOAppPrincipalMgmtServiceAppProxy](SPOAppPrincipalMgmtServiceAppProxy) ** Distributed **
- [SPOfficeOnlineServerBinding](SPOfficeOnlineServerBinding) ** Distributed **
- [SPOutgoingEmailSettings](SPOutgoingEmailSettings) ** Distributed **
- [SPPasswordChangeSettings](SPPasswordChangeSettings) ** Distributed **
- [SPPerformancePointServiceApp](SPPerformancePointServiceApp) ** Distributed **
- [SPPowerPointAutomationServiceApp](SPPowerPointAutomationServiceApp) ** Distributed **
- [SPProductUpdate](SPProductUpdate) ** Common **
- [SPProjectServerAdditionalSettings](SPProjectServerAdditionalSettings) ** Distributed **
- [SPProjectServerADResourcePoolSync](SPProjectServerADResourcePoolSync) ** Distributed **
- [SPProjectServerGlobalPermissions](SPProjectServerGlobalPermissions) ** Distributed **
- [SPProjectServerGroup](SPProjectServerGroup) ** Distributed **
- [SPProjectServerLicense](SPProjectServerLicense) ** Distributed **
- [SPProjectServerPermissionMode](SPProjectServerPermissionMode) ** Distributed **
- [SPProjectServerServiceApp](SPProjectServerServiceApp) ** Distributed **
- [SPProjectServerTimeSheetSettings](SPProjectServerTimeSheetSettings) ** Distributed **
- [SPProjectServerUserSyncSettings](SPProjectServerUserSyncSettings) ** Distributed **
- [SPProjectServerWssSettings](SPProjectServerWssSettings) ** Distributed **
- [SPPublishServiceApplication](SPPublishServiceApplication) ** Distributed **
- [SPQuotaTemplate](SPQuotaTemplate) ** Distributed **
- [SPRemoteFarmTrust](SPRemoteFarmTrust) ** Distributed **
- [SPSearchAuthoritivePage](SPSearchAuthoritivePage) ** Distributed **
- [SPSearchContentSource](SPSearchContentSource) ** Distributed **
- [SPSearchCrawlerImpactRule](SPSearchCrawlerImpactRule) ** Distributed **
- [SPSearchCrawlMapping](SPSearchCrawlMapping) ** Distributed **
- [SPSearchCrawlRule](SPSearchCrawlRule) ** Distributed **
- [SPSearchFileType](SPSearchFileType) ** Distributed **
- [SPSearchIndexPartition](SPSearchIndexPartition) ** Distributed **
- [SPSearchManagedProperty](SPSearchManagedProperty) ** Distributed **
- [SPSearchMetadataCategory](SPSearchMetadataCategory) ** Distributed **
- [SPSearchResultSource](SPSearchResultSource) ** Distributed **
- [SPSearchServiceApp](SPSearchServiceApp) ** Distributed **
- [SPSearchServiceSettings](SPSearchServiceSettings) ** Distributed **
- [SPSearchTopology](SPSearchTopology) ** Distributed **
- [SPSecureStoreServiceApp](SPSecureStoreServiceApp) ** Distributed **
- [SPSecurityTokenServiceConfig](SPSecurityTokenServiceConfig) ** Distributed **
- [SPSelfServiceSiteCreation](SPSelfServiceSiteCreation) ** Distributed **
- [SPService](SPService) ** Distributed **
- [SPServiceAppPool](SPServiceAppPool) ** Distributed **
- [SPServiceAppProxyGroup](SPServiceAppProxyGroup) ** Distributed **
- [SPServiceAppSecurity](SPServiceAppSecurity) ** Distributed **
- [SPServiceIdentity](SPServiceIdentity) ** Distributed **
- [SPServiceInstance](SPServiceInstance) ** Specific **
- [SPSessionStateService](SPSessionStateService) ** Distributed **
- [SPShellAdmins](SPShellAdmins) ** Distributed **
- [SPSite](SPSite) ** Distributed **
- [SPSitePropertyBag](SPSitePropertyBag) ** Distributed **
- [SPSiteUrl](SPSiteUrl) ** Distributed **
- [SPStateServiceApp](SPStateServiceApp) ** Distributed **
- [SPSubscriptionSettingsServiceApp](SPSubscriptionSettingsServiceApp) ** Distributed **
- [SPTimerJobState](SPTimerJobState) ** Distributed **
- [SPTrustedIdentityTokenIssuer](SPTrustedIdentityTokenIssuer) ** Distributed **
- [SPTrustedIdentityTokenIssuerProviderRealms](SPTrustedIdentityTokenIssuerProviderRealms) ** Distributed **
- [SPTrustedRootAuthority](SPTrustedRootAuthority) ** Distributed **
- [SPTrustedSecurityTokenIssuer](SPTrustedSecurityTokenIssuer) ** Distributed **
- [SPUsageApplication](SPUsageApplication) ** Distributed **
- [SPUsageDefinition](SPUsageDefinition) ** Distributed **
- [SPUserProfileProperty](SPUserProfileProperty) ** Distributed **
- [SPUserProfileSection](SPUserProfileSection) ** Distributed **
- [SPUserProfileServiceApp](SPUserProfileServiceApp) ** Distributed ** Requires CredSSP **
- [SPUserProfileServiceAppPermissions](SPUserProfileServiceAppPermissions) ** Distributed **
- [SPUserProfileSyncConnection](SPUserProfileSyncConnection) ** Distributed **
- [SPUserProfileSyncService](SPUserProfileSyncService) ** Specific ** Requires CredSSP **
- [SPVisioServiceApp](SPVisioServiceApp) ** Distributed **
- [SPWeb](SPWeb) ** Distributed **
- [SPWebAppAuthentication](SPWebAppAuthentication) ** Distributed **
- [SPWebAppBlockedFileTypes](SPWebAppBlockedFileTypes) ** Distributed **
- [SPWebAppClientCallableSettings](SPWebAppClientCallableSettings) ** Distributed **
- [SPWebAppGeneralSettings](SPWebAppGeneralSettings) ** Distributed **
- [SPWebAppHttpThrottlingMonitor](SPWebAppHttpThrottlingMonitor) ** Distributed **
- [SPWebApplication](SPWebApplication) ** Distributed **
- [SPWebApplicationAppDomain](SPWebApplicationAppDomain) ** Distributed **
- [SPWebApplicationExtension](SPWebApplicationExtension) ** Distributed **
- [SPWebAppPeoplePickerSettings](SPWebAppPeoplePickerSettings) ** Distributed **
- [SPWebAppPermissions](SPWebAppPermissions) ** Distributed **
- [SPWebAppPolicy](SPWebAppPolicy) ** Distributed **
- [SPWebAppPropertyBag](SPWebAppPropertyBag) ** Distributed **
- [SPWebAppProxyGroup](SPWebAppProxyGroup) ** Distributed **
- [SPWebAppSiteUseAndDeletion](SPWebAppSiteUseAndDeletion) ** Distributed **
- [SPWebAppSuiteBar](SPWebAppSuiteBar) ** Distributed **
- [SPWebAppThrottlingSettings](SPWebAppThrottlingSettings) ** Distributed **
- [SPWebAppWorkflowSettings](SPWebAppWorkflowSettings) ** Distributed **
- [SPWordAutomationServiceApp](SPWordAutomationServiceApp) ** Distributed **
- [SPWorkflowService](SPWorkflowService) ** Distributed **
- [SPWorkManagementServiceApp](SPWorkManagementServiceApp) ** Distributed **

<a name="publishedcmdlets"></a>

# Published Cmdlets

Besides the DSC resource, the SharePointDsc module also publishes other cmdlets that offer
additional functionalities:

* [Export-SPConfiguration](Export-SharePoint-Configuration) - Export a SharePoint configuration to a DSC config
* [Export-DiagnosticData](Export-Diagnostic-Data) - Export various troubleshooting info of a server

<a name="knownissues"></a>

# Known Issues

There are some known issues (and their solutions/workarounds) with SharePointDsc or PowerShell:
* [Error: Exceeded the configured MaxEnvelopeSize quota](Error-Exceeded-the-configured-MaxEnvelopeSize-quota)
* [Setting up Central Administration on HTTPS](Setting-up-Central-Administration-on-HTTPS)
* [Using CredSSP on a domain controller](Using-CredSSP-on-a-Domain-Controller)
