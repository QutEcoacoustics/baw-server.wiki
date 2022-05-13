Our new harvester APIs have been designed to work in two ways: _streaming mode_ or _batch mode_.

Streaming mode is intended for use by automated sensors that send audio back to the workbench as they collect it. It is the stricter form of the harvest modes and does not support corrective actions or free-form arrangements of files. Any files that fail validation are simply ignored.

Batch mode is intended for direct use by users. It supports corrective actions by users when validations fail, and allows for a free form upload of files. 

## Stages

A harvest model is a state machine. It has stages it can transition to. Some transitions are automatic, some must be manually activated.

| status               | streaming  | description                                                                                                                                                |
|----------------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| :new_harvest         | true/false | Initial state used only server side                                                                                                                        |
| :uploading           | true/false | A software defined SFTP service is created and enabled for uploads                                                                                         |
| :metadata_extraction | false      | SFTP connection is disabled, our workers validate files                                                                                                    |
| :metadata_review     | false      | Users can review the state of the harvest.<br>Corrective actions can taken.<br>The harvest can be transitioned back to :uploading or :metadata_extraction. |
| :processing          | false      | The final ingestion phase                                                                                                                                  |
| :complete            | false      | A final state. One a harvest enters this phase it cannot transition to any other phase. The SFTP connection is deleted and can never be reactivated.       |                                                                                      |

# State machine diagram

[![](https://mermaid.ink/img/pako:eNqNkkFOwzAQRa9ivETNhqVVZQUnYElQNDjTxiK2I2eSgqqeoRskVghxAPachwvAEXDi0DQhlbAly555_9sezZZLmyEXvCIgvFSwdqCj5iIxiWF-dGEmc6sksuUybOI4JA1u0hxcgxWxKIpZz4nP_fvXxz4wYe0NWqguCwuZMmvB1IqdVeQQtD-yY9Ucnx7QTvlXGKQHvlNrJMiAIMUHciBJWSPY9-vTW4Bn0mOZw0bhRoweN0lOfzXjfgT-90FHktJZiVU1MR-iHSStLgskFKfKMZSPiSF6GhqbhnsDfXN-O73y5RnurKOWaCdfcI1Og8p8Z21bVcIpR40JF36bgbtPeGJ2nqtL_128yhRZx8UKigoXHGqy149GckGuxl-o786e2v0Ao2sBJQ)](https://mermaid.live/edit#pako:eNqNkkFOwzAQRa9ivETNhqVVZQUnYElQNDjTxiK2I2eSgqqeoRskVghxAPachwvAEXDi0DQhlbAly555_9sezZZLmyEXvCIgvFSwdqCj5iIxiWF-dGEmc6sksuUybOI4JA1u0hxcgxWxKIpZz4nP_fvXxz4wYe0NWqguCwuZMmvB1IqdVeQQtD-yY9Ucnx7QTvlXGKQHvlNrJMiAIMUHciBJWSPY9-vTW4Bn0mOZw0bhRoweN0lOfzXjfgT-90FHktJZiVU1MR-iHSStLgskFKfKMZSPiSF6GhqbhnsDfXN-O73y5RnurKOWaCdfcI1Og8p8Z21bVcIpR40JF36bgbtPeGJ2nqtL_128yhRZx8UKigoXHGqy149GckGuxl-o786e2v0Ao2sBJQ)

```mermaid
stateDiagram-v2
    direction LR
    state choice <<choice>>
    new_harvest -->  choice:⏭️
    
    choice --> uploading: if !streaming ⏭️
    choice --> uploading_streaming: if streaming ⏭️

    uploading --> metadata_extraction: 🔡
    metadata_extraction --> metadata_review: ⏭️
    metadata_review --> uploading: 🔡
    metadata_review --> metadata_extraction: 🔡
    metadata_review --> processing: 🔡
    processing --> complete: ⏭️

    uploading_streaming : uploading
    uploading_streaming --> complete: 🔡

    [*] --> complete: ❗abort
```

- ⏭️ denotes an automatic transition
- 🔡 denotes an manual transition that must be done by a client with a `PATCH` request that modifies `status`

## Streaming Upload

1. (new_harvest) Create a new harvest

   ```JSON
   POST /projects/:projectId/harvests
   {
     "harvest": {
       "streaming": true
     }
   }
   ```
1. (uploading) Upload files using SFTPGO login details from previous request
    - New directories cannot be made. Files must be uploaded into existing sub-directories.
    - During upload process, show [harvest report](#poll-harvest-reports) to user
    - During upload process, show [harvested audio files](#filter-audio-recordings-by-harvest) to user
1. (uploading) Complete the harvest
   ```JSON
   PATCH /projects/:projectId/harvests/:harvestId
   {
     "harvest": {
       "status": "complete"
     }
   }
   ```
1. (complete) Show final statistics from the [harvest report](#poll-harvest-reports)

## Batch Upload

1. (new_harvest) Create a new harvest
   ```JSON
   POST /projects/:projectId/harvests
   {
     "harvest": {
       "streaming": false
     }
   }
   ```
1. (uploading) Upload files using SFTPGO login details from previous request
    - During upload process, show [harvest report](#poll-harvest-reports) to user
1. (uploading) Transition to metadata extraction stage
   ```JSON
   PATCH /projects/:projectId/harvests/:harvestId
   {
     "harvest": {
       "status": "metadata_extraction"
     }
   }
   ```
1. (metadata_extraction) Poll for updates. The harvest will transition to the next state automatically.
    - During extraction process, show [harvest report](#poll-harvest-reports) to user
1. (metadata_review) Review changes. Three courses of action available:
   1. Change a directory mapping to add metadata to files
      - (metadataReview) Fix file mappings
        ```JSON
        PATCH /projects/:projectId/harvests/:harvestId
        {
            "harvest": {
                "mappings": [
                    ...harvest.mappings,
                    {
                        "site_id": 1,
                        "path": "path/to/folder",
                        "utc_offset": "+10:00",
                        "recursive": true
                    }
                ]
            }
        }
        ```
      - Then transition back to the metadata extraction stage ⤴️
        ```JSON
        PATCH /projects/:projectId/harvests/:harvestId
        {
            "harvest": {
                "status": "metadata_extraction"
            }
        }
        ```
   2. Files need to be changed or rearranged
      - Transition to back to the uploading stage ⤴️
        ```JSON
        PATCH /projects/:projectId/harvests/:harvestId
        {
            "harvest": {
                "status": "uploading"
            }
        }
        ```
   3. Ready to advance
      - any yet to be fixed fixable errors will be processed as failures
      - any non-fixable errors will be processed as failures
      - any files that have no errors _should_ be harvested successfully
      - Transition to processing stage
        ```JSON
        PATCH /projects/:projectId/harvests/:harvestId
        {
            "harvest": {
                "status": "processing"
            }
        }
        ```
1. (processing) Poll for updates. The harvest will transition to the next state automatically.
    - During processing, show [harvest report](#poll-harvest-reports) to user
    - During processing, show [harvested audio files](#filter-audio-recordings-by-harvest) to user
1. (complete) Show final statistics
    - Show [harvest report](#poll-harvest-reports) to user
    - Show [harvested audio files](#filter-audio-recordings-by-harvest) to user

## General API Queries

### Poll Harvest Reports

```JSON
GET /projects/:projectId/harvests/:harvestId
```

### Filter Audio Recordings By Harvest

```JSON
PATCH /audio_recordings/filter
{
  "filter": {
    "harvests.id": { "eq": harvest.id }
  }
}
```
