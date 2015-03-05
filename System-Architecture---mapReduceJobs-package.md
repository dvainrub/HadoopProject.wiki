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
We read the file written by the first job with the amount of tweets in the input and pass it to Map2 through the configuration.

* **Main2** We read the file written by the first job with the amount of tweets in the input and pass it to Map2 through the configuration.

* **Map2** reads the output of the first job with the LineInputRecordReader
   * Because some words are problematic we first check if the line received by the map isn't useless (like \n or "[", or slightly damaged: starts without "[" for example) and fix them if we can
   * Parse the String received.
   * Calculate IDF of the current word (is the same for every tweet) with the amount of total tweets in the file (passed by main2) and the amount of tweets that contain that word (passed from Reduce2)
   * Iterate over all the tweets containning the word and calculate the TF value of the word in the current tweet (number of times the word appears in the tweet / amount of words in the tweet) and later calculate TDIDF (TF*IDF)
   * Output the Tweet as the key and a Map as the value containning the word adn its TFIDF value

* **Reduce2** receives a Tweet and all the words in the tweet with their TFIDF value
   * We build the vector of the Tweet (A Map containning a pair <word, tfidf value> for every word in the Tweet
   * Calculate the Norm of the vector by applying exp(2) to all the TFIDF values, summing them and applything swuare root
   * The output will be the Tweet, it's norm and the vector

## MapReduce3
We read the file written by the first job with the amount of tweets in the input and pass it to Map2 through the configuration.

* **Main3** We read the file written by the first job with the amount of tweets in the input and pass it to Map2 through the configuration.

* **Map3** reads the output of the first job with the LineInputRecordReader
   * Because some words are problematic we first check if the line received by the map isn't useless (like \n or "[", or slightly damaged: starts without "[" for example) and fix them if we can
   * Parse the String received.
   * Calculate IDF of the current word (is the same for every tweet) with the amount of total tweets in the file (passed by main2) and the amount of tweets that contain that word (passed from Reduce2)
   * Iterate over all the tweets containning the word and calculate the TF value of the word in the current tweet (number of times the word appears in the tweet / amount of words in the tweet) and later calculate TDIDF (TF*IDF)
   * Output the Tweet as the key and a Map as the value containning the word adn its TFIDF value

* **Reduce3** receives a Tweet and all the words in the tweet with their TFIDF value
   * We build the vector of the Tweet (A Map containning a pair <word, tfidf value> for every word in the Tweet
   * Calculate the Norm of the vector by applying exp(2) to all the TFIDF values, summing them and applything swuare root
   * The output will be the Tweet, it's norm and the vector