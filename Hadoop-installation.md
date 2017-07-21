### Install Java

Install Java and check the version:

```
sudo apt-get install oracle-java8-jdk
java -version
```



***
### Install Hadoop

I followed the instructions from http://www.widriksson.com/raspberry-pi-hadoop-cluster

Download the latest Hadoop binary from http://hadoop.apache.org/releases.html
and test the tarball checksum using SHA-256:

```
wget http://apache.hippo.nl/hadoop/common/hadoop-2.8.0/hadoop-2.8.0.tar.gz
shasum -a 256 hadoop-2.8.0.tar.gz
```

Extract the tarball:

```
sudo tar -xvzf hadoop-2.8.0.tar.gz -C /opt/  
cd /opt
sudo chown -R hduser:hadoop hadoop-2.8.0/  
```

Add the following lines at the end of `~/.bashrc`

```
export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")
export HADOOP_HOME=/opt/hadoop-2.8.0
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
export YARN_CONF_DIR=$HADOOP_HOME/etc/hadoop
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

and try running:

```
hadoop version
```



***
### Configure Hadoop

I followed the instructions from https://developer.ibm.com/recipes/tutorials/building-a-hadoop-cluster-with-raspberry-pi/ and https://dqydj.com/raspberry-pi-hadoop-cluster-apache-spark-yarn/

The following files should be modified on the master node. The configuration will be shared with the other nodes afterwards using rsync.

Configure Hadoop environment variables in `/opt/hadoop-2.8.0/etc/hadoop/hadoop-env.sh`:

```
# The java implementation to use. Required.
export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")

# The maximum amount of heap to use, in MB. Default is 1000.
export HADOOP_HEAPSIZE=250
```

Edit `/opt/hadoop-2.8.0/etc/hadoop/core-site.xml`:

```
<configuration>
  <property>
    <name>hadoop.tmp.dir</name>
    <value>/hdfs/tmp</value>
  </property>
  <property>
    <name>fs.default.name</name>
    <value>hdfs://hadoop-master:54310</value>
  </property>
</configuration>
```

Edit `/opt/hadoop-2.8.0/etc/hadoop/mapred-site.xml`:

```
<configuration>
  <property>
    <name>mapred.job.tracker</name>
    <value>hadoop-master:54311</value>
  </property>
  <property>
    <name>mapred.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

Edit `/opt/hadoop-2.8.0/etc/hadoop/hdfs-site.xml`:

```
<configuration>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/hdfs/tmp/datanode</value>
    <final>true</final>
  </property>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>/hdfs/tmp/namenode</value>
    <final>true</final>
  </property>
  <property>
    <name>dfs.namenode.http-address</name>
    <value>hadoop-master:50070</value>
  </property>
  <property>
    <name>dfs.replication</name>
    <value>3</value>
  </property>
</configuration>
```

Specify the following settings in `/opt/hadoop-2.8.0/etc/hadoop/yarn-site.xml`. The maximum memory is 1GB and we want to leave 1 (out of 4 cores) to the operation system.

````
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.nodemanager.resource.cpu-vcores</name>
    <value>3</value>
  </property>
  <property>
    <name>yarn.nodemanager.resource.memory-mb</name>
    <value>1024</value>
  </property>
  <property>
    <name>yarn.scheduler.minimum-allocation-mb</name>
    <value>128</value>
  </property>
  <property>
    <name>yarn.scheduler.maximum-allocation-mb</name>
    <value>1024</value>
  </property>
  <property>
    <name>yarn.scheduler.minimum-allocation-vcores</name>
    <value>1</value>
  </property>
  <property>
    <name>yarn.scheduler.maximum-allocation-vcores</name>
    <value>3</value>
  </property>
  <property>
   <name>yarn.nodemanager.vmem-check-enabled</name>
   <value>false</value>
   <description>Whether virtual memory limits will be enforced for containers</description>
  </property>
  <property>
   <name>yarn.nodemanager.vmem-pmem-ratio</name>
   <value>4</value>
   <description>Ratio between virtual memory to physical memory when setting memory limits for containers</description>
  </property>
  
  <property>
    <name>yarn.resourcemanager.resource-tracker.address</name>
    <value>hadoop-master:8025</value>
  </property>
  <property>
    <name>yarn.resourcemanager.scheduler.address</name>
    <value>hadoop-master:8035</value>
  </property>
  <property>
    <name>yarn.resourcemanager.address</name>
    <value>hadoop-master:8050</value>
  </property>
</configuration>
````

Change the maximum AM resource percent settings in `/opt/hadoop-2.8.0/etc/hadoop/`. The default value of 0.1 is too small because 10% of 2GB (we have two workers with 1GB memory each) is less than 896MB memory required by the application master (896MB is the sum of 512MB we requested and the minimum overhead of 384MB).

```
  <property>
    <name>yarn.scheduler.capacity.maximum-am-resource-percent</name>
    <value>0.5</value>
    <description>
      Maximum percent of resources in the cluster which can be used to run
      application masters i.e. controls number of concurrent running
      applications.
    </description>
  </property>
```

Edit `/opt/hadoop-2.8.0/etc/hadoop/slaves`:

```
hadoop-slave-1
hadoop-slave-2
```

Share the configuration with the other nodes. First install rsync on all nodes.

```
sudo apt-get -y install rsync
```

Synchronize the hadoop directory from the master node:

```
rsync -avxP /opt/hadoop-2.8.0/ hduser@192.168.50.11:/opt/hadoop-2.8.0/
rsync -avxP /opt/hadoop-2.8.0/ hduser@192.168.50.12:/opt/hadoop-2.8.0/
```



***
### Create HDFS file system

Create HDFS file system on all nodes:
```
sudo mkdir -p /hdfs/tmp
sudo chown hduser:hadoop /hdfs/tmp
sudo chmod 750 /hdfs/tmp
hdfs namenode -format
```



***
### Start services

Start services on the master node:

```
/opt/hadoop-2.8.0/sbin/start-dfs.sh
/opt/hadoop-2.8.0/sbin/start-yarn.sh
```

and check that everything is running:

```
jps
hdfs dfsadmin -report
```

The available space should correspond to both data nodes in total:

```
hadoop fs -df -h
```

Browse the resource manager (YARN) web interface:

```
sudo apt-get install lynx
lynx http://192.168.50.1:8088/
```

Browse the HDFS name node web interface:

```
192.168.50.1:50070
```


***
### Run a test

Create a test directory in HDFS and upload a file there:
```
hadoop fs -mkdir hdfs://master:54310/testdir/
hadoop fs -df -h
hadoop fs -mkdir hdfs://hadoop-master:54310/testdir/
hadoop fs -copyFromLocal /opt/hadoop-2.8.0/LICENSE.txt hdfs://hadoop-master:54310/testdir/license.txt
hadoop fs -ls hdfs://hadoop-master:54310/testdir/
```

Check the status of the test directory:

```
hdfs fsck /testdir/ -files -blocks -racks
```

The following example is taken from
https://hadoop.apache.org/docs/r2.8.0/hadoop-project-dist/hadoop-common/SingleCluster.html

```
hdfs dfs -mkdir /user
hdfs dfs -mkdir /user/hduser
hdfs dfs -put /opt/hadoop-2.8.0/etc/hadoop input
hadoop jar /opt/hadoop-2.8.0/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.8.0.jar grep input output 'dfs[a-z.]+'
hdfs dfs -cat output/*
```