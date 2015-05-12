## evidence

### InComingQueue

```json
{
  "_id": _ID_LAYER_INCOMINGQUEUE_EVIDENCE,
  "name": "inEvidence",
  "list": 
   [
       {
           "fragment":
           {
               "medium_id": _ID_MEDIUM,
               "start": "234.12",
               "end": "237.97"
           },
           "data":
           {
               "personName": "nicolas_sarkozi",
               "source": "audio|image"
           },
           "id_evidence": _ID_EVIDENCE_HYPOTHESIS
       },
       ...
   ]
}
```

### OutComingQueue

```json
{
  "_id": _ID_LAYER_OUTCOMINGQUEUE_EVIDENCE,
  "name": "outEvidence",
  "list": 
   [
       {
           "id_evidence": _ID_EVIDENCE_HYPOTHESIS,
           "isEvidence": "true|false",
           "personName": "nicolas_sarkozi",
           "correctedPersonName": "nicolas_sarkozy",
           "source": "audio|image|both",
           "display": 
           {
               "time": 355.200,
               "boundingBox":
               {
                   "x": 0.1,
                   "y": 0.2,
                   "h": 0.4,
                   "w": 0.3
               }
           }
       },
       ...
   ]
}
```


## label

### InComingQueue

```json
{
  "_id": _ID_LAYER_INCOMINGQUEUE_LABEL,
  "name": "inLabel",
  "list": 
   [
       {
           "fragment":
           {
               "medium_id": _ID_MEDIUM,
               "start": "234.12",
               "end": "237.97",
               "_id_shot": _ID_SHOT
           },
           "data":
           [
               {
                   "personName": "nicolas_sarkozy",
                   "Image": rawImage   
               },
               {
                   "personName": "francois_holande",
                   "Image": rawImage   
               },
               ....
           ]
       },
       ...
   ]
}
```

### OutComingQueue

```json
{
  "_id": _ID_LAYER_OUTCOMINGQUEUE_LABEL,
  "name": "outLabel",
  "list": 
   [
       {
           "fragment":
           {
               "medium_id": _ID_MEDIUM,
               "_id_shot": _ID_SHOT
           },
           "data":
           [
                "nicolas_sarkozy": "face|speakingFace",
                "francois_holande": "face|speakingFace",
                ....
           ]
       },
       ...
   ]
}
```