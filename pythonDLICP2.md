1.using the history object in the source code, plot the loss and accuracy for both training data and validation data.

->here we are loading dataset from mnist.load_data().converted image into single feature.then converted data to float and scale values between 0 and 1.later changed the values into integers using one hot encoding.after this, we created network by adding dense layers and one output layer using relu activation.then before traing the data ,we need to compile it in deep learning.in this task, we need to take keys from history object ,and plot accuracy for train and test,and same thing for loss

![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/1.JPG)

->in the below screenshot,we can see the plot for accuracy and loss

![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/1.1.JPG)


![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/1.2.JPG)

in the below screenshot, we can see the loss and accuracy


![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/1.3.JPG)

2.plot one of the images in the test data, and then do inferencing to check what isthe prediction of the model on that single image in the test data

->here we have plotted the first image from test data, and passed that image to model.predict_class, and checked the predicted value that we got same or not


![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/2.JPG)

->here we plotted the image that we are gonna pass

![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/2.1.JPG)

->in the below screenshot ,we got the predicted value as 7

![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/2.2.JPG)

3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens
->here we changed activation to tanh and sigmoid, and also added hidden layers ,and checked for accuracy and loss

![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/3.JPG)

->in the below screenshot,we can see the accuracy and loss

![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/3.1.JPG)


4.Run the same code without scaling the images, how the accuracy changes?

->here we passed the above code just by not scaling the images

![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/4.JPG)

->in the below screenshot, we can see the output

![](https://github.com/SumanthMedavarapu/pythonDLlesson2/blob/master/output/4.1.JPG)
