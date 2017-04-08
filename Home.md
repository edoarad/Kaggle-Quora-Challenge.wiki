Idea for learning the question structure and using it to solve:

1. We dont want our model to train from the nouns involved in the training set. It should only learn how the sentence is constructed, what is the meaning of the question, and check if the objects involved are the same. 
2. We could train a model to take a question and to parse it in a way that it only remains to check whether the objects involved have a close word2vec embedding.
3. We should keep in mind negation. "is it healthy to eat bananas?" "are bananas bad for you?".
4. The previous example shows also that we need to embed "bad for you" as a single object, opposite to "healthy" or "healthy to eat". Perhaps not, and we can understand that "healthy" is "good for you".
5. In the example above, the structure is of the form "is X true?".
6. The problem of figuring out the structure from our training set, is a type of unsupervised learning, where we have knowledge of couples which should go in the same cluster.
    1. Perhaps we can train a NN model (or just a linear model) to take the questions and embed them in a space, such that the questions with the same structure will be close.
    2. This will motivate the model to put all points at the same location, so we should also add to the loss function something that negates that. 
        1. If the model is linear, and we add to the loss function something that wants the average distance to be large, then I think that the result will tend to be 1 dimensional. 