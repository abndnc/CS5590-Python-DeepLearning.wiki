1. Add one more hidden layer to autoencoder

2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

3. Repeat the question 2 on the denoisening autoencoder

4. plot loss and accuracy using the history object

Implementation:

Each hidden layer was added before encoded representation of the input and lossy reconstruction of the input. The model needed to be compiled before training and testing session occurred.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/1.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/2.png)

After running the model, one tested picture was picked to visualize the reconstruction by using Matplotlib.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/3.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/4.png)

Loss and accuracy were also plotted by using history object.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/5.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/6.png)

The progress was repeated on the denoisening autoencoder. The tested picture after reconstruction somehow was blurrier than the previous one with the noise. The different result was well indicated when plotting the loss and accuracy.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/7.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/8.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/9.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/10.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP6/pictures/11.png)