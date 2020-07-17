1. Follow the instruction below and then report how the performance changed.(apply all at once)

Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.Dropout layer at 20%.

Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.

Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

Dropout layer at 20%.

Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.

Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.

Dropout layer at 20%.

Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.

Flatten layer.

Dropout layer at 20%.

Fully connected layer with 1024 units and a rectifier activation function.

Dropout layerat 20%.

Fully connected layer with 512units and a rectifier activation function.

Dropoutlayer at 20%.

Fully connected output layer with 10 units and a Softmax activation function

Did the performance change?

2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

3.Visualize Loss and Accuracy using the history object

Bonus Question

Program the question 2 using the saved model (.h5 model)

Implementation:

With original code, the prediction accuracy was 70.09%. 

loss: 0.2460 - accuracy: 0.9140 - val_loss: 1.0686 - val_accuracy: 0.7009

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/originalLayers.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/originalScore.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/originalAccuracy.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/originalLoss.png)

After adding additional layers, the prediction accuracy improved to 78.62%.

loss: 0.3825 - accuracy: 0.8632 - val_loss: 0.6358 - val_accuracy: 0.7862

We see that the accuracy decreases and loss increases during the training phase in this model due to the extra layers. But in testing phase, the model has better accuracy and loss score than the previous one. This indicates that the model performs better when we add extra layers to it.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/addedLayers.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/addedScore.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/addedAccuracy.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/addedLoss.png)

Lastly, the model predicted first four pictures of the image data set. I guessed three pictures right which was expected as an accuracy of 78%.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP4/pictures/evaluatePrediction.png)