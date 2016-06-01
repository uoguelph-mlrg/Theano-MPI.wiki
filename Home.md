Welcome to the Theano-MPI wiki!

Referencing the [BVLC caffe model zoo](https://github.com/BVLC/caffe/wiki/Model-Zoo), several models, including AlexNet, GoogLeNet, VGGNet-16layer, VGGNet-11layer and a customized MLP, are currently implemented in the framework. If you want to use the framework to accelerate you own model, follow the steps below.

1. Change the value of key `model` to `customized` in the /run/config.yaml file.

2. Configure those architectural hyper-parameters in customized.yaml.

3. Construct layers of your customized model by overwrite the `build_model()` function of the Customized class in /lib/base/model/customized.py. Layer classes defined in layers2.py include:
  - FC: fully connected layer
  - Conv: convolutional layer
  - Pool: pooling layer
  - Flatten: flatten layer
  - Dropout: dropout layer
  - LRN: local response normalization layer
  - Softmax: softmax categorical output layer

4. You are welcome to redefine layers or import layer definition from other deep learning framework, e.g., Lasagne, Keras, Blocks, etc, as long as the parameters are finally exposed as an attribute of the model class, i.e. self.params, in the form of a list of Theano shared variable.




