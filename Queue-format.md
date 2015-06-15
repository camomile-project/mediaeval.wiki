## evidence

### mediaeval.evidence.in

```json
{
    "id_submission": LABEL_SUBMISSION_LAYER,
    "person_name": "nicolas_sarkozi",
    "source": "audio|image",
    "id_medium": ID_MEDIUM,
    "id_shot": ID_SHOT,
    "start": 234.12,
    "end": 237.97
}
```

### mediaeval.evidence.out

```json
{
    "input": {
        "id_submission": LABEL_SUBMISSION_LAYER,
        "person_name": "nicolas_sarkozi",
        "source": "audio|image",
        "id_medium": ID_MEDIUM,
        "id_shot": ID_SHOT,
        "start": 234.12,
        "end": 237.97,
    },
    "output": {
        "is_evidence": true|false,
        "person_name": "nicolas_sarkozy",
        "time": 235.24,
        "bounding_box": {
            "x": 0.1,
            "y": 0.2,
            "h": 0.4,
            "w": 0.3
        }
    },
    "log": {
        "user": "bredin",
        "date": serverDate,
        "duration": durationInMilliseconds
    }
}
```


## label

### mediaeval.label.in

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

### mediaeval.label.out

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