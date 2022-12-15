Our analysis system is designed to use a PBS cluster to execute jobs.

The following is an overview of how path mappings work between host
nodes, servers, and containers.

In this scenario there are four filesystems we have to contend with:

1. Host: The host for the baw-server
    - we assume the filesystems of the web servers and the workers is functionally equivalent
2. App: The container for the baw-server
3. Cluster: The PBS file system
    - We assume the filesystems on the head node and the worker nodes in the cluster are functionally equivalent
4. Analysis: The file system of whatever analysis container is run (if used)
    
How these various paths and working directories map between these filesystems is the subject of this article.

We'll work with some sample data:

- Instance: ecosounds
- API URL: api.ecosounds.org
- Analysis Job Id: 1
- Audio Recording ID: 1234
- Audio Recording UUID: abcdef01-23456789a-bcde-f1234567890a
- Audio Recording recorded at: 2022-12-15T09:30:00+10:00
- Site: SERF NE

## The `source` path

The source path is the path to the file to be analyzed. Even if the original audio path is available cross
filesystem, we won't use it because:

- we want nice names (not guids)
- we want our download counter to increment
- we don't want to expose writeable access to original audio directory
- we're more flexible in the long run if we decouple our file systems

### Mapping

- Host: N/A
- App: N/A
- Cluster: `{scratch}/source/20221215T093000+1000_SERF_NE_1234.wav`
    - downloaded on job start with something like `curl -OJ https://api.ecosounds.org/audio_recordings/1234/original`
    - deleted at end of job
- Container: `/data/source/20221215T093000+1000_SERF_NE_1234.wav` via a bind mount from `{scratch}/source/` to `/data/source`

## The `output` directory

The output directory is the folder where we want analysis results to go. 
Unlike the source, it is mapped directly to the file system.

### Mapping

- Host: `{root}/analysis_results/{analysis_job_id}/{first_two_uuid}/{uuid}/`
    - example: `/work/a2o/analysis_results/1/ab/abcdef01-23456789a-bcde-f1234567890a/`
- App: `{root}/analysis_results/{analysis_job_id}/{first_two_uuid}/{uuid}/`
    - example: `/data/analysis_results/1/ab/abcdef01-23456789a-bcde-f1234567890a/`
- Cluster: `{root}/analysis_results/{analysis_job_id}/{first_two_uuid}/{uuid}/`
    - example: `/work/a2o/analysis_results/1/ab/abcdef01-23456789a-bcde-f1234567890a/`
- Container: `/data/output`


