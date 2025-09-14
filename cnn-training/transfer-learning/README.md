# Assignment 2
## Part B : Fine tuning a pre trained model

In the part A, we have developed an CNN model from the scratch. But in Part B we are not going to repeat the same. Here, we are going to tune the model that is already is developed.

There are many widely used image recognition models that are already available. Some of them are inception-v3, InceptionResNet-v2, ResNet-V2, Xception and so on. There are pre trained of the ImageNet Dataset.We are going to choose one of them and going to fine tune them using naturalist dataset.

## Libraries used
1. Keras and tensorflow are used for the pretrained model
2. numpy is used for array calculations and to convert it to the suitable form that can be used by keras and tensorflow
3. Keras is supported by wandb callback feature. It is also used to log the metrics and loss vlaues are tracked in the model.fit

## Installations
All the installations that are required for this assignment will be found in the initial 2 to 3 cells in the python notebook file.

## References

1. Youtube playlist of Associate Proffessor Mitesh Khapra, Indian Institute of Technology, Madras - https://www.youtube.com/watch?v=aPfkYu_qiF4&list=PLEAYkSg4uSQ1r-2XrJ_GBzzS6I-f8yfRU
2.  The wandb report that is submitted by us is a editted cloned copy of Associate Proffessor Mitesh Khapra, Indian Institute of Technology, Madras
3.  Conference paper -- Imagenet classification with deep convolutional neural networks--https://www.researchgate.net/publication/319770183_Imagenet_classification_with_deep_convolutional_neural_networks
4.  Pre-training vs Fine tuning -- https://stackoverflow.com/questions/68461204/continual-pre-training-vs-fine-tuning-a-language-model-with-mlm
5.  Training in Keras --https://stackoverflow.com/questions/52031587/how-can-i-make-a-trainable-parameter-in-keras
