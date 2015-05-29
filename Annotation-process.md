

1. Upload shot segmentation
 - Create the layer _ID_LAYER_SHOT
 - for each shot in videoID.shot files, create an annotation _ID_SHOT with its segmentation

2. Create queues
 - `submission`: list of submissions to process
 - `InComingEvidence`: list of evidences to correct, fill by the `demon_evidence_annotation` 
 - `OutGoingEvidence`: list of evidences corrected, fill by the `demon_label_annotation`
 - `InComingLabel`: list of shots to correct
 - `OutGoingLabel`: list of shots corrected

3. For each submission: 
 - Create layers: `_ID_LAYER_EVIDENCE_HYPOTHESIS`, `_ID_LAYER_LABEL_HYPOTHESIS` and `_ID_LAYER_EVIDENCE_HYPOTHESIS_MAPPING`
 - For each line of the `submission.evidence` and `submission.label` files, create an annotation `_ID_EVIDENCE_HYPOTHESIS` and `_ID_LABEL_HYPOTHESIS` in the good layer
 - Duplicate `_ID_LAYER_EVIDENCE_HYPOTHESIS`, `_ID_LAYER_LABEL_HYPOTHESIS` and the corresponding annotations to keep the original submission

4. `demon_submission`:
 - For every new submission, push into the queue `submission` a new element with `_ID_LAYER_EVIDENCE_HYPOTHESIS` 

5. `demon_evidence_annotation`:
 - for each `_ID_LAYER_EVIDENCE_HYPOTHESIS` in the queue `submission`:
    * For each annotations in the layer `_ID_LAYER_EVIDENCE_HYPOTHESIS`:
       + get the fragment and the data
       + If there is not already annotations corresponding to this fragment and this data in the `OutGoingEvidence`: push in the `InComingEvidence` queue a new annotation to process
 - Prune the `InComingEvidence` queue with the annotations in the `OutGoingEvidence` queue

6. `demon_label_annotation`:
