Common bugs found and how to fix them:

* **java.lang.UnsupportedClassVersionError: MapReduce1 : Unsupported major.minor version 52.0**
   * Project -> Properties -> Uncheck "Use compliance from execution environment 'JavaSE-1.8'" -> Selec compiler compliance level: **1.7**
   * Rebuild the project and remake the jars