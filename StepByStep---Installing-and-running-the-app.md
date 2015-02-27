### Installing the app
Let's take a look on how to start using the app. Use your favorite IDE, in my case I'll give examples with Eclipse:
1. Create a new Java Project called: _HadoopProject_ in your eclipse workspace
2. Download and add the following Jars to the Path:
   * Hadoop Jars: [hadoop-common](http://www.cs.bgu.ac.il/~dsps151/wiki.files/hadoop-common-2.2.0.jar), [hadoop-mapreduce-client-core](http://www.cs.bgu.ac.il/~dsps151/wiki.files/hadoop-mapreduce-client-core-2.2.0.jar)
   * JSON: [jar](http://www.cs.bgu.ac.il/~dsps151/wiki.files/json-20140107.jar)
   * Go to `File -> Properties ->Java Build Path -> Libraries -> Add External JARS` and add the three jars
3. Add the AWS SDK to your path
   * `File -> Properties ->Java Build Path -> Libraries -> Add Library -> AWS SDK for Java`

### Running the app
Now you need to prepare everything in S3 and configure you job in EMR

# Building the jars