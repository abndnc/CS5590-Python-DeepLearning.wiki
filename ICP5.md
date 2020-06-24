1. Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies.

Implementation: All the necessary libraries are imported for regression modeling. The data set is scatter plotted before and after the outliers are removed to see the difference. The result is that the there is only noise in the first graph.

<a href="https://ibb.co/6tFjWjz"><img src="https://i.ibb.co/QHMyKyL/Screenshot-388.png" alt="Screenshot-388" border="0"></a>

<a href="https://ibb.co/XJk7c1B"><img src="https://i.ibb.co/kc64Njn/Screenshot-389.png" alt="Screenshot-389" border="0"></a>

<a href="https://ibb.co/pJbnH77"><img src="https://i.ibb.co/LnYvTFF/Screenshot-390.png" alt="Screenshot-390" border="0"></a>

2. Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score.

https://umkc.box.com/s/ohp4ys6b1gv1qa8wxh7infnzw13vjeso

**You need to delete the null values in the data set

**You need to find the top 3 most correlated features to the target label(quality)

Implementation: All the necessary libraries are imported for regression modeling. The correlation chart is plotted to see the relationship between all of the elements. The three top most correlated features are alcohol, sulphates and citric acid. Then, the null value is removed and the data is split into training and testing set. The R^2 and RMSE are calculated in the end.

<a href="https://ibb.co/5KC5FKF"><img src="https://i.ibb.co/Drm7prp/Screenshot-392.png" alt="Screenshot-392" border="0"></a>

<a href="https://ibb.co/6FxcJq1"><img src="https://i.ibb.co/VTZ0pkQ/Screenshot-393.png" alt="Screenshot-393" border="0"></a>

<a href="https://ibb.co/GnGTGMm"><img src="https://i.ibb.co/8NGcGxk/Screenshot-394.png" alt="Screenshot-394" border="0"></a>

<a href="https://ibb.co/qR6SjY5"><img src="https://i.ibb.co/cNqB3hL/Screenshot-395.png" alt="Screenshot-395" border="0"></a>

<a href="https://ibb.co/m6HBY0t"><img src="https://i.ibb.co/86jBRb2/Screenshot-396.png" alt="Screenshot-396" border="0"></a>

