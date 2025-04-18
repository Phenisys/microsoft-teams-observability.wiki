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
    

## 2 - Create the Pipeline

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
            log.source == "MSTeams_CallRecords_CallMetadata”
            ```
            
        - Field extraction:
            
            ```tsx
             callDurationS
            ```
            
        - Metric Key:
            
            ```tsx
            ms.teams.callDurationS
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
            ms.teams.streamDurationS
            ```
            
        - Add the dimensions in Custom mode:
            
            ```tsx
            type
            mediaLabel
            streamDirection
            streamHealth
            call.userPrincipalName
            callee.userPrincipalName
            ```
4. Add a **Processor** in the tab **Processing** :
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