## What happens


`Onboard-CloudHybridSearch-SPOONS.ps1` (Microsoft Download Center package, September 2025) signs in to SharePoint Online with `SharePointOnlineCredentials`, which uses legacy IDCRL sign-in. Microsoft retired IDCRL for SharePoint Online on 1 May 2026:

   https://devblogs.microsoft.com/microsoft365dev/migrating-from-idcrl-authentication-to-modern-authentication-in-sharepoint/

Because of this, the step **"Getting tenant info..." (`GetSPOTenantInfo`)** fails with **(403) Forbidden** for every tenant and account. Tenant/account configuration is not the cause. Until the updated onboarding script is published, use the attached wrapper script.

## What the attached script does

Download here:
[Invoke-SpoonsOnboardingWithOAuth.ps1](/.attachments/Invoke-SpoonsOnboardingWithOAuth-53cd97c4-afb4-4e7d-bfc6-bed5f2bd18bf.ps1)

`Invoke-SpoonsOnboardingWithOAuth.ps1` runs Microsoft’s onboarding script unchanged. The only difference is SharePoint Online sign-in:

1. You sign in to SharePoint Online with a device code (works with MFA), and the script gets an OAuth token.
2. It runs `Onboard-CloudHybridSearch-SPOONS.ps1`, which uses that token instead of retired user name/password sign-in.

All other steps (Microsoft Graph sign-in, app registration, farm configuration) remain the original script flow.

The token is kept in memory only and discarded when the script ends. No password is entered or stored.

## Before you start

- Same prerequisites as the onboarding script: SharePoint Server in the farm, elevated **Windows PowerShell 5.1** ("Run as administrator"; not PowerShell 7), farm administrator, Cloud SSA created, outbound HTTPS to Microsoft 365.
- Account: **Global Administrator**, or **SharePoint Administrator plus Application Administrator / Cloud Application Administrator**. Use the **same account** for SharePoint Online and Microsoft Graph sign-ins.
- Download `Cloud_Hybrid_Search_Scripts_Sep2025.zip` from https://www.microsoft.com/en-us/download/details.aspx?id=51490 and extract it. Put `Invoke-SpoonsOnboardingWithOAuth.ps1` in the same folder.
- If the files were downloaded from the internet, unblock them:

```powershell
Get-ChildItem <folder> -Filter *.ps1 | Unblock-File
```

## Steps

1. Open Windows PowerShell as administrator on the SharePoint server and go to the folder:

   ```powershell
   cd <folder>
   ```

2. Run (replace tenant)(if you have a cloudSSA is should detect it and use that ID):

   ```powershell
   .\Invoke-SpoonsOnboardingWithOAuth.ps1 -OnboardingScriptPath .\Onboard-CloudHybridSearch-SPOONS.ps1 -PortalUrl https://<tenant>.sharepoint.com
   ```

   Add `-AadAppId <id>` to reuse an existing "SharePoint OnPrem" app registration, and `-UpdateCertificate` if that app needs this farm’s certificate.

3. The script shows a message such as:  
   "To sign in, use a web browser to open https://microsoft.com/devicelogin and enter the code XXXXXXXX".  
   Open that page on any device, enter the code, and sign in as the tenant admin.  
   The script then shows "Signed in to SharePoint Online as <admin>".

4. The onboarding script starts. When it asks for Microsoft Graph sign-in, sign in as the same admin.

5. Success criteria: `"GetSPOTenantInfo succeed!"` followed by tenant info, and at the end `"All done!"`.

6. Start a full crawl of Cloud SSA content sources. Indexed items appear in SharePoint Online search after several minutes (query with `IsExternalContent:1`).

## If something fails

- Device code sign-in blocked by Conditional Access (for example `AADSTS53003`): get a SharePoint Online token another way and pass it with `-SpoAccessToken`, for example with Azure CLI:

```powershell
$t = az account get-access-token --resource https://<tenant>.sharepoint.com --query accessToken -o tsv
.\Invoke-SpoonsOnboardingWithOAuth.ps1 -OnboardingScriptPath .\Onboard-CloudHybridSearch-SPOONS.ps1 -PortalUrl https://<tenant>.sharepoint.com -SpoAccessToken (ConvertTo-SecureString $t -AsPlainText -Force)
```

- Consent or "application not found / not allowed" errors (`AADSTS65001`, `AADSTS700016`, ...) for SharePoint Online Management Shell: a Global Administrator must allow it, or use `-SpoAccessToken` as above.
- "Access denied" / 401 / 403 at "Getting tenant info": signed-in account is not Global Administrator or SharePoint Administrator.
- Please send the full console output of the run (it contains no secrets) if it still fails.