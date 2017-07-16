Objective: The objective of this lab assignment is to Create a simple question answering system as an extension of the dataset and tasks done in (1).Continuation from Tutorial 3. a.Use OpenIE for triplet extraction b.Use ConceptNet to enhance the semantic meaning ofentitiesc.Use WordNet and LDA to enhance the answers and reformulate or group questionsQuestion Answering system should be able to enrich the questions and answers based OpenIE, WordNet and LDA approaches. Use the diagram to guide you.

1. In class Question:

Write a simple spark program to read a dataset and do the following tasks

* a.Extract Triplets using OpenIE
* b.Extract Semantic Meaning using ConceptNet
* c.Extract Synonyms using WordNet
* d.Group the Data into LDA in below given pipeline and compare results
i.Data=>LDA
ii.Data=> NLP =>LDA
iii.Data=>NLP=>StopWord=>LDA
iv.Data=>NLP=>StopWord=>TFIDF=>LDA

Report your insights on each of the task.
a.Extract Triplets using OpenIE The following is the output of triplets extracted after using OpenIE.
![](https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%204/Documentation/openieprog.PNG)
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%204/Documentation/openieop.PNG

b.Extract Semantic Meaning using ConceptNet The following is the spark program and related output after running ConceptIE.
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%204/Documentation/concept1.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%204/Documentation/concept2.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%204/Documentation/Conceptop1.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%204/Documentation/Conceptop2.PNG

c.Extract Synonyms using WordNet The following is the spark program and corresponding synonyms output using WordNet.