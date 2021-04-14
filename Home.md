Welcome to the KDM_ICP10 wiki!

## a. Description about the ICP
This ICP is about analyzing a given dataset using the Deep Learning technique such as neural network which we use to perform this ICP and to build a deep learning model.

## b. Objective 

The object of this project is to work on the Deep Learning model (which has been given by the instructor) and doing some changes to the hyperparameters and compare the result with the original model.


## c. Design/ implementation (include screenshots with explanations)

First of all, to ensure the model will work well with no delay, I changed the runtime type to GPU.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/0.png)


Here is the list of libraries that I've imported as well as the data that we used(got it via Github).
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/1.png)

Read CSV Data and Drop unnecessary columns.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/2.png)

Build the Polarity Rating by dividing the text into 3 classes: Positive, Neutral, and Negative. the rating is between 1-5.
 Thenn visualize it.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/3.png)

After counting the Polarity Rating, I start work on the Data Preprocessing which I have taken only 5000 of positive feedback.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/4.png)

I reduced the sampling of negative and neutral tweets to 5000 and removed the stopword from the text.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/5.png)

Here is to visualize the text review with the Polarity Rating and apply the one-hot encoding function to show the text classes in a numerical way. 1 = represent the class of text which here shows that all the text is positive. In addition, I've split the data to test = 15 and training = 85.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/6.png)

Apply vectorization and Apply frequency, inverse document frequency.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/7.png)

I built 4 models with different layers. I have added one more model and changed the dropout ratio to 0.8 in order to compare it with the original model's result.
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/8.png)

Evaluation of Model & Prediction:
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/9.png)


In this screenshot, I have amended the value of some hyperparameters in order to compare the Test accuracy result with the original model. 
![](https://github.com/Yousefalmutairi91/KDM_ICP10/blob/main/Screenshots/10.PNG)

Note: here is the result when I dropped one more layer(2 layers)= 0.9163888692855835 _(I forgot to add the Test accuracy result on the table above.)_

## d. [Video link](https://drive.google.com/file/d/1H918UDGfWPA2foeiP-wyqnJLC-IkZrj7/view?usp=sharing)


## e. Conclusion
I have successfully implemented the ICP10! I learned how to analyze a given dataset using the Deep Learning technique such as neural network which we use to perform this ICP and to build a deep learning model.
