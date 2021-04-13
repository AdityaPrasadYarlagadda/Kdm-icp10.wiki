In this assignment, I have learned how to find accuracy and predicting the model by build building a deep learning model.

First I have imported all the required libraries

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img1.PNG)

As per below, I have imported text using wget and used pandas library to read data

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img2.PNG)

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img3.PNG)

Dropped off not required columns

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img4.PNG)

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img5.PNG)

Displayed data in bar graph

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img6.PNG)

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img7.PNG)

We have replaced the data for neutral and negative and added some more rows.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img8.PNG)

Text Processing has been applied to the data and has removed stop words, punctuations.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img9.PNG)

Applying One hot encoding on negative, neutral, and positive

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img10.PNG)

Applying train test set

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img11.PNG)

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img12.PNG)

Building a deep learning model and adding different layers dense and dropout

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img13.PNG)

Predicting a model and finding accuracy.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/img16.PNG)

As Per the assignment, I have changed hyper parameters and observed below changes.

a. Changing train data and test data

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/a.PNG)

By changing it, I have observed when test data is less than than the original the accuracy is more.

b. Changing the number of layers.

I have added one layer and removed one layer from original layer and found below observations.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/b.PNG)

c. Changing the dropout ratio 

I have changed dropout ratio from original ratio 0.5 and found below observations.

In this when the dropout ratio is less the accuracy is more than the original.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/c.PNG)

d. Reduce the sampling of negative and neutral tweets

I have reduced the data in negative and neutral and found below observations. In this when we reduce the samplings of negative and neutral the accuracy got reduced than the original.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/d.PNG)

e. Changing the batch size.

I have changed batch size and found below observations.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/blob/main/Documents/e.PNG)

[Google colab](https://colab.research.google.com/drive/1WsU5mA-jv0yfADHnF1RYDFTMz_ov6JEV#scrollTo=T2y782SWeJGt)

[Github](https://github.com/AdityaPrasadYarlagadda/Kdm-icp10/)

[Youtube](https://youtu.be/0TmyaOiVsVs)