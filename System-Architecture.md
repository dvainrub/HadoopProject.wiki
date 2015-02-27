Lets take a look at the system architecture. Wich instances are we going to create and how is the whole process, first with a summary and then in detaills for every part of our system:

## Summary
1. Local Application uploads the file with the list of tweets to S3
2. Local Application sends a message (queue) stating the location of the input file on S3.
3. Local Application checks if a manager is active and if not, starts it
4. Manager downloads list of tweets.
5. Manager distributes tweets on the workers.
6. Manager bootstraps nodes to process messages. (initializes the workers with a script to download the Stanford Jars, the worker's code and run it)
7. Worker gets a message from an SQS queue.
8. Worker performs a sentiment and entity analysis on the tweet.
9. Worker puts a message in an SQS queue indicating the original tweet together with the output of the operation performed (sentiment/extracted entities).
10. Manager reads all Workers' messages from SQS and creates one summary file.
11. Manager uploads the summary file to S3.
12. Manager posts an SQS message about the summary file.
13. Local Application reads SQS message.
14. Local Application downloads the summary file from S3.
15. Local Application creates html output file.
16. Local application send a terminate message to the manager if it received terminate as one of its arguments.

## Local Application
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