1.In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

2.Add embedding layer to the model, did you experience any improvement?

3.Apply the code on 20_newsgroup data set we worked in the previous classes

**Bonus question

1.Plot the loss and accuracy using history object

2.Predict over one sample of data and check what will be the prediction for that

Implementation:

1. The tasks that need to be done to fix the errors are importing pad_sequences, assigning a correct value to input_dim and change activation from 'sigmoid' to 'softmax' for multi-class classification instead of binary one from 'sigmoid'. Also, accuracy and lost score are also plotted. One instance is used for prediction evaluating.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-1%20(1).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-1%20(2).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-1%20(3).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP3/pictures/ICP3-1%20(4).png)