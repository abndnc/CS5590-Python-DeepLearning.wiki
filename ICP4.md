1. Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?

The correlation between 'survived' and 'sex' is around 54%, which is a significant number. We can conclude that we should keep the feature because there is a strong relationship between 'survived' and 'sex'.

<a href="https://ibb.co/tMkww5k"><img src="https://i.ibb.co/1fhYYxh/ICP4-1.png" alt="ICP4-1" border="0"></a>

2. Implement Naïve Bayes method using scikit-learn library

Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kdUse train_test_splitto create training and testing part

Evaluate the model on testing partusing score and classification_report(y_true, y_pred)

Implementation: Firstly, all the necessary data were imported. Then, we can import the data set and split it into training and testing set. Training set gets 80% of the data and the rest is for testing set. Since the data set is relatively small (around 200), 80% is reasonable for the model to observe enough data and optimize its parameters. Then, the model is trained and we can predict the test result. Lastly, we get the Naive Bayes accuracy which is 53.49% along with classification report.

<a href="https://ibb.co/FXKDTP0"><img src="https://i.ibb.co/vhHjntQ/ICP4-2-1.png" alt="ICP4-2-1" border="0"></a>

<a href="https://ibb.co/nBF8SfH"><img src="https://i.ibb.co/tz9P5c7/ICP4-2-2.png" alt="ICP4-2-2" border="0"></a>