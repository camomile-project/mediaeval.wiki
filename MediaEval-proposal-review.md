> Survey edits? Let us know if there is something about the editing of the proposal into the task abstract that you do not agree with. (There are some specific questions for your below.)

INA will provide us with more data than we initially expected (around 100 hours of broadcast news).
Therefore, we plan to use the full REPERE corpus as development set (137 hours, 50 of which are annotated). The test set will be composed of INA corpus and AGORA corpus. We are still not sure about the (smaller) Turkish dataset as it is likely that we will not be able to produce speech transcription and named entity detection for it. 

Since the size of the development set is no longer a problem (137 hours), can you please delete the following survey question?
```
Keeping in mind that algorithms may not use pre-trained biometric models, 
what should be the size of the development set for parameter tuning?
```

After thorough internal discussion, we decided not to target journalists and anchors. Also, we feel that the corresponding survey question could be confusing for potential participants so we would rather delete the following survey question:
```
What do you think of NOT annotating recurring TV anchors and journalists? (Again, keeping in mind that it is probably not feasible to annotate all of the data.)
```

Can you please improve the following survey question:
```
Is your participation affected by the languages included in the training data? Recall from above, these are French, Catalan and possibly Turkish. If you have an opinion, please comment. 
```
by this version:
```
Is your participation affected by the languages included in the data (French and Catalan)? Recall that automatic speech transcription, optical character recognition and named entity detection will be provided for both the training and test sets. If you have an opinion, please comment.
```
This is to make sure potential participants understand it is not necessary to be an expert in speech or natural language processing to address this task.

> Task blurb OK? Check out your task blurb at: https://titanpad.com/mediaeval2015 and make any edits you would like directly there.

We propose this new version to make sure potential participants understand the corpus will be provided alongside speech and overlay transcriptions. Also, we want to emphasize the use of this new INA corpus.
```
Given raw TV broadcasts, each shot must be automatically tagged with the name(s) of people who can be both seen as well as heard in the shot. The list of people is not known a priori and their names must be discovered in an unsupervised way from provided text overlay or speech transcripts. The task will be evaluated on a new French corpus (provided by INA) and the AGORA Catalan corpus, using standard information retrieval metrics based on a posteriori collaborative annotation of the corpus
```
We have already edit the task blurb in the titanpad?

> I edited your description a bit to make is more understandable for the average survey participant (the participants have a wide variety of backgrounds.) Please check my reformulations.

We checked your reformulation and propose the following version
```
Participants are provided with a collection of TV broadcasts pre-segmented into shots, along with the output of several baseline components: speaker diarization, face detection and tracking, speech transcription, video OCR and named entity detection. 

Participants are asked to provide, for each shot, the list of names of persons speaking AND appearing at the same time. The main novelty of the task is that the list of persons is not provided a priori, and person models (neither voice nor face) may not be trained on external data. The only way to identify a person is by finding their name in the audio (e.g., using speech transcription) or visual (e.g., using optical character recognition) streams and associating them to the correct person making the task completely unsupervised. For each returned shot, participants are also asked to provide the proof of their assertion (e.g. a short excerpt of the test set showing the person AND its name at the same time).

The task data will include the original REPERE corpus set (50 hours annotated, 137 hours of raw videos) as development set. The test set is composed of 100 hours of French TV news and 43 hours of various Catalan TV shows (the AGORA corpus). The task will be evaluated using standard information retrieval metrics based on a posteriori collaborative annotation of the corpus. 
```

In this new version, we (once again) try to make it clear what metadata are available to participants.
We also make it clear that the INA dataset will serve as test set and the REPERE dataset as development set only. Finally, we mention the "proof" that (we think) makes the task a bit more interesting.

> I added a question on the size of your training set. This will give you an idea if people have computational limitations. If participants later comment that it was too large or too small, it is better to have the peace of mind that you already asked about this point on the survey. Please check it out.

Good idea. Thanks.

> This question is difficult to understand:
> “Would you be interested in submitting contrastive runs using supervised person identification algorithms?”
> The task description says that it does not admit the use of biometric models (which sound like they are models that are supervised, ie., trained on additional external data). Then it goes on to ask if supervised algorithms should be used. Do you mean: “Do you agree with the decision not to admit the use of models trained on external data, or should such a condition be admitted for contrastive purposes?”
> I tried to make this more understandable to the survey respondents. Please check it out, and let me know which formulations you would like changed.

OK. Fine for us.

> There should be a question on the survey about the proof. This is an interesting concept, and it would be good to get feedback from the survey participants to ensure that they understand it.

Good idea. We propose to add the following survey question:

```
Participants are asked to provide a proof for each returned shot (e.g. a short excerpt of the test set showing the person AND its name at the same time). Do you think this will influence the design of your algorithms? If you have an opinion, please comment.
```


> Review of Task Proposal:

> The task is Mediaeval compatible, mostly because of its multimodal aspect (ASR, OCR, NLP, image processing). The social aspect is limited as of now. If the task goes on after 2015, it might be worth considering the use of social data in addition to broadcast material. There are obvious use cases behind the task but they’re mostly on the professional side (typically, asset management companies and archivists) because the material must be broadcasted material for the task to make sense. The general public usually don’t have direct access to such data but rather access via media diffusion sites. Hence, the task certainly addresses the needs of some business companies but it’s not so sure if customer’s needs are addressed (the human aspect of Mediaeval).

Point taken. We will think about it for next year edition.

> I believe the main task is now easy to understand. The hardest part to apprehend is the probably the proof part. While providing a “proof” to explain why the decision was taken by the system is interesting from a diagnostic point of view, I can’t see the interest of it from an application point of view. It also seems to me that it adds a strong bias to the task in the sense that if guides the type of methods that should be used to solve the task. Doing the job of identifying who is visible and speaking is somewhat different from doing the job *and* explaining why you made the decision in the end. I’d be happy to see the justification as a subtask rather as a part of the main task but currently the justification is used in the evaluation part. 

Proofs will dramatically speed up the a posteriori annotation process. Without them, we will most certainly not succeed in this task. This was the original motivation behind asking for the proof. Yet, we do believe this notion of proof is very interesting, scientifically speaking. 

> At least, there should be a contrast not considering the proof and an evaluation of the proof per se. 

We could propose several metrics based on the value of "alpha" parameter (e.g. evaluation of name discovery using alpha=0, evaluation of the proof using alpha=1). However, we still have to decide on the main metric to rank submissions. 

> I’m also not convinced that evaluating the AV diarization part is of interest as a subtask: It’s a fairly classical thing to do and I can see no interest of developing such a subtask within Mediaeval.

Agreed. We will remove this subtask. It makes the task much clearer without it.

> The dataset is not under free licence but is being made freely available to participants which is a good point. The concern is however sustainability. Can there be ways to guarantee that scientists in two or three years from now will be able to compare their brand new method with the Camomile state of the art? Because of the complexity of the task (and because of it’s multimodal nature), features and intermediate monomodal results will be provided: This is a very strong point without which the task would not be viable. There’s a need for a better description of what exactly participants will have access to so that people can make their decision as to participate or not knowingly.

The REPERE dataset is distributed by ELDA so we are confident about its sustainability.
Similary, the AGORA dataset AGORA is available from the MetaShare website. 
As far as the new INA corpus is concerned, based on our ongoing discussion with INA, we are confident that this will not be a problem either...

> As most of the data is in the French language, and because of the past experience of French teams within REPERE, I’m concerned that the task would become a French task. Organizers should be very pro-active in recruiting participants from other countries to make it a fully international venture. I suggest to consider the nationalities represented in the core participants when making the final decision regarding the Camomile task.

We will do our best to reach the widest audience as possible.

> One last comment on the French teams: It’s unclear what data French participants of REPERE have already seen. It must be made clear if any participant other than the organizers have seen the data previously.

Since we decided to switch to "test = INA + AGORA" and "dev = REPERE", this problem is now solved.

> You would like to have five participants who each submit five strong runs that are contrastive. This means that they can be compared to each other.    

We will do our best...

> You should eliminate the optional task. Experience has shown us that there is a danger that your participants do this one, and do not do the main task. 

Agreed. We will remove this optional task.