- General Purpose Cluster Computing Framework
- Libraries that provide high level APIs
  - Structured Streaming
  - Machine Learning
  - Graph Processing
  - SQL
- Structured APIs
  - Datasets
  - DataFrames
  - RDDs
- Low level APIs 
  - RDD
  - Distributed Variables
    - Broadcast variables
    - Accumulator
- Spark is a Computing Engine, not a storage system. Spark can be used with a wide variety of persistent storage systems, including cloud storage systems. Spark focuses on performing computations over data regardless of where it resides.
- Hadoop in comparison is both a storage system (HDFS) and a computing system (MapReduce). This makes it harder to write applications that access data stored outside of HDFS.
- A Spark application consists of 
  - A Driver process 
  - A set of Executor processes
- Driver process is responsible for
  - User interaction
  - Work distribution across executor processes
  - Result aggregation
- A Cluster Manager is required to manage physical machines and allocate resources to Spark Applications. Three Cluster Managers are supported by Spark
  - Spark Standalone Cluster Manager
  - YARN
  - Mesos
- Partitions - To allows Executors to perform work in parallel, Spark breaks up data into chunks known as Partitions. DataFrame’s partitions represent how the data is physically distributed across your cluster of machines during execution. If you have one partition, Spark will only have a parallelism of one even if you have thousands of executors. If you have many partitions, but only one executor Spark will still only have a parallelism of one because there is only one computation resource.
- Two types of transformations 
  - Narrow Transformations - each input partition will contribute to zero or one output partition
  - Wide Transformations - each input partition will contribute to more than one output partition. This is also referred to as Shuffle where Spark exchanges partitions across cluster.
- Lazy Evaluation - Lazy evaluation means that Spark will wait until the very last moment to execute the graph of computation instructions. In Spark, instead of modifying the data immediately when we express some operation, we build up
a plan of transformations that we would like to apply to our source data. Spark, by waiting until the last minute to
execute the code, will compile this plan from your raw, DataFrame transformations, to an efficient physical plan that
will run as efficiently as possible across the cluster.
- Action - Transformations allow us to build up our logical transformation plan. To trigger the computation, we run an action. An action instructs Spark to compute a result from a series of transformations.

## Spark Execution Model
- Create a DAG of computations on underling data held in RDDs, required so that all data required for an operation is available on a single node.
- Create a logical execution plan for DAG
- Create a physical execution plan 
- Schedule and execute individual tasks


A Spark Job is translated into a sequence of stages, each stage is comprised of multiple tasks that can be executed in parallel.
- Task = Data + Computation

- Shuffle - redistribute data among partitions
- Try and avoid Shuffle by applying partial aggregations
- Default Shuffle is pull based, intermediate data is written to a set a files which are consumed by next stage

## Spark Application Design Considerations
- Ensure enough partitions for concurrency
- Minimize memory consumption (esp during sorts and large keys in groupBy operations)
- Minimize the amount of data shuffled
- Know standard Spark library

## Spark Properties
1. Set directly on SparkConf in code
2. Pass as command line flags
3. Read from a properties file `conf/spark-defaults.conf`