
![ ](http://spark.apache.org/images/spark-logo-trademark.png) . <br>


Welcome to the [Spark](http://spark.apache.org/images/spark-logo-trademark.png)Lab wiki!

>   Development Setup 
   *  Self-Contained Applications
 1. Download Spark from Spark Portal and extract to some folder.
    http://spark.apache.org/downloads.html
 2. Prepare jar file by running maven package for the project https://github.com/stelukutla/SparkLab
 3.  Get the jar file location then open the command prompt at spark location and run the below command <br>
     bin/spark-submit --class HelloSpark  --master local[4] /Users/Neel/MasterWorkspace/SparkLab/target/SparkLab-1.0.jar
 4. Verify the results.
 5. In order change the log level go the folder spark-2.0.1-bin-hadoop2.7/conf then copy log4j.properties.template as log4j.properties
 6. Open the file log4j.properties and change the log level as needed.




2.   Get sample data set 
   * Coming Soon
3.   Use Cases
   * Coming Soon