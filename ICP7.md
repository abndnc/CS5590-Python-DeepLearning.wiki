1. Change the classifier in the given code to

a. SVM and see how accuracy changes

b. change the tfidfvectorizer to use bigram and see how the accuracy changes 

TfidfVectorizer(ngram_range=(1,2))

c. Set argument stop_words='english'and see how accuracy changes

Implementation: Originally we have Naive Bayes model with the accuracy score of 77%, which is pretty decent. After switching to SVM, the accuracy score improves to 89%. When we have bigram applied by changing  the tfidfvectorizer, the score reduces to 87%. Lastly, we set an argument stop_words='english' and the score increases to 90%.

<img src="https://imagehost.imageupload.net/2020/07/01/Screenshot-486.png" alt="Screenshot (486)" border="0">

<img src="https://imagehost.imageupload.net/2020/07/01/Screenshot-487.png" alt="Screenshot (487)" border="0">

<a href="https://ibb.co/FBRtnfC"><img src="https://i.ibb.co/SKFpJ1G/Screenshot-488.png" alt="Screenshot-488" border="0"></a>

2. Extract the following web URL text using BeautifulSoup 

https://en.wikipedia.org/wiki/Google

3. Save it in input.txt

4. Apply the following on the “input.txt”and show output:

a. Tokenization

b. POS

c. Stemming

d. Lemmatization 

e. Trigram

f. Named Entity Recognition

Implementation: Firstly, all the dependencies are downloaded to the machine. Then, the page is parsed by using BeautifulSoup and its urls are stored in input text. Then, tokenization, pos, steamming, lemmatization, trigram and named entity recognition are applied to the input text and the result is printed out in the terminal.

<a href="https://ibb.co/0Yxfsc5"><img src="https://i.ibb.co/2cTjZyJ/Screenshot-489.png" alt="Screenshot-489" border="0"></a>

<a href="https://ibb.co/TWFrrjF"><img src="https://i.ibb.co/3RLkk6L/Screenshot-490.png" alt="Screenshot-490" border="0"></a>

<a href="https://ibb.co/chgLRzJ"><img src="https://i.ibb.co/fd1vZmM/Screenshot-491.png" alt="Screenshot-491" border="0"></a>