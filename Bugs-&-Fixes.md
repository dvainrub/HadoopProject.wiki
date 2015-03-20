Common bugs found and how to fix them:

* **java.lang.UnsupportedClassVersionError: MapReduce1 : Unsupported major.minor version 52.0**
   * _Probable Cause:_ You might be using an unsupported version of Java (Java 8 by the time I write this)
   * _Solution:_ 
      1. Project -> Properties -> Uncheck "Use compliance from execution environment 'JavaSE-1.8'" -> Selec compiler compliance level: **1.7**
      2. Rebuild the project and remake the jars


## Things to improve

* The application terminates in the forth job when giving a big input, probably due to memory problems
* In the forth Job, Map4, instead of saving all the similar tweets for every tweet, save only the **topN** tweets (I think this will fix the issue above ^^)
* A better possible fix for the issues above could be to send less information between each Job. How? By sending only the ID of each tweet between every job and in the final job, accessing the input again to retrieve all the information needed for each ID. The last job might be slower but according to the TA, someone did it in this way and could run the program with the biggest input
* We could have done an extra job at the end to "secondary sort" by the cosine similarity instead of doing it on Reducer4