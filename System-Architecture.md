Lets take a look at the system architecture. Wich MapReduce tasks are we going to use and how is the whole process, first with a summary and then in detaills for every part of our system:

## Summary
1. Receive a [big input of tweet files](https://s3-us-west-1.amazonaws.com/dsp151/tweetCorpus.txt) (it's a 3.7GB file containing 1121914 tweets), each tweet represented in a Json string.
2. Extract the data in order to get TweetKey (created_at and id fields) and TweetValue (user(name), text, favorited, and retweeted fields)
3. For every tweet create a vector representation of the tweet. The vector should contain an entry for each word in the tweet excluding [stop words](http://www.ranks.nl/stopwords), where the value of the entry is the **tf-idf** value of the word.
![tf-idf image](s3n://dsps151-ass2-elidor/tf-idf.PNG)
4. Calculate the similarity between a tweet pair using Cosine Similarity = `A*B/||A||*||B||`
5. Output a list where each item contains the information about the tweet followed by a list of top**N** similar tweets in descending order (from most similar to less) represented by their text together with the cosine similarity value. (N= argument)

## MapReduce1
The application resides on a local machine. Once started, it reads the input file from the user, and:
* Checks if a Manager node is active on the EC2 cloud. If it is not, the application will start the manager node.
* Uploads the file to S3.
* Sends a message to an SQS queue, stating the location of the file on S3
* Checks an SQS queue for a message indicating the process is done and the response (the summary file) is available on S3.
* Downloads the summary file from S3, and create an html file representing the results.
* Sends a termination message to the Manager if it was supplied as one of its input arguments.

## The Manager
The manager process resides on an EC2 node. It checks a special SQS queue for messages from local applications. Once it receives a message it:
* If the message is that of a new task it:
    * Downloads the input file from S3.
    * Distributes the operations to be performed on the tweets on the workers using SQS queue/s.
    * Checks the SQS message count and starts Worker processes (nodes) accordingly.
        * The manager should create a worker for every n messages, if there are no running workers.
        * If there are k active workers, and the new job requires m workers, then the manager should create m-k new workers, if possible.

    * After the manger receives response messages from the workers on all the files on an input file, then it:
        * Creates a summary output file accordingly,
        * Uploads the output file to S3,
        * Sends a message to the application with the location of the file.

* If the message is a termination message, then the manager:
    * Does not accept any more input files from local applications.
    * Waits for all the workers to finish their job, and then terminates them.
    * Creates response messages for the jobs, if needed.
    * Terminates.

## The Workers
A worker process resides on an EC2 node. Its life cycle is as follows:

Repeatedly:
* Get a message from an SQS queue.
* Perform a sentiment analysis/named entity recognition on the received tweet with the Stanford NLP library
* Put a message in an SQS queue with the original tweet, its sentiment, and the entities extracted from it.
remove the processed message from the SQS queue.