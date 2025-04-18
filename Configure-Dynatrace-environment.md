## 1 – Create a bucket

1. Go to **Settings** (new UI) → **Storage Management** → **+ Bucket**  
2. Fill in the bucket details  
3. **Bucket name** 
    
    ⚠️ Respect the name and the case ⚠️  

    ```txt
    ms_teams
    ```

4. Enter the desired retention period  
5. Select the **logs** table type 
6. Click **Create**  


## 2 - Create the Pipeline

1. Go to **OpenPipeline** → **Logs** → **Pipelines** → **+ Pipeline**
2. Set the Pipeline name : **MS Teams**
3. Add a **Processor** in the tab **Processing** :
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

4.  Add 2 **Processors** in the tab **Metric Extraction** :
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
            
        - Ajouter les Dimensions en mode Custom
            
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
            
        - Ajouter les Dimensions en mode Custom
            
            ```tsx
            type
            mediaLabel
            streamDirection
            streamHealth
            call.userPrincipalName
            callee.userPrincipalName
            ```
5. Add a **Processor** in the tab **Processing** :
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
        ms_teams
        ```
            
6. **Save** the Pipeline