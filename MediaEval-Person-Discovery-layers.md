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
       "videoID": "BFMTV_BFMStory_2012-09-17_175500",
       "shotNumber": 134,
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
       "personName": "nycola_sarkozi",
       "source": "audio|image|both",
   },
}
```

### Hypothesized label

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
       "personName": "nycola_sarkozi",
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
           "personName1": "correctedPersonName1",
           "personName2": "correctedPersonName2"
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
       "isEvidence": "true|false"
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
               "height": 0.4,
               "width": 0.3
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
   "fragment_type": "personName"
}
```

#### Annotation

```json
{
   "_id": _ID_UNIQUE_EVIDENCE_GROUNDTRUTH,
   "id_layer": _ID_LAYER_UNIQUE_EVIDENCE_GROUNDTRUTH,
   "id_medium": ???,
   "fragment": nicolas_sarkozy,
   "data" : raw_image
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
           "personName": "nicolas_sarkozy",
           "type": "face|speakingface"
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
           "personName": "nicolas_sarkozy",
           "type": "face|speakingface"
       },
       { ... }
   ]
}
```

NB: one fragment may (will) be annotated more than once (by different annotators)

