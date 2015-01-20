The action we need from you are the following:
   - Look at the feedback (i.e., the review below).
   - Look at your task on the survey: https://www.surveymonkey.net/create/survey/preview?sm=xK8scxqYqag2WaRMF5wZswrWFelgph5SnaWPkEkhr1YhEv_2FkZsz67vk_2Fxfb3RkJe
   - More survey questions? Tell us if on the basis of the feedback you would like to add more questions to the survey.

       -> See 4. below

   - Survey edits? Let us know if there is something about the editing of the proposal into the task abstract that you do not agree with. (There are some specific questions for your below.)

       -> INA will provide us more data than we expected (around 100 hours of broadcast news), therefore we plan to only used the REPERE corpus as developpement set (50 hours). The test set will be composed of the corpus from INA and the catalan corpus. For the turkish datas we are not sure to be able to provide all the basique components (especially for speech transcription and named entities detection). As the size of the development set is no longer a problem therefore can you delete the question "Keeping in mind that algorithms may not use pre-trained biometric models, what should be the size of the development set for parameter tuning?". 

       -> Finally, we are sure to focus queries on person of interest, journalist and anchor are therefore not our targets. Can you delete this question: "What do you think of NOT annotating recurring TV anchors and journalists? (Again, keeping in mind that it is probably not feasible to annotate all of the data.)".

       -> Can you replace this question 
           "Is your participation affected by the languages included in the training data? Recall from above, these are French, Catalan and possibly Turkish. If you have an opinion, please comment." by 
           "Is your participation affected by the languages included in the training data? Recall from above, these are French, Catalan (the speech transcription, text written on the screen and named entities detection are provided). If you have an opinion, please comment.".

   - Task blurb OK? Check out your task blurb at: https://titanpad.com/mediaeval2015 and make any edits you would like directly there.

       -> We propose a little modification to integrate the INA dataset: 
           "Given raw TV broadcasts, each shot must be automatically tagged with the name(s) of people who can be both seen as well as heard in the shot. The list of people is not known a priori and their names must be discovered in an unsupervised way from provided text overlay or speech transcripts. The task will be evaluated on a new french corpus provided by INA and on a Catalan corpus (AGORA), using standard information retrieval metrics based on a posteriori collaborative annotation of the corpus.".


Please answer these specific questions about the survey (these are from Martha):

   1. I edited your description a bit to make is more understandable for the average survey participant (the participants have a wide variety of backgrounds.) Please check my reformulations.

       -> We also have some modifications to propose : 
           * We first try to say that data from sub-process are provided to the participants.  
           * As we have the confirmation that data from INA are available, we also change the description of the data set.
           * We also propose to add a little part on the proof.

       The new description: 
           Given a collection of TV broadcasts pre-segmented into shots, with mono-modal components provided (speaker diarization, face detection and tracking, speech transcription, Video OCR, ...). Participants are asked to provide, for each shot, the list of names of persons speaking AND appearing at the same time. The main novelty of the task is that the list of persons is not provided a priori, and person models (neither voice nor face) may not be trained on external data. The only way to identify a person is by finding their name in the audio (e.g., using speech transcription) or visual (e.g., using optical character recognition) streams and associating them to the correct person making the task completely unsupervised. 

           The task data will include the original REPERE corpus set (50 hours annotated, 137 hours of raw videos) as development set. The test set is composed of 100 hours of French-langage news TV and 43 hours of various Catalan-language TV shows (the AGORA corpus).

           The task will be evaluated using standard information retrieval metrics based on a posteriori collaborative annotation of the corpus. To help the manual annotations (as an annotator of an archivist needs help) we ask to participant to provided a proof of the identity for each person found. The proof can be an image from a video of the corpus and the name of the corresponding person.

   2. I added a question on the size of your training set. This will give you an idea if people have computational limitations. If participants later comment that it was too large or too small, it is better to have the peace of mind that you already asked about this point on the survey. Please check it out.

       -> Ok for us

   3. This question is difficult to understand:

       “Would you be interested in submitting contrastive runs using supervised person identification algorithms?”

       The task description says that it does not admit the use of biometric models (which sound like they are models that are supervised, ie., trained on additional external data). Then it goes on to ask if supervised algorithms should be used. Do you mean: “Do you agree with the decision not to admit the use of models trained on external data, or should such a condition be admitted for contrastive purposes?”

       I tried to make this more understandable to the survey respondents. Please check it out, and let me know which formulations you would like changed.

       -> ok for your formulation 

   4. There should be a question on the survey about the proof. This is an interesting concept, and it would be good to get feedback from the survey participants to ensure that they understand it.

       -> Can you add this question with a free response field:
           "We ask participants to provide a proof (a face image with an associated name). Is this proof will influence your algorithms?"



Review of Task Proposal:

   Multimodal Person Discovery in TV Broadcast

   The task follows up on the REPERE challenge held in France over the past few years. The organizing team was participating in REPERE and hence have sufficient experience in leading the organization of the benchmark.

   The task is Mediaeval compatible, mostly because of its multimodal aspect (ASR, OCR, NLP, image processing). The social aspect is limited as of now. If the task goes on after 2015, it might be worth considering the use of social data in addition to broadcast material. There are obvious use cases behind the task but they’re mostly on the professional side (typically, asset management companies and archivists) because the material must be broadcasted material for the task to make sense. The general public usually don’t have direct access to such data but rather access via media diffusion sites. Hence, the task certainly addresses the needs of some business companies but it’s not so sure if customer’s needs are addressed (the human aspect of Mediaeval).

       -> We will put it in our TODO list for the next year.

   I believe the main task is now easy to understand. The hardest part to apprehend is the probably the proof part. While providing a “proof” to explain why the decision was taken by the system is interesting from a diagnostic point of view, I can’t see the interest of it from an application point of view. It also seems to me that it adds a strong bias to the task in the sense that if guides the type of methods that should be used to solve the task. Doing the job of identifying who is visible and speaking is somewhat different from doing the job *and* explaining why you made the decision in the end. I’d be happy to see the justification as a subtask rather as a part of the main task but currently the justification is used in the evaluation part. At least, there should be a contrast not considering the proof and an evaluation of the proof per se. I’m also not convinced that evaluating the AV diarization part is of interest as a subtask: It’s a fairly classical thing to do and I can see no interest of developing such a subtask within Mediaeval.

       -> We think proofs can help annotators to be faster to check if automatic annotations are good or to be corrected. 
       -> In the metric proposed, alpha is the parameter to evaluated only the segment return (alpha=0), only the proof (alpha=1) or both (alpha=[0,1]).

   The dataset is not under free licence but is being made freely available to participants which is a good point. The concern is however sustainability. Can there be ways to guarantee that scientists in two or three years from now will be able to compare their brand new method with the Camomile state of the art? Because of the complexity of the task (and because of it’s multimodal nature), features and intermediate monomodal results will be provided: This is a very strong point without which the task would not be viable. There’s a need for a better description of what exactly participants will have access to so that people can make their decision as to participate or not knowingly.

       -> The REPERE data set is available on the ELDA website
       -> The Catalan data set AGORA is available on the metashare website 
       -> The new INA corpus will be available ...

   As most of the data is in the French language, and because of the past experience of French teams within REPERE, I’m concerned that the task would become a French task. Organizers should be very pro-active in recruiting participants from other countries to make it a fully international venture. I suggest to consider the nationalities represented in the core participants when making the final decision regarding the Camomile task.

       -> We will do our best to have the most varied participants for this task.

   One last comment on the French teams: It’s unclear what data French participants of REPERE have already seen. It must be made clear if any participant other than the organizers have seen the data previously.

       -> As the test set is the new INA corpus and the catalan corpus the participants of the REPERE challenge have not seen these data before.

   You would like to have five participants who each submit five strong runs that are contrastive. This means that they can be compared to each other.    

       -> We will do our best to have the most interesting and varied run as possible.

   You should eliminate the optional task. Experience has shown us that there is a danger that your participants do this one, and do not do the main task. 

       -> We are agree to delete the optional task