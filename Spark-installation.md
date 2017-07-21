### Install Spark

I followed the instructions from https://sites.google.com/a/complexsys.info/scattershot/home/configuring-apache-spark-on-raspbery-pi-2-3-clusters

Download Spark from https://spark.apache.org/downloads.html

```
wget https://d3kbcqa49mib13.cloudfront.net/spark-2.2.0-bin-hadoop2.7.tgz
sudo tar -xvzf spark-2.2.0-bin-hadoop2.7.tgz -C /opt/
sudo chown -R hduser:hadoop /opt/spark-2.2.0-bin-hadoop2.7
```



***
### Configure Spark

Create a configuration file `/opt/spark-2.2.0-bin-hadoop2.7/conf/spark-env.sh` with the following settings:

```
SPARK_MASTER_IP=192.168.50.1
SPARK_EXECUTOR_MEMORY=512m
SPARK_DRIVER_MEMORY=512m
SPARK_WORKER_MEMORY=512m
SPARK_DAEMON_MEMORY=512m

SPARK_CONF_DIR=/opt/spark-2.2.0-bin-hadoop2.7/conf
```

and make it executable.

```
chmod 755 /opt/spark-2.2.0-bin-hadoop2.7/conf/spark-env.sh
```

Specify the slaves in `/opt/spark-2.2.0-bin-hadoop2.7/conf/slaves`:

```
hadoop-slave-1
hadoop-slave-2
```

Create a configuration file `/opt/spark-2.2.0-bin-hadoop2.7/conf/metrics.properties` with the following settings:

```
spark.yarn.am.memory 256m
```

From the slaves, use scp to copy the Spark directory from the master node and change the ownership:

```
sudo scp -r hduser@192.168.50.1:/opt/spark-2.2.0-bin-hadoop2.7 /opt/.
sudo chown -R hduser:hadoop /opt/spark-2.2.0-bin-hadoop2.7
```



***
### Start Spark

Start Spark:

```
/opt/spark-2.2.0-bin-hadoop2.7/sbin/start-all.sh
```

Open the Spark UI:

```
lynx http://192.168.50.1:8080/
```



***
### Run a test

I followed the examples from https://darrenjw2.wordpress.com/2015/04/17/installing-apache-spark-on-a-raspberry-pi-2/

From the `/opt/spark-2.2.0-bin-hadoop2.7` directory, try the pi approximation example in the stand-alone mode:

```
bin/run-example SparkPi 10
```

Test that Spark shell works:

```
bin/spark-shell
```

and type:

```
sc.textFile("README.md").count
```

Try also the pySpark shell:

```
bin/pyspark
```

and type:

```
sc.textFile("README.md").count()
```

The next step is to try running on the whole cluster using Yarn:

```
./bin/spark-submit --class org.apache.spark.examples.SparkPi \
    --master yarn \
    --deploy-mode cluster \
    --executor-memory 512m \
    --executor-cores 3 \
    --num-executors 1
    --queue default \
    examples/jars/spark-examples_2.11-2.2.0.jar \
    10
```