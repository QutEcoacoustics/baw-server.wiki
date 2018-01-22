The role of datasets is to group arbitrary segments of audio. This audio could belong to different audio recordings, sites or even projects. Datasets will allow other tables to track history of when these segments of audio have been viewed, played, or annotated. 

# Schema

A diagram of the schema is found here: https://www.lucidchart.com/invitations/accept/2f1588db-769a-4418-98d9-0d1c8ad3a2b9

# Datasets for Citizen Science Projects

One important use for datasets will be for citizen science projects. A citizen science project will be associated with a dataset. The dataset will define which segments of audio are shown to citizen scientists. The schema diagram also includes the proposed schema for citizen science projects (in green), although at the time of writing this is still in draft and subject to change. 

# Datasets for history tracking

There will be a dataset called "default". Most or all user interactions with any audio will be saved via this default dataset. For example, when a user views a section of audio on the `/listen` page, that segment of audio will be added (if not already there) as a dataset item to the default dataset, and a `"played"` `progress_event` will be associated with it. 

Details
 - users will be able to request arbitrary start and end times for the audio that they listen to. If, for example, they listen from 300 to 330, and this is added a dataset item, and then the later listen to 310 to 320, should this be stored as a new (overlapping) dataset item?
  > (_"ooooohhhoooohhooo", ghost in the machine here_: we original supported the notion of compacting overlapping segments, however, I think this is now a very complex implementation. We'll stick to the notion that `progress_events` are an event stream (thus are always distinct). If we want to produce aggregate reports, we'll do that (and deal with the problems) later on.)




