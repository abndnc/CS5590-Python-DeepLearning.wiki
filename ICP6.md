1.Apply K means clustering in this data set provided below:

https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy

Remove any null values by the mean. Use the elbow method to find a good number of clusters with the KMeans algorithm

2.Calculate the silhouette score for the above clustering

3.Try feature scaling to see if it will improve the Silhouette score

4.Apply PCA on the same dataset.

Data Description can be found in https://umkc.box.com/s/okcxw829g3m5efkljbtwpoft23bmvvnw

*** Bonuspoints

1.Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?

You can try different variation like PCA+KMEANS , SCALING+PCA+KMEANS. 

2.Visualize the clustering of first bonus question

Implementation: After getting all the libraries imported and reading the data set, I checked the "TENURE" element and looked for NULL value. There were two ways to handle the NULL value, which is replacing them with placeholder value or dropping them. I chose the dropping option and divided the data into x and y where x was "BALANCE" and y was "TENURE". Elbow method was used and visualized to look for the best number of clusters. After k=3, the value was slowly reduced so I chose k=3 for clusters.

<a href="https://ibb.co/ftf7ZZz"><img src="https://i.ibb.co/MprLKKx/Screenshot-440.png" alt="Screenshot-440" border="0"></a>

<a href="https://ibb.co/fQ49bx7"><img src="https://i.ibb.co/yVWpDQJ/Screenshot-441.png" alt="Screenshot-441" border="0"></a>

<a href="https://ibb.co/HPHpNKX"><img src="https://i.ibb.co/T0gqKwr/Screenshot-444.png" alt="Screenshot-444" border="0"></a>

Then, Silhouette score for 3 clusters was calculated. Scaling feature was also applied to see if it could improve the score. PCA was applied to the data set and kmean algorithm was also added with k = 4 according to the graph. The result was slightly better.

<a href="https://ibb.co/HzKJGzf"><img src="https://i.ibb.co/1q0SRqt/Screenshot-442.png" alt="Screenshot-442" border="0"></a>

<a href="https://ibb.co/xs9cxQh"><img src="https://i.ibb.co/ZJ4wqCd/Screenshot-443.png" alt="Screenshot-443" border="0"></a>

<a href="https://ibb.co/f4cLB39"><img src="https://i.ibb.co/5B7wtQk/Screenshot-447.png" alt="Screenshot-447" border="0"></a>

<a href="https://ibb.co/zZ52dyL"><img src="https://i.ibb.co/PgYWk7b/Screenshot-448.png" alt="Screenshot-448" border="0"></a>

