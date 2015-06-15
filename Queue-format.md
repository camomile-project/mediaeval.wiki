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
    "id_submission": LABEL_SUBMISSION_LAYER,
    "source": "audio|image",
    "id_medium": ID_MEDIUM,
    "id_shot": ID_SHOT,
    "start": 234.12,
    "end": 237.97
    "hypothesis": [
        "nicolas_sarkozi", "barack_obama"
    ],
    "others": [
        "francois_hollande",
        "segolene_royal",
        "bernard_hinault"
    ],
    "annotated_by": [
        "poignant", "barras"
    ],
}
```

### mediaeval.label.out

```json
{
    "input": {
        "id_submission": LABEL_SUBMISSION_LAYER,
        "source": "audio|image",
        "id_medium": ID_MEDIUM,
        "id_shot": ID_SHOT,
        "start": 234.12,
        "end": 237.97
        "hypothesis": [
            "nicolas_sarkozi", "barack_obama"
        ],
        "others": [
            "francois_hollande",
            "segolene_royal",
            "bernard_hinault"
        ],
        "annotated_by": [
            "poignant", "barras"
        ],  
    },
    "output": {
        "nicolas_sarkozy": "talking_face",
        "barack_obama": "not_sure",
        "segolene_royal": "talking_face"
    },
    "log": {
        "user": "bredin",
        "date": serverDate,
        "duration": durationInMilliseconds
    }
}
```