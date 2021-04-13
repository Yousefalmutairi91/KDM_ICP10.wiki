Welcome to the KDM_ICP10 wiki!

## a. Description about the ICP
This ICP is about analyzing a given dataset using the Deep Learning technique such as neural network which we use it to perform this ICP and to build a deep learning model.

## b. Objective 

The object of this project is to work on the Deep Learning model (which has been given by the instructor) and doing some changes to the hyperparameters and compare the result with the original model.


## c. Design/ implementation (include screenshots with explanations)

First of all to ensure the model will work well with no delay, I changed the runtime type to GPU.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/0.png)


Here is the list of libraries that I've imported as well as the data that we used(got it via github).
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/1.png)

Read CSV Data and Drop unnecessary columns
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/2.png)

Build the Polarity Rating by dividing the text to 3 classes: Positive, Neutral and Negative and visualize it.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/3.png)

After we counted the Polarity Rating, I start work on the Data Preprocessing which I have take only 5000 of positive feedback.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/4.png)


![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/5.png)

## d. Video link

[Video link](https://drive.google.com/file/d/1IYlyOGRzC5_KXbAuK7hGpPwse3cf7fL6/view?usp=sharing)


## e. Conclusion

_**i. What you have learned from the ICP?**_
I learned how to extract the text by using the textacy library, and how to use the English dictionary to find out the Hyponym, Hypernym, Meronym, Holonym, Entailment by using the WordNet.


_**ii. What challenges you have faced?**_
I spent a too long time finding a library that I can use for Triplet Extraction!
