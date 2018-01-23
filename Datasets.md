The role of datasets is to group arbitrary segments of audio. This audio could belong to different audio recordings, sites or even projects. Datasets will allow other tables to track history of when these segments of audio have been viewed, played, or annotated. 

# Schema

A diagram of the schema is found here: https://www.lucidchart.com/invitations/accept/2f1588db-769a-4418-98d9-0d1c8ad3a2b9

# Datasets for Citizen Science Projects

One important use for datasets will be for citizen science projects. A citizen science project will be associated with a dataset. The dataset will define which segments of audio are shown to citizen scientists. The schema diagram also includes the proposed schema for citizen science projects (in green), although at the time of writing this is still in draft and subject to change. 

Citizen-scientist's responses will not be saved as progress progress events, but will be instead be saved elsewhere. Progress events may eventually be used by the algorithm that selects dataset items to be shown to citizen scientists. 

# Datasets for history tracking

There will be a dataset called "default". Most or all user interactions with any audio will be saved via this default dataset. For example, when a user views a section of audio on the `/listen` page, that segment of audio will be added (if not already there) as a dataset item to the default dataset, and a `"played"` `progress_event` will be associated with it. 

Details
 - users will be able to request arbitrary start and end times for the audio that they listen to. If, for example, they listen from 300 to 330, and this is added a dataset item, and then the later listen to 310 to 320, should this be stored as a new (overlapping) dataset item?
  > (_"ooooohhhoooohhooo", ghost in the machine here_: we original supported the notion of compacting overlapping segments, however, I think this is now a very complex implementation. We'll stick to the notion that `progress_events` are an event stream (thus are always distinct). If we want to produce aggregate reports, we'll do that (and deal with the problems) later on.)

# Implementation specifics

## Immutability
- Datasets can have their name and description edited. They should therefore store the updated_at time and updater id.
- Datasets are not deletable. Progress events will be associated with dataset_items and rather than have to consider the implications of cascading the delete all through all the dependents, it will be better just to have datasets live forever once created. We envisage their being a few large datasets, which means that there should be no great need to clear away old unused datasets. 
- Progress events are not updatable or deletable. They record an event that happened at one moment in time, and therefore it is conceptually incorrect to allow them to be modified. 
- For simplicity, dataset items will initially be immutable and non-deletable. It is foreseeable that the requirement to remove dataset items from a dataset may arise. For example, the dataset items of a citizen science project may be deemed to be irrelevant to the project after they have been added. This situation would also occur for most other applications of datasets other than the default history tracking dataset. 


