When working with SharePoint servers with PowerShell DSC, there are a number of other DSC modules which contain useful resources which can further assist with the automation of your environments.

## xWebAdministration

Available at: [https://github.com/PowerShell/xWebAdministration](https://github.com/PowerShell/xWebAdministration)

This module contains resources which are responsible for managing IIS, which obviously play a key role in the front end server role of a SharePoint farm.
These resources can manage site configuring for tasks such as bindings, or remove the default IIS sites and app pools to reduce clutter.

    xWebAppPool RemoveDotNet2Pool         { Name = ".NET v2.0";            Ensure = "Absent"; }
    xWebAppPool RemoveDotNet2ClassicPool  { Name = ".NET v2.0 Classic";    Ensure = "Absent"; }
    xWebAppPool RemoveDotNet45Pool        { Name = ".NET v4.5";            Ensure = "Absent"; }
    xWebAppPool RemoveDotNet45ClassicPool { Name = ".NET v4.5 Classic";    Ensure = "Absent"; }
    xWebAppPool RemoveClassicDotNetPool   { Name = "Classic .NET AppPool"; Ensure = "Absent"; }
    xWebAppPool RemoveDefaultAppPool      { Name = "DefaultAppPool";       Ensure = "Absent"; }
    xWebSite    RemoveDefaultWebSite      { Name = "Default Web Site";     Ensure = "Absent"; PhysicalPath = "C:\inetpub\wwwroot"; }

## xCredSSP

Available at [https://github.com/PowerShell/xCredSSP](https://github.com/PowerShell/xCredSSP)

The xCredSSP module is a simple way to automate CredSSP configuration. See [Remote sessions and the InstallAccount variable](Remote sessions and the InstallAccount variable) for more information on this.

## xStorage

Available at: [https://github.com/PowerShell/xStorage](https://github.com/PowerShell/xStorage)

This resource can be useful to ensure that attached disks are mounted to the correct drive letter, which can be important if you plan to move items such as ULS logs or search indexes on to separate drive letters. 

    xDisk LogsDisk { DiskNumber = 2; DriveLetter = "l" }
    xDisk IndexDisk { DiskNumber = 3; DriveLetter = "i" }