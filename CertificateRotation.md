## Description
`Start-SdnCertificateRotation` can be used to rotate the certificates for Network Controllers.

## Requirements
- The cmdlet must run on one of the Network Controller Node. To install, follow [Install SdnDiagnostics Module](https://github.com/microsoft/SdnDiagnostics/wiki#installation)
- If the certificates used by Network Controllers has been expired. Please DO NOT remove the expired certificate. If the certificate have been removed from all Network Controller Nodes, the Network Controller cluster cannot be recovered. 

## Supported Scenarios

The cmdlet support below secenarios:
1. [**Auto generated self-signed certificate rotation**](#auto-generated-self-signed-certificate) Let the cmdlet generate all needed self-signed certificate and rotate Network Controller certificates. 
2. [**Bring Your Own Certificate**](#bring-your-own-certificate) You can generate your self-signed ceritifcate or request certificate from CA, then use those certificate for rotation. The cmdlet will install the certificates to all Network Controller nodes and seed to other Infrastructure nodes like SDN Mux Servers, SDN hosts. See [Manage Certificates for SDN](https://learn.microsoft.com/en-us/azure-stack/hci/manage/sdn-manage-certs) for the certificate requirements.
3. [**Use the pre-installed cerificate on Network Controller**](#use-the-pre-installed-certificate-on-network-controller) You can have the required certificates installed on Network Controller nodes and ensure trusted by other Infrastrucure nodes including SDN Mux Servers, SDN hosts. See [Manage Certificates for SDN](https://learn.microsoft.com/en-us/azure-stack/hci/manage/sdn-manage-certs) for the certificate requirements.

## Auto Generated Self-Signed Certificate

1. Start the cmdlet:
    - Start with default option. By default, the certificate generated will be valid for one year.
        ```powershell
        Import-Module -Name SdnDiagnostics -Force
        Start-SdnCertificateRotation -GenerateCertificate -CertPassword (Get-Credential).Password -Credential (Get-Credential)
        ```
    - To specify a different valid period for the auto generated certificate, use `-NotAfter` parameter. Example below showed valid for 5 years.
        ```powershell
        Import-Module -Name SdnDiagnostics -Force
        Start-SdnCertificateRotation -GenerateCertificate -CertPassword (Get-Credential).Password -NotAfter (Get-Date).AddYears(5) -Credential (Get-Credential)
        ```

2. There will be two prompts for credential. For 1st credential enter the password to protect the generated certificate. The username part can be anything and won't be used. For 2nd credential, use a credential have admin access to all NetworkController Nodes.
3. You will receive below warning after certificates generated. Press **Y** to continue. You can avoid any prompt for confirmation by specify `-Force` in `Start-SdnCertificateRotation`

    [[images/sdndiagnostics_start-sdncertificaterotation_certconfirm.png]]

4. Wait until the cmdlet finish.

## Bring Your Own Certificate

1. Prepare your certificates in `.pfx` format to a folder on one of the Network Controller node where you want to start the cmdlet.- 
2. Start the cmdlet:
    ```powershell
    Import-Module -Name SdnDiagnostics -Force
    Start-SdnCertificateRotation -CertPath "<Path where you put your certificates>" -CertPassword (Get-Credential).Password -Credential (Get-Credential)
    ```

3. There will be two prompts for credential. For 1st credential enter the password to protect the generated certificate. The username part can be anything and won't be used. For 2nd credential, use a credential have admin access to all NetworkController Nodes.
4. You will receive below warning after certificates generated. Press **Y** to continue. You can avoid any prompt for confirmation by specify `-Force` in `Start-SdnCertificateRotation`

    [[images/sdndiagnostics_start-sdncertificaterotation_certconfirm.png]]

5. Wait until the cmdlet finish.

### Use The Pre-Installed Certificate on Network Controller

1. Install the certificates use the way you prefered on all Network Controller Nodes and ensure they are trusted by other infrastrucutre nodes include SDN Mux Servers and SDN hosts. 
2. Create certificate rotation configuration:
    - Generate the default certificate rotation configuration
        ```powershell
        Import-Module -Name SdnDiagnostics -Force
        $certConfig = New-SdnCertificateRotationConfig
        $certConfig
        ```
    - Review the default certificate rotation configuration to confirm if the auto detected certificates are the one you want to use. By default, it will retrieve the latest issued certificate to be used. 

        Example:
        
        [[images/sdndiagnostics_start-sdncertificaterotation_certconfig.png]]
        
        >  **ws22ncx.corp.contoso.com** show the node certificates thumbprint

        > **NcRestCert** show the Network Controller Rest certificate thumbprint

        > **ClusterCredentialType** show the Network Controller Cluster authentication type. If this is not `X509`, the node certificate won't be used and won't be shown in the output

    - If the above `$certConfig` generated is incorrect. You can change it like:
        ```powershell
        $certConfig.NcRestCert = <new certificate thumbprint>
        ```
3. Start certificate rotation, enter the credential that have admin access all Network Controller Nodes.
    ```powershell
    Import-Module -Name SdnDiagnostics -Force
    Start-SdnCertificateRotation -CertRotateConfig $certConfig -Credential (Get-Credential)
    ```
  
4. You will receive below warning after certificates generated. Press **Y** to continue. You can avoid any prompt for confirmation by specify `-Force` in `Start-SdnCertificateRotation`

    [[images/sdndiagnostics_start-sdncertificaterotation_certconfirm.png]]

5. Wait until the cmdlet finish.


## Accounts to run PowerShell
There are two types of accounts used by SDN to authorize access. See [NC Security](https://docs.microsoft.com/en-us/windows-server/networking/sdn/security/nc-security#authorization) for more information.

- `-Credential` is used to specify account that have local admin privilege on Network Controller.
- `-NcRestCredential` is used to specify account that have access NC REST API. It is member of `ClientSecurityGroup` from [`Get-NetworkController`](https://docs.microsoft.com/en-us/powershell/module/networkcontroller/get-networkcontroller?view=windowsserver2019-ps). This account will be used to call REST API to update credential resource with new certificate.



