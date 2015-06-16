## Shot

#### Layer

```json
{
   "_id": _ID_LAYER_SHOT,
   "name": "Submission shot",
   "data_type": "empty",
   "fragment_type": "mediaeval.persondiscovery.shot",
   "description": {
       "source": "https://raw.githubusercontent.com/MediaevalPersonDiscoveryTask/metadata/d09bdb5a4d8756d8491361371e6e4a0027ebb2c1/dev/submission_shot/test2.shot",
   }
}
```

#### Annotation

```json
{
   "_id": _ID_SHOT,
   "id_layer": _ID_LAYER_SHOT,
   "id_medium": _ID_MEDIUM,
   "fragment": 
   {
       "shot_number": 134,
       "segment": 
       {
           "start": 353.554,
           "end": 357.874
       },
       "frames": 
       {
           "start": 8838,
           "end": 8946
       },
    },
    "data" : {}
}
```

## Hypothesized evidence

#### Layer

```json
{
   "_id": _ID_LAYER_EVIDENCE_HYPOTHESIS,
   "name": "Evidence hypothesis",
   "data_type": "mediaeval.persondiscovery.evidence",
   "fragment_type": "mediaeval.persondiscovery._id_shot",
   "description": {
      "id_label": _ID_LAYER_LABEL_HYPOTHESIS,
      "submission": "primary|contrastive",
      "status": "workInProgress|complete"
   }
}
```

#### Annotation

```json
{
   "_id": _ID_EVIDENCE_HYPOTHESIS,
   "id_layer": _ID_LAYER_EVIDENCE_HYPOTHESIS,
   "id_medium": _ID_MEDIUM,
   "fragment": _ID_SHOT,
   "data" :
   {
       "person_name": "nycola_sarkozi",
       "source": "audio|image|both",
   },
}
```

## Hypothesized label

#### Layer

```json
{
   "_id": _ID_LAYER_LABEL_HYPOTHESIS,
   "name": "Label hypothesis",
   "data_type": "mediaeval.persondiscovery.label",
   "fragment_type": "mediaeval.persondiscovery._id_shot",
   "description": {
       "id_evidence": _ID_LAYER_EVIDENCE_HYPOTHESIS,
       "submission": "primary|contrastive",
       "status": "workInProgress|complete"
   }
}
```

#### Annotation

```json
{
   "_id": _ID_LABEL_HYPOTHESIS,
   "id_layer": _ID_LAYER_LABEL_HYPOTHESIS,
   "id_medium": _ID_MEDIUM,
   "fragment": _ID_SHOT,
   "data" :
   {
       "person_name": "nycola_sarkozi",
       "confidence": 1.23
   },
}
```


## Hypothesized evidence mapping

#### Layer

```json
{
   "_id": _ID_LAYER_EVIDENCE_HYPOTHESIS_MAPPING,
   "name": "Evidence hypothesis mapping",
   "data_type": "empty",
   "fragment_type": "empty",
   "description": {
       "id_evidence": _ID_LAYER_EVIDENCE_HYPOTHESIS,
       "mapping": {
           "person_name1": "corrected_person_name1",
           "person_name2": "corrected_person_name2"
       }
   }
}
```

## Evidence groundtruth

#### Layer

```json
{
   "_id": _ID_LAYER_EVIDENCE_GROUNDTRUTH,
   "name": "Evidence groundtruth",
   "data_type": "mediaeval.persondiscovery.evidence",
   "fragment_type": "mediaeval.persondiscovery._id_shot",
   "description": {
       "source": "https://raw.githubusercontent.com/MediaevalPersonDiscoveryTask/metadata/d09bdb5a4d8756d8491361371e6e4a0027ebb2c1/dev/groundtruth/test2.eviref",
   }
}
```

#### Annotation

```json
{
   "_id": _ID_EVIDENCE_GROUNDTRUTH,
   "id_layer": _ID_LAYER_EVIDENCE_GROUNDTRUTH,
   "id_medium": _ID_MEDIUM,
   "fragment": _ID_EVIDENCE_HYPOTHESIS,
   "data" :
   {
       "is_evidence": "true|false"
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
}
```



## Unique evidence groundtruth images

#### Layer

```json
{
   "_id": _ID_LAYER_UNIQUE_EVIDENCE_GROUNDTRUTH,
   "name": "Evidence groundtruth",
   "data_type": "image",
   "fragment_type": "person_name"
}
```

#### Annotation

```json
{
   "_id": _ID_UNIQUE_EVIDENCE_GROUNDTRUTH,
   "id_layer": _ID_LAYER_UNIQUE_EVIDENCE_GROUNDTRUTH,
   "id_medium": ???,
   "fragment": nicolas_sarkozy,
   "data" : {
       "png": 100x100_PNG_BASE64,
       "gif": 100x100_GIF_BASE64,
       "PNG": {
           "number": N,
           "png": [N*100]x100_PNG_BASE64,
       }
   }
}
```


## Aggregated label groundtruth

#### Layer

```json
{
   "_id": _ID_LAYER_LABEL_GROUNDTRUTH,
   "name": "Label groundtruth",
   "data_type": "mediaeval.persondiscovery.label.list",
   "fragment_type": "mediaeval.persondiscovery._id_shot",
   "description": {
       "source": "https://raw.githubusercontent.com/MediaevalPersonDiscoveryTask/metadata/d09bdb5a4d8756d8491361371e6e4a0027ebb2c1/dev/groundtruth/test2.ref",
   }
}
```

#### Annotation

```json
{
   "_id": _ID_LABEL_GROUNDTRUTH,
   "id_layer": _ID_LAYER_LABEL_GROUNDTRUTH,
   "id_medium": _ID_MEDIUM,
   "fragment": _ID_SHOT,
   "data" :
   [
       {
           "person_name": "nicolas_sarkozy",
           "type": "face|speaking_face",
           "annotator": ["poignant", "barras"]
       },
       { ... }
   ]
}
```

## Complete set of label groundtruth

#### Layer

```json
{
   "_id": _ID_LAYER_LABEL_GROUNDTRUTH,
   "name": "Label groundtruth",
   "data_type": "mediaeval.persondiscovery.label.list",
   "fragment_type": "mediaeval.persondiscovery._id_shot",
   "description": {
       "source": "https://raw.githubusercontent.com/MediaevalPersonDiscoveryTask/metadata/d09bdb5a4d8756d8491361371e6e4a0027ebb2c1/dev/groundtruth/test2.ref",
   }
}
```

#### Annotation

```json
{
   "_id": _ID_LABEL_GROUNDTRUTH,
   "id_layer": _ID_LAYER_LABEL_GROUNDTRUTH,
   "id_medium": _ID_MEDIUM,
   "fragment": _ID_SHOT,
   "data" :
   [
       {
           "person_name": "nicolas_sarkozy",
           "type": "face|speaking_face"
       },
       { ... }
   ]
}
```

NB: one fragment may (will) be annotated more than once (by different annotators)

