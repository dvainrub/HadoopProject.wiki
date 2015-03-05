Lets take a look at the system architecture. Wich MapReduce tasks are we going to use and how is the whole process, first with a summary and then in detaills for every part of our system:

## Summary
1. Receive a [big input of tweet files](https://s3-us-west-1.amazonaws.com/dsp151/tweetCorpus.txt) (it's a 3.7GB file containing 1121914 tweets), each tweet represented in a Json string. (Other possible inputs: [medium input](https://s3-us-west-1.amazonaws.com/dsp151/smallCorpus) (190050 tweets), [small input](https://s3-us-west-1.amazonaws.com/dsp151/TinnyCorpus.txt) (41148 tweet))
2. Extract the data in order to get TweetKey (created_at and id fields) and TweetValue (user(name), text, favorited, and retweeted fields)
3. For every tweet create a vector representation of the tweet. The vector should contain an entry for each word in the tweet excluding [stop words](http://www.ranks.nl/stopwords), where the value of the entry is the **tf-idf** value of the word.
![tf-idf image](s3n://dsps151-ass2-elidor/tf-idf.PNG)
4. Calculate the similarity between a tweet pair using Cosine Similarity = `A*B/||A||*||B||`
5. Output a list where each item contains the information about the tweet followed by a list of top**N** similar tweets in descending order (from most similar to less) represented by their text together with the cosine similarity value. (N= argument)

## MapReduce1
The input is a file containning tweets in a json format. The **TweetRecordReader** class is in charge of parsing the tweets into previously defined values and keys containning only the information we need that will be later passsed to the first MapReduce job.

* **Main1** We use the _MAP_INPUT_RECORDS_ counter to get the total amount of tweets in the input and save them into the S3 location where the output of the first job will be saved

* **Map1** receives the mentioned TweetKey and Tweetvalue
   * Filters the stop words in the tweet text
   * For every unique word it emits the word and the Tweet that contains that word

* **Reduce1** receives a word and all the Tweets containning it
   * Counts how many tweets contain the word (we will later use this information to calculate the IDF of the word)
   * Emits to the next job a Map containning the word, the amount of tweets in which it appears and all the Tweets that contain it.

## MapReduce2
The input is a file containning tweets in a json format. The **TweetRecordReader** class is in charge of parsing the tweets into previously defined values and keys containning only the information we need that will be later passsed to the first MapReduce job.

* **Main2** We use the _MAP_INPUT_RECORDS_ counter to get the total amount of tweets in the input and save them into the S3 location where the output of the first job will be saved

* **Map2** receives the mentioned TweetKey and Tweetvalue
   * Filters the stop words in the tweet text
   * For every unique word it emits the word and the Tweet that contains that word

* **Reduce2** receives a word and all the Tweets containning it
   * Counts how many tweets contain the word (we will later use this information to calculate the IDF of the word)
   * Emits to the next job a Map containning the word, the amount of tweets in which it appears and all the Tweets that contain it.