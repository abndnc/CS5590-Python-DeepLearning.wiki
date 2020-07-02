1.Use the use case in the class:

a.Add more Dense layers to the existing code and check how the accuracy changes.

Implementation: Originally, the accuracy score was 68%. After adding one more layer that has 10 neurons, the score improved to 70% which is an improvement.

<img src="https://img.imageupload.net/2020/07/02/Screenshot-537.png" alt="Screenshot (537)" border="0">

<img src="https://img.imageupload.net/2020/07/02/Screenshot-523.png" alt="Screenshot (523)" border="0">

<img src="https://img.imageupload.net/2020/07/02/Screenshot-538.png" alt="Screenshot (538)" border="0">

2.Change the data source to Breast Cancer data set * available in the source folder and make required changes

3.Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).

from sklearn.preprocessing import StandardScaler

sc =StandardScaler()

Implementation: Since almost all of the data involved to integer, the value in diagnose column needed to be modified from a single letter to binary value 0 and 1. Then, we could feed the data to the model and got an accuracy of 90%

<img src="https://img.imageupload.net/2020/07/02/Screenshot-525.png" alt="Screenshot (525)" border="0">

<img src="https://img.imageupload.net/2020/07/02/Screenshot-526.png" alt="Screenshot (526)" border="0">

After scaling the data, the accuracy increased to 96% which is a great improvement.

<img src="https://img.imageupload.net/2020/07/02/Screenshot-527.png" alt="Screenshot (527)" border="0">

<img src="https://img.imageupload.net/2020/07/02/Screenshot-528.png" alt="Screenshot (528)" border="0">
