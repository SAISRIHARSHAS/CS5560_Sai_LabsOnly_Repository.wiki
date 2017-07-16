Objective: The objective of this lab is to enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1) using our own data and yahoo question answering dataset and report the results and also to enrich the question answering system using machine learning approaches (clustering and classification).

1.In Class Question

Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.

Dataset:Your own dataset:
![](https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/owndata.PNG)
Conduct and compare K-Means vs LDA: When conducted K-Means and LDA on a dataset we can observe that the training time taken is way less in the case of K-means than in LDA. But when pre-processing time is taken into consideration LDA pre-processes faster than the K-Means.
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/kmean1.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/ldacomp.PNG

Conduct and compare Different Feature Vectors:
1) FV1: Data => NLP => TF==> Feature Vector
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/lemma1.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/idf.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/rf1.PNG

2) FV2: Data => NLP => TFIDF => Feature Vector
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/lemma1.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/idf.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/tf.PNG
https://github.com/SAISRIHARSHAS/CS5560_Sai_LabsOnly_Repository/blob/master/Lab%20-%205/Documentation/rf1.PNG

3) FV3: Data => TFIDF => Feature Vector