1.In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

2.Add embedding layer to the model, did you experience any improvement?

3.Apply the code on 20_newsgroup data set we worked in the previous classes

**Bonus question

1.Plot the loss and accuracy using history object

2.Predict over one sample of data and check what will be the prediction for that

Implementation:

1. The tasks that need to be done to fix the errors were importing pad_sequences, assigning a correct value to input_dim and change activation from 'sigmoid' to 'softmax' for multi-class classification instead of binary one from 'sigmoid'. Also, accuracy and lost score were also plotted. One instance was used for prediction evaluating.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-1%20(1).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-1%20(2).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-1%20(3).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-1%20(4).png)

2. After adding embedding layer, the runtime increased greatly. Accuracy and lost did not improve over the number of epochs as great as the previous model(very slow in fact).

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-2%20(1).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-2%20(2).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-2%20(3).png)

3. Same model and process as the first model but for 20newsgroups data set instead. The result was quite positive as the first model.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-3%20(1).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-3%20(2).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-3%20(3).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-3%20(4).png)