# Run pl-neuproseg via CHRIS services

## Abstract

This page describes how to run ``pl-neuproseg`` using CHRIS backend services, ``pfcon``, ``pfioh``, and ``pman``.

These services handle different components of the distributed system:

* ``pfcon`` handles overall coordination and control and *must* run locally;
* ``pfioh`` handles file IO for the compute and is typically run on a remote host (but can of course be run locally, too);
* ``pman`` handles compute via docker images and is typically run on the same host as ``pfioh``.

## Preconditions

* A <tt>HOST_IP</tt> environment variable that denotes the IP of the host housing the service. In Linux, you can do:

```bash
export HOST_IP=$(ip route | grep -v docker | awk '{if(NF==11) print $9}')
```
# Starting the services

## Containerized services

Start the services 

### ``pfioh``
```bash
docker run -d fnndsc/pfioh           \
       --forever --httpResponse      \
       --createDirsAsNeeded          \
       --storeBase /hostFS/storeBase
```

### ``pman``
```bash
docker run -d fnndsc/pman  --rawmode 1 --http --port 5010 --listeners 12
```

## On the metal

# Testing the services

## ``pfioh``


 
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


