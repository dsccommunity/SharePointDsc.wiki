**Parameters**

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Key | String | Enable or Disable IRM on this farm | Present, Absent|
| **UseADRMS** | Write | Boolean | Use the RMS server published in this farm's Active Directory | |
| **RMSserver** | Write | String | Use the specified RMS server, must provide in URL format | |
| **InstallAccount** | Write | String | POWERSHELL 4 ONLY: The account to run this resource as, use PsDscRunAsAccount if using PowerShell 5 | |

**Description**

This resource is used to manipulate the IRM settings in SharePoint, integrating it with AD RMS

**Example**

    SPIrmSettings ContosoRMS
    {
      Ensure = "Present"
      RMSserver = "https://rms.contoso.com"    
    }


