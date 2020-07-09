1.using the history object in the source code, plot the loss and accuracy for both training data and validation data.

2.plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data

3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

4.Run the same code without scaling the images, how the accuracy changes?

Original score: loss - 0.1236 | accuracy - 0.9846

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP2/pictures/part1%20(1).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP2/pictures/part1%20(2).png)

The model predicted correctly

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP2/pictures/part2.png)

One more additional layer was added with the activation to tanh: loss - 0.1144 (decreased) | accuracy - 0.9814 (decreased) -> The number changed but not very significant.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP2/pictures/part3%20(1).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP2/pictures/part3%20(2).png)

Without scaling: loss - 0.5048 (increased) | accuracy - 0.9765 (decreased) -> Overall the model performed worse without scaling.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP2/pictures/part4%20(1).png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP2/pictures/part4%20(2).png)