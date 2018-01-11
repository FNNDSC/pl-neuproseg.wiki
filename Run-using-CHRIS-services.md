# PACS Retrieve

## Abstract

This page describes how to directly perform a PACS retrieve using `pl-pacsretrieve`.  The operation of Retrieve is a bi-phase approach: query, retrieve. First, a query must be performed on the data -- this generates a result table. The result table is then used by the retrieve phase to perform the actual retrieve.

## Preconditions

* A <tt>HOST_IP</tt> environment variable that denotes the IP of the host housing the service. In Linux, you can do:

```bash
export HOST_IP=$(ip route | grep -v docker | awk '{if(NF==11) print $9}')
```

* Make sure that ``pfdcm`` has been started (see [here](https://github.com/FNNDSC/pfdcm/wiki/pfdcm-startup) for more info) and has been setup with a set of PACS hosts.

* Set the internal values specifying the remote PACS host according to [here](https://github.com/FNNDSC/pfdcm/wiki/pfdcm----initial-setup---specifying-internal-vars).

# `pfdcm` initialization

In this example, assume that `pfdcm` has been initialized with

```
pfdcm --forever --httpResponse --startlistener --setPACS '{
    "orthanc" : {
        "server_ip": "%HOST_IP",
        "aet": "CHIPS",
        "aet_listener": "CHIPS",
        "aec": "ORTHANC",
        "server_port": "4242"
    },
    "bch" : {
        "server_ip": "134.174.12.21",
        "aet": "FNNDSC-CHRIS",
        "aet_listener": "FNNDSC-CHRIS",
        "aec": "FNNDSC-CHRIS",
        "server_port": "104"
    },
    "bchdev" : {
        "server_ip": "134.174.12.21",
        "aet": "FNNDSC-CHRISDEV",
        "aet_listener": "FNNDSC-CHRISDEV",
        "aec": "FNNDSC-CHRIS",
        "server_port": "104"
    }
}'
```
 
# Running an actual PACS Retrieve

Assuming that `pfdcm` is setup and that the `HOST_IP` env var has been set, a query can be performed with

```
pacsretrieve.py       --pfdcm ${HOST_IP}:5015 \
                      --PatientID 4197037,4413943,4413054     \
                      --PACSservice bchdev    \
                      --pfurlQuiet            \
                      --serviceCallQuiet      \
                      --seriesSummaryKeys     \
"StudyDate,PatientID,md5_PatientID,PatientAge,PatientSex,ModalitiesInStudy,SeriesDescription,NumberOfSeriesRelatedInstances,SeriesInstanceUID,StudyInstanceUID"  \
                      --seriesSummaryFile seriesSummary.txt \
                      --studySummaryKeys \
"StudyDate,PatientID,md5_PatientID,PatientAge,PatientSex,PerformedStationAETitle,StudyDescription,StudyInstanceUID" \
                      --studySummaryFile studySummary.txt \
                      --resultFile results.json           \
                      --numberOfHitsFile hits.txt         \
                      --action query                      \
                      /tmp/query /tmp/query
```

followed by a retrieve

```
./pacsretrieve.py       --pfdcm ${HOST_IP}:5015             \
                        --PACSservice bchdev                \
                        --pfurlQuiet                        \
                        --serviceCallQuiet                  \
                        --action retrieve                   \
                        --priorHitsTable results.json       \
                        --pullSpec                          \
4197037:series:SeriesDescription:T1,T2/4413943:series:indexList:1,2,3,4,5/4413054:series:Description:DTI \
                        /tmp/query /tmp/data
```

_--30--_


