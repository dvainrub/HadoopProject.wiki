# **Hadoop Project**

### _What is the project all about?_
In this project we experiment with the Hadoop framework and the Amazon Web Service EMR to process a big file of tweets (~4GB) and apply some Map/Reduce algorithms on it.

### _So what are we going to do?_
**Use-Case:** 

1. User starts the application by running the main class EMR4.java with an integer n stating how many similar tweets we want for each tweet.
2. User gets on S3 a file containing some basic information about each tweet and a for each one a list of the top **n** similar tweets.

### _Goals of the project:_
* How to run MapReduce Jobs with the Hadoop SDK and EMR.
* How to pass complex data between Map/Reduce tasks and between different jobs.
* Build an algorithm based on a concatenation of several Map/Reduce tasks
* Of course all we be explained and with java examples


### _Why?_
1. This is an assignment given in the elective course "Distributed Systems" from Ben Gurion Univeristy, you can see the full description here: http://www.cs.bgu.ac.il/~dsps151/Assignments/Assignment2