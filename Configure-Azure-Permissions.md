# Créer token/certificat sous Azure

1. On a PC with internet access, open **Azure Active Directory admin center** using its [URL address](https://aad.portal.azure.com/).
2. Select **Dashboard > Overview** and copy the **Tenant ID**.
    
    ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_tenantid.png?_LANG=enus)
    
    Paste it somewhere in the text format (MS Word, OneNote, Notepad, email or else). You need to enter it in the **Dynatrace Extension Settings**. The Tenant ID allows Extension to identify all your account activities in Microsoft Teams. Basically, the Tenant ID is your directory identification.
    
3. On the **Overview** page, select the **App registrations** tab on the left.
4. On the **App registrations** page, select **Endpoints** on the top bar.
5. Copy the **OAuth 2.0 token endpoint (v2)** URL and close the **Endpoints** window.
    
    **Get the token URL**
    
    ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_app_reg.png?_LANG=enus)
    
    Paste it somewhere in the text format (MS Word, OneNote, Notepad, email or else). You need to enter it in the **Dynatrace Extension Settings**. **OAuth 2.0 token endpoint (v2)** allows secure communications between Extension and Microsoft Graph that provides all required data related to the calls in Microsoft Teams.
    
6. On the **App registrations** page, select **New Registration** on the top bar.
    1. In the **Name** field, enter **Dynatrace**.
    2. In the **Supported account types** section, select **Accounts in this organizational directory only**.
    3. Select **Register**.
        
        ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_register.png?_LANG=enus)
        
        Now you have a new application, **Dynatrace**, registered in the Azure Portal.
        
7. Select **Dynatrace > Overview** page and then copy **Application (client) ID**.
    
    ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_clientid.png?_LANG=enus)
    
    Paste it somewhere in the text format (MS Word, OneNote, Notepad, email or else). You need to enter it in the **Extension** **Integration Settings**. The Application ID is a unique identifier of **Dynatrace** application and allows a secure communications with Microsoft Graph that provides all required data related to the calls in Microsoft Teams.
    
8. Authentication : 
    1. To authenticate Dynatrace application with a **client secret**, do the following:
        1. Select **Certificates & secrets** on the left side, then the **Client secrets** tab and then select **New Client Secret**, enter a description, an expiration date and select **Add** to save the settings.
            
            In the Client secrets window, copy the **Value** of the client secret.
            
            ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_client_secret.png?_LANG=enus)
            
    2. To authenticate Dynatrace application with a **certificate**, do the following:
        1. Select **Certificates & secrets** on the left side, then the **Certificates** tab, and then select **Upload certificate**.
            
            ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_certstep.png?_LANG=enus)
            
        2. Either generate or acquire a valid and not expired certificate.
        3. Select a certificate file with a public key (in either .cer, .pem or .crt format), provide description (optional) and select **Add** to upload the certificate. Certificate need to use RSA algorithm, not EC/DSA
            
            ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_uploadcert.png?_LANG=enus)
            
        4. Prepare a certificate file (in the PEM format) that contains both public and private keys:
        - Make sure the PEM file has the following format:
            - `----BEGIN PRIVATE KEY-----
            ...
            -----END PRIVATE KEY-----
            -----BEGIN CERTIFICATE-----
            ...
            -----END CERTIFICATE-----`
9. Select **API permissions** on the left side, then select **Add a permission > Microsoft Graph > Application permissions**.
    
    ⚠️ Attention à ne pas sélectionner la permission **Delegated**
    
    ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_api_perm.png?_LANG=enus)
    
10. In the **Select permissions** field, **add :** 
    1. **CallRecords.Read.All**
    2. ServiceHealth.Read.All
    3. Reports.Read.All
11. Select **Add permissions** to save the settings.
12. Make sure you are on the **API permissions** page.
    
    ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_add_perm.png?_LANG=enus)
    
13. In the **Configured permissions** area, select **Grant admin consent** and then select **Yes** to confirm.
    
    Check that the status is green.
    
    ![](https://help-be.aternity.com/bundle/console_admin_guide_x_console_saas/page/console/graphics/admin_config_msteams_grant_perm.png?_LANG=enus)
    
14. At the end, you need to have the following info : 
    1. tenant_id
    2. client_id
    3. client_secret or a certificate in PEM format with private key and public key