# An Expansion on the Structure
In the last dev post, I stated the next milestone would to implement feed forward networks with non-linear activation functions. However, getting to this milestone took more than I realized and, with the semester coming to a close, instead of making clear distinctions between events in this project with dev posts, I ended up making as many incremental changes as I could in my free time. Here is the new type hierarchy which contains the types pertaining to computational graphs:  
--image--

# The Results
### A Simple Linear Classifier
After adding in the ability for the network to classify, I first wanted to see if an architecture could learn a simple linear classifier; that is to say for some vector v = [x, y], v belongs to class 1 if y > x, otherwise v belongs to class 2. This network has 2 hidden layers of dimension 8. The network trained on batches of size 256 with a constant learning rate of 0.001, momentum of 0.9 and decay of 0.005 for 350 batches.
--architecture--
--accuracy--
From this graph, the accuracy is smooth and converges early at about batch 100 out of 350 batches. Because of these two properties, I could have gotten away with training with much less data. For example, I could have stopped at 100 batches, or decreased the batch size, which would slightly increase the noise in this accuracy graph.
--result--
This is the network's classification of randomly generated points between (-20, 20) and (20, 20), whereas the network was only trained on points between (-2, 2). So the network has managed to learn a generalized representation of the y=x linear classifier.  
### A Simple Circular Classifier
I would hope that my framework would be able to handle a simple classifier, since I had shown that it could learn the parameters for a simple linear regression by gradient descent. Finding a non-linear classification boundary is the real objective of this dev post. The task here is once again binary classification: for some vector v = [x, y], v belongs to class 1 if it is within 1 unit of the origin, otherwise v belongs to class 2. This network has 2 hidden layers of dimension 8. The network trained on batches of size 256 with a constant learning rate of 0.1, momentum of 0.9 and no weight decay for 400 batches.
--architecture--
--loss--
In the loss graph, with the exception of a small plateau, the loss exponentially decays towards 0. I found this loss graph surprising; I had expected it to trail off asymptotically along a non-zero loss value, which is indicative of a high learning rate. I expected this because the linear classifier only needed a learning rate of 0.001, differing by two orders of magnitude.
--accuracy--
The accuracy in this network is very similar to the accuracy generated from the linear classifier. By about batch 200, it had already converged to its final value, indicating less data could have been used. I think it is interesting that the validation accuracy was higher than the training accuracy for the first 100 batches. In this case, the validation data was generated from (-3, -3) to (3, 3) and the training data was generated from (-2, -2) to (2, 2).
--final plot--
Here is a very satisfying visualization of the final state of the network where we only see a few misclassifications. The oval shape is just due to the aspect ratio of the plot.  
Something interesting that I found while manually searching for hyperparameters is that adding in weight decay actually introduced a strange shape in the predicted classification boundary. It would squish the circle from 4 sides so the boundary would represent more of a cross shape.
# Where Are We Headed
In the previous post, I stated that I wanted to move on to recurrent architectures, however I think some cleaning up needs to be done in the base project before tackling on new concepts. Additionally, I would actually like for this to be a usable product before experimenting more. The full details are in the Projects section.