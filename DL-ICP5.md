1.Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

2.Apply GridSearchCV on the source code provided in the class

3.Apply the code on spam data set available in the source code (text classification on the spam.csv data set)

Implementation: After running the original code, the model was saved and used to predict the particular text. It predicted correctly that the text was classified as positive.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP5/pictures/ICP5-1.png)

GridSearchCV was applied after the model executed the original code. By giving two options of the number of the epochs, the model provided the best option which was using two epochs with the best score of 68%.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP5/pictures/ICP5-2.png)

Before apply spam data set to the model, the data needed to be modified due to its different type. Same progress was used to train the data but with 5 epochs instead to get overall better score. When GridSearchCV was applied, two options were given and the model provided the best option which was using two epochs with the best score of 98%.

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP5/pictures/ICP5-3.png)

![](https://github.com/abndnc/CS5590-Python-DeepLearning/blob/master/DL-ICP5/pictures/ICP5-4.png)

