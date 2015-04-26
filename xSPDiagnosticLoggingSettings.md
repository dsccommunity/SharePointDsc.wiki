**Parameters**

 - LogPath (key, string)
 - LogSpaceInGB (required, uint32)
 - AppAnalyticsAutomaticUploadEnabled (write, boolean)
 - CustomerExperienceImprovementProgramEnabled (write, boolean)
 - DaysToKeepLogs (write, uint32) 
 - DownloadErrorReportingUpdatesEnabled (write, boolean)
 - ErrorReportingAutomaticUploadEnabled (write, boolean)
 - ErrorReportingEnabled (write, boolean)
 - EventLogFloodProtectionEnabled (write, boolean)
 - EventLogFloodProtectionNotifyInterval (write, uint32)
 - EventLogFloodProtectionQuietPeriod (write, uint32)
 - EventLogFloodProtectionThreshold (write, uint32)
 - EventLogFloodProtectionTriggerPeriod (write, uint32)
 - LogCutInterval (write, uint32)
 - LogMaxDiskSpaceUsageEnabled (write, boolean)
 - ScriptErrorReportingDelay (write, uint32)
 - ScriptErrorReportingEnabled (write, boolean)
 - ScriptErrorReportingRequireAuth (write, boolean)
 - InstallAccount (required, PSCredential)

**Description**

This resource is responsible for configuring settings to do with the diagnostic (ULS) logging on servers in the farm.
These settings are applied to the diagnostic logging service for the farm and do not need to be applied to each server individually, the settings will be propagated throughout the farm when they are set. 

**Example**

    xSPDiagnosticLoggingSettings ApplyDiagnosticLogSettings
    {
        InstallAccount                              = $InstallAccount
        LogPath                                     = "L:\ULSLogs"
        LogSpaceInGB                                = 10
        AppAnalyticsAutomaticUploadEnabled          = $false
        CustomerExperienceImprovementProgramEnabled = $true
        DaysToKeepLogs                              = 7
        DownloadErrorReportingUpdatesEnabled        = $false
        ErrorReportingAutomaticUploadEnabled        = $false
        ErrorReportingEnabled                       = $false
        EventLogFloodProtectionEnabled              = $true
        EventLogFloodProtectionNotifyInterval       = 5
        EventLogFloodProtectionQuietPeriod          = 2
        EventLogFloodProtectionThreshold            = 5
        EventLogFloodProtectionTriggerPeriod        = 2
        LogCutInterval                              = 15
        LogMaxDiskSpaceUsageEnabled                 = $true
        ScriptErrorReportingDelay                   = 30
        ScriptErrorReportingEnabled                 = $true
        ScriptErrorReportingRequireAuth             = $true
    }