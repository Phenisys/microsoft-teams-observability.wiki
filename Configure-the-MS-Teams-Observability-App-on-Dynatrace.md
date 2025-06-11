## 1 – Create a bucket

1. Go to **Settings** (new UI) → **Storage Management** → **+ Bucket**  
    - Name ⚠️ Respect the name and the case ⚠️  :
        
        ```jsx
        ms_teams
        ```
        

    - Display name:
        
        ```jsx
        Microsoft Teams Observability
        ```
        
    - Retention period (adjust as you want):
        
        ```tsx
        90
        ```
        
    - Bucket table type
        
        ```tsx
        logs
        ```
    

## 2 - Create a Pipeline

1. Go to **OpenPipeline** → **Logs** → **Pipelines** → **+ Pipeline**
    - Name:
        
        ```jsx
        MS Teams
        ```
        
2. Add a **Processor** in the tab **Processing** :
    - Type:
        
        ```jsx
        DQL
        ```
        

    - Name:
        
        ```jsx
        startDateTime
        ```
        
    - Matching Conditions:
        
        ```tsx
        log.source != "MSTeams_CollectionHealth"
        ```
        
    - DQL Processor Definition
        
        ```tsx
        parse content, "JSON{
        TIMESTAMP('S'):startDateTime
        }(flat=true)"
        ```

3.  Add 2 **Processors** in the tab **Metric Extraction** :
    - **ms.teams.callDurationS**
        - Type:
            
            ```tsx
            Value metric
            ```
            
        - Name:
            
            ```tsx
            ms.teams.callDurationS
            ```
            
        - Matching condition:
            
            ```tsx
            log.source == "MSTeams_CallRecords_CallMetadata"
            ```
            
        - Field extraction:
            
            ```tsx
             callDurationS
            ```
            
        - Metric Key:
            
            ```tsx
            log.ms.teams.callDurationS
            ```
            
        - Add the dimensions in Custom mode:
            
            ```tsx
            call.id
            type
            modalities
            countParticipants
            callHealth
            ```
            
            
    - **ms.teams.streamDurationS**
        - Type:
            
            ```tsx
            Value metric
            ```
            
        - Name:
            
            ```tsx
            ms.teams.streamDurationS
            ```
            
        - Matching condition:
            
            ```tsx
            log.source == "MSTeams_CallRecords_StreamDetails"
            ```
            
        - Field extraction:
            
            ```tsx
            streamDurationS
            ```
            
        - Metric Key:
            
            ```tsx
            log.ms.teams.streamDurationS
            ```
            
        - Add the dimensions in Custom mode:
            
            ```tsx
            type
            mediaLabel
            streamDirection
            streamHealth
            caller.userPrincipalName
            callee.userPrincipalName
            ```
4. Add a **Processor** in the tab **Storage** :
    - Type:
        
        ```jsx
        Bucket assignment
        ```
        

    - Name:
        
        ```jsx
        Microsoft Teams
        ```
        
    - Storage:
        
        ```tsx
        Microsoft Teams Observability
        ```
            
5. **Save** the Pipeline

## 3 – Create a Dynamic route
1. Go to **OpenPipeline** → **Logs** → **+ Dynamic route**  
    - Name  :
        
        ```jsx
        Microsoft Teams Observability
        ```
        

    - Matching condition:
        
        ```yaml
        log.source == "MSTeams_CollectionHealth"
        or log.source == "MSTeams_CallRecords_CallMetadata"
        or log.source == "MSTeams_CallRecords_StreamDetails"
        or log.source == "MSTeams_ServiceAnnouncement"
        or log.source == "MSTeams_Sites"
        ```
        
    - Pipeline:
        
        ```tsx
        Microsoft Teams Observability

        ```
        
## 4 – Allow URLs to Outbound connections
1. Go to **Settings** → **Preferences** → **Limit outbound connections**  
    - Allowed hosts  :
        
        ```jsx
        graph.microsoft.com
        ip-api.com
        login.microsoftonline.com
        ```

## 5 – Add the Microsoft credentials to the vault
1. Go to **Credential Vault** → **Add new credential**  
    - Credential type :
        
        ```jsx
        User and password or Certificate
        ```      
    - Credential name :
        
        ```jsx
        Teams token/certificate
        ```      
    - Credential scope :
        
        ```jsx
        AppEngine
        ```        
    - Dynatrace apps with access :
        
        ```jsx
        Microsoft teams Observability
        ```
    - Allow access without app context :
        
        ```jsx
        yes
        ```
    - Synchronization with external vault :
        
        ```jsx
        no
        ```
    - Username or Certificate:
        
        ```jsx
        the value of your Microsoft client id or the RSA certificate in PEM format with its private key
        ```
    - Password :
        
        ```jsx
        the value of your Microsoft client secret or the passphrase of the certificate if required
        ```
    - Description :
        
        ```jsx
        client_id/client_secret
        ```
    - Owner access only :
        
        ```jsx
        no
        ```
2. Save

## 6 – Configure the Microsoft Teams Observability App
1. Open the application and go to **installation & configuration**
2. Add the following settings in the **MS O365 Configurations** section :
   - MS O365 Authentication:
        
        ```jsx
        Select the credential you just created
        ```
   - MS O365 ClientId :
        
        ```jsx
        The clientId is necessary if you use a certificate to authenticate
        ```
   - MS O365 Tenant :
        
        ```jsx
        tenant id 
        ```
   - MS O365 Grant Type:
        
        ```jsx
        Teams token
        ```
   - MS O365 Scope :
        
        ```jsx
        https://graph.microsoft.com/.default
        ```

## 7 – Create the token for logs ingestion
1. Go to Access Token → Generate new token
   - Token name:
        
        ```jsx
        Microsoft Observability App
        ```
   
   - Scope :
        
        ```jsx
        Ingest logs
        ```

2. Copy the token in the file config.yaml after "dynatrace_api_token"

## 8 – Grant permission to the metrics and logs
1. Depending on your access restrictions, you may have to allow the user to read the content of the bucket. To do so, create an Access Policy with following permissions:
   - Policy statement :
        
        ```jsx
        //Home page metrics
        ALLOW storage:buckets:read WHERE storage:bucket-name = "default_metrics";
        ALLOW storage:metrics:read WHERE storage:bucket-name = "default_metrics";

        // Call Diagnostics and Site Overview
        ALLOW storage:buckets:read WHERE storage:bucket-name = "ms_teams";
        ALLOW storage:logs:read WHERE storage:bucket-name = "ms_teams";
        ```
