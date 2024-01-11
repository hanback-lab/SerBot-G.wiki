pop.AI is easy and fast educational Library for artificial intelligence. This Library supports Linear Regression, Logistic Regression, Perceptron, Artificial Neural Network(ANN), Deep Neural Network(DNN), Convolutional Neural Network(CNN) and Deep Q-Network(DQN). In addition, it provides functions such as face detection, pose estimation using a camera.


------------------
## Class Linear_Regression
> A simple Linear Regression class for one to one datasets.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Linear_Regression(restore=False, ckpt_name="linear_regression_models")` : Linear Regression Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`X_data` : Input data for training and prediction. It must be a 1-Dimensional Array. (ex, [0, 1, 2, 3])  
&nbsp;&nbsp;&nbsp;&nbsp;`Y_data` : Result data for training and prediction. It must be a 1-Dimensional Array. (ex, [0, 2, 4, 6])  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=100, print_every=10)` : Train datasets as Linear Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print_every` : Training status printing cycle.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=None)` : Predict as trained Linear Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data to predict.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save(path=None)` : Save current model of this object.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to save.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load(path=None)` : Load a model in path.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to save.  
<br/>

* **Example**
~~~python
from pop.AI import Linear_Regression
 
~~~

------------------------
## Class Logistic_Regression
> A simple Logistic Regression class for many to one datasets. Inherited Linear_Regression class.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Logistic_Regression(input_size=1, restore=False, ckpt_name="logistic_regression_models")` : Logistic Regression Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`loss_function(y_true, y_pred)` : loss_function.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`y_true` : Ground truth.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`y_pred` : Prediction.  
<br/>

* **Example**
~~~python
from pop.AI import Logistic_Regression
 
~~~

------------------
## Class Perceptron
> A simple Perceptron class for many to many datasets.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Perceptron(input_size, output_size=1, restore=False, ckpt_name="Perceptron_models", softmax=True, activation_function=None)` : Perceptron Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`activation_function` : Activation function when 'softmax' parameter is False.  

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`X_data` : Input data for training and prediction. It must be a 2-Dimensional Array. (ex, [ [0, 1], [3, 2] ])  
&nbsp;&nbsp;&nbsp;&nbsp;`Y_data` : Result data for training and prediction. It must be a 2-Dimensional Array. (ex, [ [0], [1] ])  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=100, print_every=10)` : Train datasets as Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print_every` : Training status printing cycle.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=None)` : Predict as trained Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data to predict.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save(path=None)` : Save current model of this object.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to save.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load(path=None)` : Load a model in path.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to save.  
<br/>

* **Example**
~~~python
from pop.AI import Perceptron
 
~~~

------------------------
## Class ANN
> A simple Artifitial Neural Network class for many to many datasets. Inherited Perceptron.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`ANN(input_size, hidden_size=10, output_size=1, restore=False, ckpt_name="ANN_models", softmax=True)` : Artifitial Neural Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    
<br/>

* **Example**
~~~python
from pop.AI import ANN
 
~~~

------------------------
## Class DNN
> A simple Deep Neural Network class for many to many datasets. Inherited ANN.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DNN(input_size, hidden_size=10, output_size=1, layer_level=3, restore=False, ckpt_name="DNN_models", softmax=True)` : Deep Neural Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`layer_level` : Number of hidden layer. (Depth of layer)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    
<br/>

* **Example**
~~~python
from pop.AI import DNN
 
~~~

------------------------
## Class CNN
> A simple Convolutional Neural Network class for many to many datasets. Inherited DNN.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`CNN(input_size=[28,28], input_level=1, kernel_size=[3,3], kernel_count=32, strides=[1,1], hidden_size=128, output_size=1, conv_level=2, layer_level=1, restore=False, ckpt_name="CNN_models", softmax=True)` : Convolutional Neural Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_level` : Color. (RGB: 3, BW: 1)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`kernel_size` : Size of kernel.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`kernel_count` : Number of kernels.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`strides` : Value of strides.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`conv_level` : Number of convolutional layers.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`layer_level` : Number of hidden layer. (Depth of layer)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`X_data` : Input data for training and prediction. It must be a 2-Dimensional Array. (ex, [ [0, 1], [3, 2] ])  
&nbsp;&nbsp;&nbsp;&nbsp;`Y_data` : Result data for training and prediction. It must be a 2-Dimensional Array. (ex, [ [0], [1] ])  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=100, batch=500, print_every=10)` : Train datasets as Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`batch` : The number of consecutive elements of the dataset to combine in a single batch.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print_every` : Training status printing cycle.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=None, show=True)` : Predict as trained Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data to predict.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`show` : Showing Image data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load_MNIST()` : Load dataset of MNIST and input them into X_data, Y_data.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show_img(input)` : Show an image.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input` : Image data to show. It must be a 3-Dimensional Array.  
<br/>

* **Example**
~~~python
from pop.AI import CNN
 
~~~

------------------------
## Class RNN
> A simple Recurrent Neural Network class for many to many datasets. Inherited ANN.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`RNN(input_size, hidden_size=64, output_size=1, layer_level=1, restore=False, ckpt_name="RNN_models", softmax=False)` : Convolutional Neural Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_size` : Size of one dataset input.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`layer_level` : Number of hidden layer. (Depth of layer)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=100, batch=50, print_every=10)` : Train datasets as Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`batch` : The number of consecutive elements of the dataset to combine in a single batch.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print_every` : Training status printing cycle.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=None)` : Predict as trained Logistic Regression.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data to predict.  
<br/>

* **Example**
~~~python
from pop.AI import RNN
 
~~~

------------------------
## Class DQN
> A simple Deep Q-Network class. Inherited DNN.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DQN(state_size, hidden_size=5, output_size=1, layer_level=1, restore=False, ckpt_name="DQN_models", softmax=True)` : Deep Q-Network Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`state_size` : Size of state data. Input the size of the lowest dimension.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`hidden_size` : Size of hidden layer.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_size` : Size of one dataset output.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`layer_level` : Number of hidden layer. (Depth of layer)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`restore` : Load the recently trained model.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ckpt_name` : Custom model name for saving and loading.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`softmax` : Process output as Softmax Function. However, process as Sigmoid Function if output size is 1.    

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`train(states, rewards, actions, times=1, reward_std="time")` : Adjust the agent's weight.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`states` : Current state.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`rewards` : Rewards for action.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`action` : Options that the agent can take.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Number of training.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`reward_std` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs=None, boolen=True)` : Predict the agent's behavior with current state.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Current states.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`boolean` : Type of return value.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`process_rewards(r)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`r` :   
<br/>

* **Example**
~~~python
from pop.AI import DQN
 
~~~

------------------------
## Class FaceNet
> The FaceNet is a convolutional neural network class for face detection.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`FaceNet(path=None)` : FaceNet Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`regist(label, data, cropped=True)` : Register the face.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`label` : Name to display when a face is detected.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`data` : Face image data.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cropped` : Whether the face image is cropped. When this is False, find the face automatically and crop it.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(inputs, cropped=True)` : Compare a detected face with a registered face.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`inputs` : Data with face.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cropped` : Whether the face image is cropped. When this is False, find the face automatically and crop it.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`create_model()` :   
<br/>

* **Example**
~~~python
from pop.AI import FaceNet
 
~~~


------------------
## Class Collision_Avoid
> The Collision_Avoid is a convolutional neural network class for obstacle recognition.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Collision_Avoid(camera)` : Collision_Avoid Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera class to utilize camera images.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`load_datasets(path=dataset_path)` : Load the previously collected dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path of pre-collected dataset. default path "./collision_dataset"  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`train(times=5, autosave=True)` : Train through the loaded dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`times` : Learning count.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`autosave` : Whether to automatically save after learning.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load_model(path=MODEL_PATH)` : Load the saved model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_model(path=MODEL_PATH)` : Save the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : The camera screen and model prediction values are displayed on the screen.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(value=None, callback=None)` : Output the predicted value of the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` : Callback method to process by passing the result value.  
<br/>

* **Example**
~~~python
from pop.Pilot import Collision_Avoid

~~~


------------------
## Class Object_Follow
> The Object_Follow is a convolutional neural network class for optimal object recognition.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Object_Follow(camera, classes_path=None)` : Object_Follow Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera class to utilize camera images.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`classes_path` :   
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`load_model(path=MODEL_PATH)` : Load the saved model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : Whether the execution result is expressed as a graphic element.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`detect(image=None, index=None, threshold=0.5, show=True, callback=None)` : Recognize objects with the loaded model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`image` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`index` : You can specify which objects are recognized. If you do not enter an index, results are returned for all recognizable objects.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`threshold` : Value that determines which index the detected object corresponds to.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`show` : Whether the execution result is expressed as a graphic element.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` : Callback method to process by passing the result value.  
<br/>

* **Example**
~~~python
from pop.Pilot import Object_Follow

~~~


------------------
## Class Track_Follow
> The Track_Follow is a neural network class designed with a convolutional neural network for track recognition.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Track_Follow(camera)` : Track_Follow Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera class to utilize camera images.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`load_datasets(path=dataset_path)` : Load the previously collected dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path of pre-collected dataset. default path "./track_dataset".  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`train(time=5, autosave=True)` : Train through the loaded dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : Learning count.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`autosave` : Whether to automatically save after learning.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load_model(path=MODEL_PATH)` : Load the saved model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_model(path=MODEL_PATH)` : Save the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : The camera screen and model prediction values are displayed on the screen.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(value=None, callback=None)` : Output the predicted value of the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` : Callback method to process by passing the result value.  
<br/>

* **Example**
~~~python
from pop.Pilot import Track_Follow

~~~


------------------
## Class Track_Follow_TF
> Track_Follow_TF  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Track_Follow_TF(camera)` : Track_Follow_TF Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera class to utilize camera images.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`load_datasets(path=dataset_path)` : Load the previously collected dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path of pre-collected dataset. default path "./track_dataset".  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`train(time=5, autosave=True)` : Train through the loaded dataset.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time` : Learning count.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`autosave` : Whether to automatically save after learning.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`load_model(path=MODEL_PATH)` : Load the saved model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_model(path=MODEL_PATH)` : Save the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : The camera screen and model prediction values are displayed on the screen.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run(value=None, callback=None)` : Output the predicted value of the model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` : Callback method to process by passing the result value.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`run_TF(value=None, callback=None)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` : Callback method to process by passing the result value.  
<br/>
* **Example**
~~~python
from pop.Pilot import Track_Follow

~~~


------------------
## Class TRTModel
> TRTModel  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`TRTModel(engine_path, input_names=None, output_names=None, final_shapes=None)` : TRTModel Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`engine_path` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`input_names` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`output_names` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`final_shapes` :   
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`torch_dtype_from_trt(dtype)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dtype` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`torch_device_from_trt(device)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`device` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`create_output_buffers(batch_size)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path` : Path to model file.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`execute()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`destroy()` :   
<br/>

* **Example**
~~~python
from pop.Pilot import TRTModel  

~~~

------------------------
## Class ObjectDetector
> ObjectDetector  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`ObjectDetector(engine_path, preprocess_fn=bgr8_to_ssd_input)` : ObjectDetector Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`engine_path` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`preprocess_fn` :   

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`execute(*inputs)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`*inputs` :    
<br/>


* **Example**
~~~python
from pop.AI import ObjectDetector  
 
~~~


------------------------
## Class Pose_Estimation
> The Pose_Estimation is a convolutional neural network class for optimal pose estimation.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Pose_Estimation(camera)` : Pose_Estimation Object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` : Camera object.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`detect(value=None)` : Estimate pose with the loaded model.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` : Direct image data to be recognized. Used to recognize data other than the camera image currently assigned to the class.   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : Whether or not to express results in graphic.  
<br/>

* **Example**
~~~python
from pop.AI import Pose_Estimation 
 
~~~