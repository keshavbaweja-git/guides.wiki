Cluster - a collection of EC2 nodes
- Master node
- Core nodes (host HDFS + run tasks)
- Task nodes (compute nodes, don't host HDFS, only run tasks)

Submitting work to a cluster - 
- Transient cluster - entire job definition is specified as function steps while creating Transient cluster
- Long running cluster
  - EMR console. EMR API, AWS CLI
  - ssh into master nodes and other cluster nodes as required, submit jobs using software installed

Cluster lifecycle - 
1. EMR provisions EC2 instances as per specs using default AMI or custom AMI provided
2. EMR runs bootstrap actions specified on each instance, these can be used to install custom applications required
3. EMR installs native EMR application stack.
4. Cluster in now in RUNNING state. It starts executing function steps specified at cluster creation, User can connect to cluster and submit additional steps.
5. Cluster in now in WAITING state. It configured for auto-termination, the cluster auto terminates after execution of last function step.

Storage- 
1. HDFS on Core nodes, ephemeral storage which is lost when cluster terminates, suited for intermediate data
2. EMRFS on S3, permanent storage for data input and output
3. Local filesystem on disk attached to cluster nodes, instance store, ephemeral storage.

Cluster resource management - 
- YARN is used for cluster resource management
- EMR also installs an agent on nodes to manage YARN components
- Master node and core nodes are not run on Spot instances, EMR relies on YARN "node labels" for this

Amazon EMR Studio
- Fully managed extension of Jupyter notebook that runs against an EMR cluster
- SSO to EMR Studio with an IDP configured in AWS
- EMR Studio is limited to access resources in specified VPC and subnets
- Launch clusters, submit jobs using Python, Py Spark, Spark Scala, Spark SQL
- Track and debug jobs using Spark UI/History server, Tez UI, YARN timeline server 
- Persist and share notebooks
- Scheduled execution of parameterized notebooks using Apache Airflow or Amazon Managed Worflow for Apache Airflow

Amazon EMR Notebook
- Jupyter Notebook and JupyterLab interface to AWM EMR
- Create a Notebook from within EMR console

Plan and Configure cluster
- Launch EMR cluster in the same region in which data is hosted on S3, this avoid cross region data transfer charges.
- SSH key pair used to connect to cluster should be created in the same region as cluster itself


Getting data into EMR cluster
- S3, EMR can read input data from S3 and write logs and output data back into it.
- EMR can be configured for multipart upload to S3
- When multipart upload is enabled, also enable deletion of failed multipart uploads after a configured interval
- Distributed Cache - a feature of Hadoop that allows caching of files on core/master node(s). Can be configured at cluster creation time.
- DynamoDB - EMR has built in support for import and export of data from/to DynamoDB
- DirectConnect - Connect on premises infrastructure directly to AWS infrastructure for a secure and faster data transfer
- Import/Export - Use Snowball or SnowMobile to transfer large amounts of data into AWS

Security Configuration
1. Data encryption
2. Kerberos authentication
3. S3 authorization for EMRFS

Once a security configuration has been created, it can be associated with any number of EMR clusters.

S3 Data Encryption
1. SSE-S3
2. SSE-KMS
3. CSE-KMS
4. CSE-Custom (Specify S3 bucket that holds custom key provider jar file)

Local Data Encryption
1. AWS KMS, with this option encryption of EBS root device and storage volume can be enabled.
2. Custom (Specify S3 bucket that holds custom key provider jar file)

In transit encryption
1. PEM (Specify S3 bucket that holds an archive containing the pem certificate and certificate chain)
2. Custom (Specify S3 bucket that holds custom key provider jar file)

    
















