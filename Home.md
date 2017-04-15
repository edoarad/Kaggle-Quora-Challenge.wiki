# Idea for learning the question structure and using it to solve:

1. We dont want our model to train from the nouns involved in the training set. It should only learn how the sentence is constructed, what is the meaning of the question, and check if the objects involved are the same. 
2. We could train a model to take a question and to parse it in a way that it only remains to check whether the objects involved have a close word2vec embedding.
3. We should keep in mind negation. "is it healthy to eat bananas?" "are bananas bad for you?".
4. The previous example shows also that we need to embed "bad for you" as a single object, opposite to "healthy" or "healthy to eat". Perhaps not, and we can understand that "healthy" is "good for you".
5. In the example above, the structure is of the form "is X true?".
6. The problem of figuring out the structure from our training set, is a type of unsupervised learning, where we have knowledge of couples which should go in the same cluster.
    1. Perhaps we can train a NN model (or just a linear model) to take the questions and embed them in a space, such that the questions with the same structure will be close.
    2. This will motivate the model to put all points at the same location, so we should also add to the loss function something that negates that. 
        1. If the model is linear, and we add to the loss function something that wants the average distance to be large, then I think that the result will tend to be 1 dimensional. 

# First Design

The idea is to learn an embedding of the sentences to a space such that questions from the same category will cluster together. It is an interesting variant of unsupervised learning. We'll do this as follows:

1. The model will be a variant of an RNN, that will take as input words one at a time and return a low dimensional vector. This vector will represent a probability vector for the different types of questions, say with a softmax layer.
2. The loss function will be a weighted average of two constraints:
    1. Duplicate questions will be close. The scalar product of the two questions to the loss function will be bigger for duplicate questions.
    2. Fix the distribution of labels. Say, if we want the distribution to be gaussian, we'll add to the loss function the squared norm of the vector counting the expected amount of questions for each label. We can try and see what should be the real distribution after several learning iterations.

## Another idea, instead of the loss function
Lets say we want to embed the sentences in a low dimensional space, such that they will be clustered appropriately. Then, another way of defining the goal is such that by getting an embedding of one of two given questions, it will be easy to figure out from which question it came from if the questions are of different clusters, but hard if they are of the same cluster. We can use a Generative Adversarial Network for this. 