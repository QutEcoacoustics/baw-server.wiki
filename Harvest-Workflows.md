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

[![](https://mermaid.ink/img/pako:eNqNkjtOxDAQhq9iXKJNQ2mtUkFHBSVB0WDPbiziOHImWdBqz7ANEhVCHICe83ABOAJJHDYPshK2ZI1nvn8elrdcWoVc8IKA8FzD2oEJqrMoY_VS2qEkbTN2eeU9LcZkYrVEtlx6Iwx9MMNNnICrsCAWBCHrOPG5f__62HvGn12CBirz1ILS2VowvWInBTkEU1_ZUDXHxwe0Vf4VeumBb9UGCRQQxPhADtrZBPt-fXrz8Ex4LHNYadyIUXOT4HSqmewD8L8NDSS5sxKLYpK897aQtCZPkVAce47--ZjovcehcVJf19M3p7fTki_PcGcdNUSz-YIbdAa0qn_atlFFnBI0GHFRmwrcfcSjbFdzZV6PixdKk3VcrCAtcMGhJHv9mEkuyJX4C3W_taN2P3-3BiQ)](https://mermaid.live/edit#pako:eNqNkjtOxDAQhq9iXKJNQ2mtUkFHBSVB0WDPbiziOHImWdBqz7ANEhVCHICe83ABOAJJHDYPshK2ZI1nvn8elrdcWoVc8IKA8FzD2oEJqrMoY_VS2qEkbTN2eeU9LcZkYrVEtlx6Iwx9MMNNnICrsCAWBCHrOPG5f__62HvGn12CBirz1ILS2VowvWInBTkEU1_ZUDXHxwe0Vf4VeumBb9UGCRQQxPhADtrZBPt-fXrz8Ex4LHNYadyIUXOT4HSqmewD8L8NDSS5sxKLYpK897aQtCZPkVAce47--ZjovcehcVJf19M3p7fTki_PcGcdNUSz-YIbdAa0qn_atlFFnBI0GHFRmwrcfcSjbFdzZV6PixdKk3VcrCAtcMGhJHv9mEkuyJX4C3W_taN2P3-3BiQ)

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

1. (newHarvest) Create a new harvest

   ```JSON
   PATCH /projects/:projectId/harvests
   {
     "harvest": {
       "streaming": false
     }
   }
   ```

1. (batchUploading) Upload files using SFTPGO login details from previous request

1. (batchUploading) During upload process, show [harvest report](#poll-harvest-reports) to user

1. (batchUploading) During upload process, show [harvested audio files](#filter-audio-recordings-by-harvest) to user

1. (batchUploading) Transition to metadata extraction stage

   ```JSON
   PATCH /projects/:projectId/harvests/:harvestId
   {
     "harvest": {
       "status": "metadata_extraction"
     }
   }
   ```

1. (metadataExtraction) During extraction process, show [harvest report](#poll-harvest-reports) to user

1. (metadataExtraction) During extraction process, show [harvested audio files](#filter-audio-recordings-by-harvest) to user

1. (metadataExtraction) Use [harvest report](#poll-harvest-reports) polling to know when harvest stage is changed

1. (metadataReview)

   1. (metadataReview) Wrong file mappings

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

      - (metadataReview) Transition to metadata extraction stage

        ```JSON
        PATCH /projects/:projectId/harvests/:harvestId
        {
            "harvest": {
                "status": "metadata_extraction"
            }
        }
        ```

   1. (metadataReview) Missing/Corrupted files in upload

      - (metadataReview) Transition to batch uploading stage

        ```JSON
        PATCH /projects/:projectId/harvests/:harvestId
        {
            "harvest": {
                "status": "uploading"
            }
        }
        ```

   1. (metadataReview) No un-fixable validation errors

      - Transition to processing stage

        ```JSON
        PATCH /projects/:projectId/harvests/:harvestId
        {
            "harvest": {
                "status": "processing"
            }
        }
        ```

1. (processing) During processing process, show [harvest report](#poll-harvest-reports) to user

1. (processing) During processing process, show [harvested audio files](#filter-audio-recordings-by-harvest) to user

1. (processing) Use [harvest report](#poll-harvest-reports) polling to know when harvest stage is changed to review

1. (review) Show full [harvest report](#poll-harvest-reports) to user

   1. (review) If problem with final results, transition to batch uploading stage

      ```JSON
      PATCH /projects/:projectId/harvests/:harvestId
      {
          "harvest": {
              "status": "uploading"
          }
      }
      ```

   1. (review) If no problems, transition to complete stage

      ```JSON
      PATCH /projects/:projectId/harvests/:harvestId
      {
          "harvest": {
              "status": "complete"
          }
      }
      ```

1. (complete) Show final statistics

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
