Common bugs found and how to fix them:

* **java.lang.UnsupportedClassVersionError: MapReduce1 : Unsupported major.minor version 52.0**
   * _Probable Cause:_ You are probably using a newer version of java (java 8 by the time I write this) which isn't supported by AWS
   *  _Solution:_ 
      1. Project -> Properties -> Java Build Path -> Select [JavaSE-1.8] -> Edit... -> Change to Execution environment **JavaSE-1.7**
      2. Rebuild the project and remake the jars