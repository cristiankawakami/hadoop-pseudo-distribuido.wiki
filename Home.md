**A instalação foi realizada utilizando Ubuntu 20.04, Hadoop 3.2.2, Java 8**

### Acessar terminal
* sudo apt-get install ssh pdsh wget vim openjdk-8-jdk
* cd /opt
* wget https://downloads.apache.org/hadoop/common/hadoop-3.2.2/hadoop-3.2.2.tar.gz
* sudo tar -zxvf hadoop-3.2.2.tar.gz
* sudo mv hadoop-3.2.2 hadoop
* sudo mv hadoop /usr/local/
* cd /usr/local/hadoop
* vim etc/hadoop/hadoop-env.sh
  > export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/
* vim ~/.bashrc
  > `#JDK`<br />
    `export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/`<br />
    `export PATH=$JAVA_HOME/bin:$PATH`<br /><br />
    `#PDSH`<br />
    `export PDSH_RCMD_TYPE=ssh`
* source ~/.bashrc
* bin/hadoop
  * será mostrado as configurações do hadoop
* vim etc/hadoop/core-site.xml
  inserir as propriedades entre as tags `<configuration></configuration>`<br />
  `<property>`<br />
  &nbsp; &nbsp;`<name>fs.defaultFS</name>`<br />
   &nbsp; &nbsp;`<value>hdfs://localhost:9000</value>`<br />
  `</property>`
* vim etc/hadoop/hdfs-site.xml
  inserir as propriedades entre as tags `<configuration></configuration>`<br />
  `<property>`<br />
  &nbsp; &nbsp;`<name>dfs.replication</name>`<br />
   &nbsp; &nbsp;`<value>1</value>`<br />
  `</property>`
* vim etc/hadoop/mapred-site.xml
  inserir as propriedades entre as tags `<configuration></configuration>`<br />
  `<property>`<br />
   &nbsp; &nbsp;`<name>mapreduce.framework.name</name>`<br />
   &nbsp; &nbsp;`<value>yarn</value>`<br />
  `</property>`<br />
  `<property>`<br />
   &nbsp; &nbsp;`<name>mapreduce.application.classpath</name>`<br />
   &nbsp; &nbsp;`<value>$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/*:$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/lib/*</value>`<br />
  `</property>`
* vim etc/hadoop/yarn-site.xml
  inserir as propriedades entre as tags `<configuration></configuration>`<br />
  `<property>`<br />
   &nbsp; &nbsp;`<name>yarn.nodemanager.aux-services</name>`<br />
   &nbsp; &nbsp;`<value>mapreduce_shuffle</value>`<br />
  `</property>`<br />
  `<property>`<br />
   &nbsp; &nbsp;`<name>yarn.nodemanager.env-whitelist</name>`<br />
   &nbsp; &nbsp;`<value>AVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME</value>`<br />
  `</property>`
* ssh localhost
* ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
* cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
* chmod 0600 ~/.ssh/authorized_keys
* cd /usr/local/hadoop/
* bin/hdfs namenode -format
* sbin/start-dfs.sh
* Acessar o namenode pelo endereço http://localhost:9870/
* bin/hdfs dfs -mkdir /user
* bin/hdfs dfs -mkdir /user/<username> (mesmo nome do usuário do servidor)
* bin/hdfs dfs -mkdir input
* bin/hdfs dfs -put etc/hadoop/*.xml input
* sbin/start-yarn.sh
* bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-3.2.2.jar grep input output 'dfs[a-z.]+'
* bin/hdfs dfs -get output output
* bin/hdfs dfs -cat output/*
* Acessar o Resource Manager pelo endereço http://localhost:8088/