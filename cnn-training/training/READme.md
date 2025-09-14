# ASSIGNMENT 2
## Part A Training CNN from scratch
In this assignment we created and build a CNN model. This model will contain 5 convolution layers.

After this rectified Linear Activation Unit is used, which is then followed by a max pooling layer.

## Libraries and Packages
1. Keras and Tensorflow is used to build the CNN model.
2. Numpy is an helpful package used for some mathematical calculations including arrays, that make the CNN model look complete.
3. For handling images, we use tensorflow
4. For plotting, the best known libraries matplotlib and mpl_toolkits is used.
5. Last but not least, the sweep configuration from wandb helped to find out the best configuration and also helped us in making useful insights and observations in making us a conclusion, which indeed helped to make the final report successful.

## Installations
All the installations that are required for this assignment will be found in the initial 2 to 3 cells in the python notebook file.

## Coding style
Neat and elegant coding style is followed. It gives a good clarity for the readers.
The code is flexible such that the number of filters, size of filters and activation function in each layer can be changed. We can also be able to change the number of neurons in the dense layer.

## Understanding the files and python notebooks
To train a model open main.ipynb run cell by cell.
The parameters in build are listed below in a detail. Have a look at this before starting to read the codes.
arg1 : input_shape : THis gives the size of the input image. For e.g. (500,500,7)
arg2 : numberoffilters : The number of filters per layer is defined here.
arg3 : size_filters : Width and height of each layer is contained here and this size will be fixed.
arg4 : activation : This is a function that accepts a string as input. The type of activation function is mentioned here. By default the activation function is set to ReLU.
arg5 : batchnormalize : It is used to perform batch normalization. If this is set to trur, the build() function will perform batch normalization, otherwise, it wont perform batch normalization.
arg6 : dropout_rate : The dropout rate will decide how much of the neurons in the architecture will be dropped during each epoch.
arg7 : neurons : This denotes the number of neurons in the architecture. It is set to 1024 by default.

The input in any convolution layer is initialized using he normal initialisation.

## How to change number of filters, size of filters and activation function?
This is taken care by means of sweep configuration. To understand this in more detail, debug the code.

## How is the model evaluated ?
We randomly take an image from the test dataset and make it a 400 * 400 pixel or (400, 400) dimension image irrespective of the size of the image. We take the best model and evaluate the accuracy using model.evaluate() funciton. For detailed information, read and debug the code. 

## References
1. Youtube playlist of Associate Proffessor Mitesh Khapra, Indian Institute of Technology, Madras - https://www.youtube.com/watch?v=aPfkYu_qiF4&list=PLEAYkSg4uSQ1r-2XrJ_GBzzS6I-f8yfRU
2. Hackernoon blog on CNN by @NKumar - https://hackernoon.com/-understanding-convolution-neural-networks-cnn-the-eli5-way-photo-by-efe-kurnaz-on-unsplash-u-pa1i327j
3. Blog on dropout for regularizing -  https://machinelearningmastery.com/dropout-for-regularizing-deep-neural-networks/
4. Additional knowledge on basics of CNN - https://datascience.stackexchange.com/questions/64022/
5. Guided Backpropogation - https://medium.com/@chinesh4/generalized-way-of-interpreting-cnns-a7d1b0178709


