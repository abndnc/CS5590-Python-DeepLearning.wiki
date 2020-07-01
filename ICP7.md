1. Change the classifier in the given code to

a. SVM and see how accuracy changes

b. change the tfidfvectorizer to use bigram and see how the accuracy changes 

TfidfVectorizer(ngram_range=(1,2))

c. Set argument stop_words='english'and see how accuracy changes

Implementation: Originally we have Naive Bayes model with the accuracy score of 77%, which is pretty decent. After switching to SVM, the accuracy score improves to 89%. When we have bigram applied by changing  the tfidfvectorizer, the score reduces to 87%. Lastly, we set an argument stop_words='english' and the score increases to 90%.

<img src="https://imagehost.imageupload.net/2020/07/01/Screenshot-486.png" alt="Screenshot (486)" border="0">

<img src="https://imagehost.imageupload.net/2020/07/01/Screenshot-487.png" alt="Screenshot (487)" border="0">

<a href="https://www.imageupload.net/image/z9vFz"></a>

