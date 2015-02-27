Common bugs found and how to fix them:

* **java.lang.UnsupportedClassVersionError: MapReduce1 : Unsupported major.minor version 52.0**
   * You are probably using a newer version of java (java 8 by the time I write this) which isn't supported by AWS
   * Project -> Properties -> Java Build Path -> Select [JavaSE-1.8] -> Edit... -> Change to Execution environment **JavaSE-1.7**
   * Rebuild the project and remake the jars