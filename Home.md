Welcome to the Neural-Network wiki!

***

**Index**

[Logic](https://github.com/Denix-Source/Neural-Network/wiki/Home#logic)

---[Layers](https://github.com/Denix-Source/Neural-Network/wiki/Home#layers)

---[Weights](https://github.com/Denix-Source/Neural-Network/wiki/Home#weights)

---[Biases](https://github.com/Denix-Source/Neural-Network/wiki/Home#biases)

[Constructors](https://github.com/Denix-Source/Neural-Network/wiki/Home#constructors)

[Methods](https://github.com/Denix-Source/Neural-Network/wiki/Home#methods)

[Custom Networks](https://github.com/Denix-Source/Neural-Network/wiki/Home#custom-networks)




# Logic

## Layers
Layer information is stored in a single dimensional array. Each element shows how many neurons are there in that layer
For example:

int[] layers = {4, 5, 2, 3};

This means:
4 input neurons
2 hidden layers (first one contains 5 neurons and second one contains 2)
3 output neurons


## Weights
Weight values are stored in a three dimensional array. 

First dimension is the index of the layer. Only last layer does not have a weight value since it's the output layer.
Second dimension is the index of the neuron.
Third dimension is the weight value which will be multiplied with the neuron and added to the next layer's neuron.

So visually it looks like this:


![Layers and weights](https://i.ibb.co/cL53KcQ/Capture.jpg)


## Biases
Biases are stored in two dimensional array

First dimension is the index of the layer. Input neurons don't have bias values, so array begins from the next layer
Second dimension is the index of the neuron in that layer


# Constructors

There are 5 constructors for different usages:

`public NeuralNetwork(int inputCount, int[] hiddenLayerSize, int outputCount)`
This constructor is the most basic one it creates the layers of the neural network and **assigns random values to the weights and biases (weights: -10 to 10, biases: -1 to 1)**. Default random value generator and activation function will be used.

***

`public NeuralNetwork(int inputCount, int[] hiddenLayerSize, int outputCount, RandomValue randomVal = null, ActivationFunction activationFunc = null)`

This constructor is very similar to the basic constructor, but also used to assign custom functions. If one function will be assigned, assign the other one as `null`.

***

`public NeuralNetwork(int inputCount, int[] hiddenLayerSize, int outputCount, float minWeight, float maxWeight, float minBias, float maxBias, RandomValue randomVal = null, ActivationFunction activationFunc = null)`

Advanced constructor. Initializes the layers and uses the given bounds when generating weights and biases. Assign functions as null to use default functions.

***

`public NeuralNetwork(int inputCount, int[] hiddenLayerSize, int outputCount, float minWeight, float maxWeight, float minBias, float maxBias, float[][][] weights = null, float[][] biases = null, RandomValue randomVal = null, ActivationFunction activationFunc = null)`

Initializes the layers and if weights/biases are not null, each will be assigned, random numbers in the given bounds will be assigned otherwise. Assign functions as null to use default functions.

***

`public NeuralNetwork(NeuralNetwork instance)`
Create an instance of the given network. If it was not initialized, `NeuralNet.Exceptions.NonInitializedNeuralNetworkException` will be thrown.

# Methods

There are three public variables. In custom classes, these methods can be reassigned using `override`.

`float[] GetOutput(params float[] input)`
Calculates the output using the given inputs. Returns the output neurons. If input count is smaller than number of input neurons, `NeuralNet.Exceptions.InvalidInputException` will be thrown.

***

`void AddRandomNumbersToWeights(float minimumValue, float maximumValue)`
Adds random numbers between given bounds to every weight.

***

`void AddRandomNumbersToBiases(float minimumValue, float maximumValue)`
Adds random numbers between given bounds to every bias.

# Custom Networks

Custom neural network objects can be created by inheriting NeuralNetwork class. That class can now access every variables in NeuralNetwork class except variables used for default functions. Public methods can be reassigned using `override` keyword.

class CustomNetwork : NeuralNetwork
{
   ...
}