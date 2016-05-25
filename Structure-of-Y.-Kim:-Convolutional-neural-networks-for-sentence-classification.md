##Hyperparameters:

1 Dropout (p = 0.5)

2 Sliding window size (3-5 words)

3 l2 max norm constraint of 3

4 Trained some hyperparameters on dev set

##Structure:

1 word vectors (words in file, encoded into word2vec)

    1 model with randomly initialized vectors (not a success)

    1 model with static word2vec vectors (ok)

    1 model initialized with word2vec and then 

2

##Results:

1 Better than state-of-the-art at 4 out of 7 tasks

##Other details:

1 Based on word2vec 100 billion words from Google News

2 Word-based

3 Tests static vs non-static vs multi-channel architecture 
