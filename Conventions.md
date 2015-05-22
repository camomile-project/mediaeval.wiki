## Groups

  - `organizer`
  - `robot`
  - `participant`
  - `annotator`
  - `team_{teamID}`

## (human) users

  - `bredin` (`organizer`, `participant`, `annotator`, `team_limsi`)
  - `bendris` (`participant`, `annotator`, `team_percolatte`)  

## robots

  - `robot_submission`
  - `robot_evidence`
  - `robot_label`

## Queues

  - `inSubmission`
    + description:  
      ```
      {'mediaeval': {'submission': 'in'}}
      ```
    + permissions:  
       ```
       {'users': {'robot_submission': ADMIN},
        'groups': {'participant': WRITE}}
       ```
  
  - `inEvidence`
    + description:  
      ```
      {'mediaeval': {'evidence': 'in'}}
      ```
    + permissions:  
       ```
       {'users': {'robot_evidence': ADMIN},
        'groups': {'annotator': WRITE}}
       ```

  - `outEvidence`
    + description:  
      ```
      {'mediaeval': {'evidence': 'out'}}
      ```
    + permissions:  
       ```
       {'users': {'robot_evidence': ADMIN},
        'groups': {'annotator': WRITE}}
       ```

  - `inLabel`
    + description:  
      ```
      {'mediaeval': {'label': 'in'}}
      ```
    + permissions:  
       ```
       {'users': {'robot_label': ADMIN},
        'groups': {'annotator': WRITE}}
       ```

  - `outLabel`
    + description:  
      ```
      {'mediaeval': {'label': 'out'}}
      ```
    + permissions: 
       ```
       {'users': {'robot_label': ADMIN},
        'groups': {'annotator': WRITE}}
       ```

