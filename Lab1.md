It  is  important  that  credit  card  companies  are  able  to  recognize  fraudulent  credit  card transactions so that customers are not charged for items that they did not purchase. The link here is a dataset for fraud detection Link.

Description of the dataset

1)Time: Number of seconds elapsed between this transaction and the first transaction in the data set

2)V1-V28: Result  of  a  PCA  Dimensionality  reduction  to  protect  user  identities  and sensitive features

a)Apply Any classification of your choice (KNN, Naïve Bayes, SVM, Random Forest, ...) and report the performance

b)Visualize the number of samples per class (This is a binary classification, 0: Non-Fraud and 1: Fraud) and report your observation

c)This data set is unbalanced meaning we don’t have equal number of samples per class. Consequently, we need specific techniques when dealing with unbalanced data set. Please study one of the techniques or challenges we face while working on unbalanced dataset and discuss it shortly.

Implementation: The first thing we needed to do was to analysis our data set.

<img src="https://img.imageupload.net/2020/07/06/Screenshot-546.png" alt="Screenshot (546)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-547.png" alt="Screenshot (547)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-548.png" alt="Screenshot (548)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-549.png" alt="Screenshot (549)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-550.png" alt="Screenshot (550)" border="0">

It was is a very big data set and there was a massive imbalance between two kind of data in this set. The correlation matrix indicated that there was barely any connection between V features but all of them were more or less related to "amount" and "time" features. Hence, all of them were kept to train the model. Random Forest Classifier was used. Despite that the result had very high accuracy and precision score (> 96%), the rest were not that great due to imbalance data that the minor group doesn't get classified correctly.

<img src="https://img.imageupload.net/2020/07/06/Screenshot-551.png" alt="Screenshot (551)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-552.png" alt="Screenshot (552)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-553.png" alt="Screenshot (553)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-554.png" alt="Screenshot (554)" border="0">

To deal with the imbalance issue, resampling was appropriate method for this case since there is so much data and it caused slow run time and excessive storage that being used. By randomly remove the data in major group and combine them with the minor one, we had a better data set to train the model. It turned out that the result is much improved with all of the scored got balanced as well.

<img src="https://img.imageupload.net/2020/07/06/Screenshot-555.png" alt="Screenshot (555)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-556.png" alt="Screenshot (556)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-557.png" alt="Screenshot (557)" border="0">

<img src="https://img.imageupload.net/2020/07/06/Screenshot-558.png" alt="Screenshot (558)" border="0">