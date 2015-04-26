**Parameters**

 - ClearRemoteSessions (Key, boolean)

**Description**

This resource is used to clear any existing local PowerShell session objects. 
It is used to ensure that fresh sessions are used when applying configurations, as all the SharePoint specific commands use these sessions to impersonate the install account.
This resource should be used before any SharePoint specific configuration is initiated to ensure that any changes to modules or other components that load when a PowerShell session is opened are reloaded before a configuration application is attempted.

**Example**

    xSPClearRemoteSessions ClearRemotePowerShellSessions
    {
        ClearRemoteSessions = $true
    }