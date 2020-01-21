I am using Spark v 2.4.4 to submit and execute jobs against a Kubernetes cluster. However when killing a submission as per the instructions on this page 
https://github.com/apache/spark/blob/master/docs/running-on-kubernetes.md, I get an exception as per below.

$ /apps/spark-2.4.4-bin-hadoop2.7/bin/spark-submit \
>     --kill <namespace>:<driver-pod-name> \
>     --master <master-url>
Exception in thread "main" org.apache.spark.SparkException: Killing submissions is only supported in standalone or Mesos mode!
        at org.apache.spark.deploy.SparkSubmitArguments.error(SparkSubmitArguments.scala:657)
        at org.apache.spark.deploy.SparkSubmitArguments.validateKillArguments(SparkSubmitArguments.scala:302)
        at org.apache.spark.deploy.SparkSubmitArguments.validateArguments(SparkSubmitArguments.scala:252)
        at org.apache.spark.deploy.SparkSubmitArguments.<init>(SparkSubmitArguments.scala:120)
        at org.apache.spark.deploy.SparkSubmit$$anon$2$$anon$1.<init>(SparkSubmit.scala:907)
        at org.apache.spark.deploy.SparkSubmit$$anon$2.parseArguments(SparkSubmit.scala:907)
        at org.apache.spark.deploy.SparkSubmit.doSubmit(SparkSubmit.scala:81)
        at org.apache.spark.deploy.SparkSubmit$$anon$2.doSubmit(SparkSubmit.scala:920)
        at org.apache.spark.deploy.SparkSubmit$.main(SparkSubmit.scala:929)
        at org.apache.spark.deploy.SparkSubmit.main(SparkSubmit.scala)

Please advise if killing submissions against a Kubernetes cluster.
