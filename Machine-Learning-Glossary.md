## Algorithm
An “algorithm” is the computational procedure (like a recipe / set of instructions) that enables the model to be built from a given set of data.
Simply put, it is a series of steps (or set of rules) for solving or performing a task.

## Artificial Intelligence 
The theory and development of computer systems able to perform tasks that normally require human intelligence.
	
## Classifier, Class/Category/Label
Classification is one common type of machine learning, in which the goal is to build a “model” program that looks at an “input” (e.g., a picture) and outputs a label/category (e.g., “cat”) (meaning, “I think this picture contains a cat”). Such a model is called a “classifier.”

A classification algorithm builds this model from a set of “labeled” training examples (e.g., a bunch of pictures, each labeled with the object in them (e.g., “cat”, “dog”). 

A classifier will always output a label/category/class (these words are analogous) when it sees a new input. It only knows about the labels/categories/classes from what it sees in the training dataset.
	
## Features

Each “object” (e.g., picture, piece of text, etc.) is represented as a set of numbers, called features. E.g., in a picture, these features may be the literal pixel colours in the image, or they might be higher-level features like “the amount of red”. In text, these features are computed to represent the words in the text, etc.

A model only knows about objects through their features. It doesn’t know anything else about the object.

Some machine learning techniques (not classification; sometimes called “feature learning”) are used to come up with good features for a particular type of data. (e.g., numbers representing words, where words that have similar numbers are similar in meaning.)

We can sometimes compute similarity between objects using their features (i.e., using “distance” computed in “feature space”). This basically assumes that similar feature values mean the objects represented by those features are similar in some way.

Mick’s Daphne Oram collection visualisation (points in a 2D space) uses features as the underlying representation of the audio; pieces of audio with similar features (which are likely to sound similar, in this case) are positioned closer together in the space. We could do the same thing with image, text, video, etc. We could also develop user interfaces that allow people to choose which features to use for a given type of object (e.g., if we’re displaying images of artworks in this space, we could choose whether features capture things like colour/texture, or alternatively things like which objects appear in the images, or even things like image metadata (resolution, file type, etc.))
	
## Interactive machine learning	
A family of approaches to ML in which people might iteratively, experimentally intervene in ML processes, for instance by changing training data or features in order to intentionally change the resulting model, or to experimentally discover how this changes the resulting model

This is in contrast to more conventional, “textbook” style ML in which people gather a big “ground truth” training set in advance, then use it to build a model that ideally has the best “accuracy” possible on new data (e.g., labeling actual cat images as “cats”)

This approach can mean that fewer training examples are needed to build a model. 

This approach can be really useful when a person who’s an expert in some domain (e.g., an art historian, a curator) wants to build a machine learning model (e.g., a classifier) and has some examples they could use to train the model. They don’t need to know much about machine learning (no more than is in this document) or necessarily have a big, officially-labeled collection; they can start with a few examples, train on those, see what kind of model is produced, and iterate.
	
## Machine learning	
A family of computational techniques in which examples of things (called training data) are used to “program” a machine to do something (e.g., categorise things, generate new things, …) rather than a human programmer doing this task.

Machine learning is a branch of artificial intelligence in which a computer generates rules and predictions based on raw data that has been fed into it.
	
## Model	
A machine learning “model” is the word typically used for this “program” that is learned from data (rather than written by a person)
		
## Train, Training	
Training is the process by which an algorithm uses a dataset to build a model
	
## Training data	
This is the set of examples used by the algorithm to build the model