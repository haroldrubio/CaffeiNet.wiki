# What Was Pushed
In one of the larger pushes, I added the foundation of computational graphs. In particular, the classes added were `Node`, `CompNode`, `ParamNode`, `InputNode`, and `WeightNode`. Below is the class hierarchy:

![Type Hierarchy](https://github.com/haroldrubio/CaffeiNet/blob/master/wikiImgs/dev-post-2/CaffHierarchy.png)
### Motivation for the Structure
The desired level of abstraction for the end user should be: the user creates a "neural network", passes in training data until the a certain level of accuracy or loss is achieved, then uses the trained network to make predictions. So, the network should be treated as a black box:

![Neural Network Abstraction](https://github.com/haroldrubio/CaffeiNet/blob/master/wikiImgs/dev-post-2/CaffNeuralNet.png)

At this point in development, the goal is to be able to make a network of an arbitrary amount of feed-forward layers. So, I can say that this network simply consists of "feed-forward" nodes (this is the level of abstraction that someone with some prior programming experience may want to work at):

![Feed Forward Abstraction](https://github.com/haroldrubio/CaffeiNet/blob/master/wikiImgs/dev-post-2/CaffFeedForward.png)

So far, we've treated every node in this computational graph as a black box that takes an input and produces an output. However, by entering the implementation of a feed-forward node, we also enter the last level of abstraction. Now we must acknowledge that certain computations are being performed on the input and passed as the output, indicated as the forward pass by the green arrows. To allow the network to learn, we also have to enable backpropagation into the weights and through the network, indicated as the backwards pass by the red arrows:

![Backprop](https://github.com/haroldrubio/CaffeiNet/blob/master/wikiImgs/dev-post-2/CaffBackprop.png)

### Linear Regression
In the unit test for this first implementation of a computational graph, I chose not to include a non-linear activation in order to see if I would be able to perform gradient descent to learn linear functions. It should be noted that learning weights in a deep neural network for linear regression _is the same as learning the weights for a network with a single hidden layer_.
Suppose that a function f is non-linear, then the equation corresponding to a two hidden layer feed forward network is:
<div href="https://www.codecogs.com/eqnedit.php?latex=Y=f(f(XW_0)W_1)W_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Y=f(f(XW_0)W_1)W_2" title="Y=f(f(XW_0)W_1)W_2" /></div>
for X is a batch of input row vectors and Y is a batch of output row vectors. However, now consider that f is linear, so this equation can be reduced by matrix associativity:
<div href="https://www.codecogs.com/eqnedit.php?latex=Y=XW_0(W_1W_2)=X(W_0W_3)=XW_4" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Y=XW_0(W_1W_2)=X(W_0W_3)=XW_4" title="Y=XW_0(W_1W_2)=X(W_0W_3)=XW_4" /></div>

I was also able to see if my implementation of gradient descent was properly working by looking at the losses for different batch sizes:

![Gradient Descent](https://github.com/haroldrubio/CaffeiNet/blob/master/wikiImgs/dev-post-2/CaffGrad.png)

In red is stochastic gradient descent, which I expect to produce noisy losses as changing the parameters per example can often lead to an oscillating path towards a local minimum in parameter space. For the batch sizes of 5 and 10, the loss smoothed out and converges to 0 without as much noise.
# Where Are We Headed
I'm looking to finish implementing a feed-forward node by creating a node to perform a non-linear activation function and to wrap the entire unit in its own class. To round out its development, I will also need to define an `OutputNode` which will calculate some loss function and send a signal to backpropagate through the network.
Once I finish feed-forward networks, I will move on to recurrent neural networks and dealing with their vanishing and exploding gradients.