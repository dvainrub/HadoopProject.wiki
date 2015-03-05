## Installing the app
Let's take a look on how to start using the app. Use your favorite IDE, in my case I'll give examples with Eclipse:

1. Create a new Java Project called: _HadoopProject_ in your eclipse workspace

2. Download and add the following Jars to the Path:
   * Hadoop Jars: [hadoop-common](http://www.cs.bgu.ac.il/~dsps151/wiki.files/hadoop-common-2.2.0.jar), [hadoop-mapreduce-client-core](http://www.cs.bgu.ac.il/~dsps151/wiki.files/hadoop-mapreduce-client-core-2.2.0.jar)
   * JSON: [jar](http://www.cs.bgu.ac.il/~dsps151/wiki.files/json-20140107.jar)
   * Go to `File -> Properties ->Java Build Path -> Libraries -> Add External JARS` and add the three jars

3. Add the AWS SDK to your path
   * `File -> Properties ->Java Build Path -> Libraries -> Add Library -> AWS SDK for Java`

## Running the app
Now you need to prepare everything in S3 and configure you job in EMR

### Building the jars

* For every MapReduce task you should create a JAR with the main configuration being the main class of that MapReduce.

* For example, take a look at _**MapReduce1**.java_, go to the main() method and check that the following three methods use the same java class: 

>job1.setJarByClass(**MapReduce1**.class);

>job1.setMapperClass(**MapReduce1**.Map.class);

>job1.setReducerClass(**MapReduce1**.Reduce.class);

Export a runnable jar with MapReduce1 as the launch configuration and save it in _HadoopProject/**MapReduce1**.jar_ (w/option: extract required libraries into generated JAR)

* Repeat this for each of the 4 MapReduce classes

### Uploading the jars

* To upload the jars to your S3 bucket for the project you can do it manually or with the helper class _AWSHelp.java_ in the Testing package that will do it for you.

* If you use **AWSHelp**:
   1. Define the name of the bucket for your project in the static field: **S3_PROJECT_BUCKET_NAME** located in the **staticVars** class
   2. Place every jar in the HadoopProject folder and the input file you want to upload (in this case it is 29Tweets.txt, in case you dont want to upload just delete this step in the function uploadJars)
   3. Run the program and when asked in the console, press the number 2 for uploading the jars

### Configuring your variables with **StaticVars** class
In this class you'll be able to write your own variables according to your AWS account. For example:

* EC2 instance key name
* S3 input files, default bucket and log files

### Running the program with the **LocalEMRInitiatior** class
To finally run your MapReduce app, follow these easy steps:

1. Go to StaticVars.java
   * Configure all your S3 input files location, EC2 instance key name, etc.
   * Inside the **configHadoopJarSteps** method you can change the name of the Jar for every step (_.withJar()_)
   * Inside the **configBootStrapActions** method you can change the Bootstrap configurations for the instances in case you are having memory problems or you want to play with these configurations.
2. Go to LocalEMRInitiatior.java
   * Decide wich input you want to use by changing the _inputSize_ value
   * Decide how many slave instances to run (_.withInstanceCount()_) and their type (_.withSlaveInstanceType()_)
   * Hadoop version and cluster location
   * Job Name and Log Location
3. Run the program (with one argument indicating the amount **n** of top similar tweets for each tweet
4. Check EMR on the AWS console for job completion and S3 for the results