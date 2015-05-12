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
               "id_medium": _ID_MEDIUM,
               "start": "234.12",
               "end": "237.97"
           },
           "data":
           {
               "person_name": "nicolas_sarkozi",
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
           "is_evidence": "true|false",
           "person_name": "nicolas_sarkozi",
           "corrected_person_name": "nicolas_sarkozy",
           "source": "audio|image|both",
           "display": 
           {
               "time": 355.200,
               "bounding_box":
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
               "id_medium": _ID_MEDIUM,
               "start": "234.12",
               "end": "237.97",
               "id_shot": _ID_SHOT
           },
           "data":
           [
               {
                   "person_name": "nicolas_sarkozy",
                   "image": rawImage   
               },
               {
                   "person_name": "francois_holande",
                   "image": rawImage   
               },
               ...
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
               "id_shot": _ID_SHOT
           },
           "data":
           [
                "nicolas_sarkozy": "face|speakingFace",
                "francois_holande": "face|speakingFace",
                ...
           ]
       },
       ...
   ]
}
```