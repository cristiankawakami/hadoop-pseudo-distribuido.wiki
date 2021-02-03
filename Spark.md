Acessar diretório opt
* > cd /opt

Baixar, extrair e renomear o diretório do Spark
* > wget https://www.apache.org/dyn/closer.lua/spark/spark-3.0.1/spark-3.0.1-bin-hadoop3.2.tgz
* > tar -zxvf spark-3.0.1-bin-hadoop3.2.tgz
* > mv spark-3.0.1-bin-hadoop3.2 spark

Iniciar o master
* > sbin/start-master.sh

Iniciar workers
* > sbin/start-slave.sh spark://localhost:8080

Copiar um arquivo teste para o diretório example
* > bin/hdfs dfs -put /home/chrys/teste.csv example

Acessar Shell do Spark
* > spark-shell

Mapeamento do arquivo na RDD1
* > var test = sc.textFile("hdfs://localhost:9000/user/chrys/example/teste.csv")

Coloca as palavras do arquivo em um array
* > test.collect()

Realiza o mapeamento das palavras através de (key,value)
* > var map = sc.textFile("hdfs://localhost:9000/user/chrys/example/teste.csv").flatMap(line => line.split(" ")).map(word => (word,1));

Realiza a redução das palavras (hadoop(1), research(1), analyst(1), data(1), science(2))
* > var counts = map.reduceByKey(_+_);

Envia os dados reduzidos para o diretório output1, com o resultado particionado em dois arquivos
* >  counts.saveAsTextFile("hdfs://localhost:9000/user/chrys/example/output1");

Criar coleção dias da semana
* > val PCRDD = spark.sparkContext.parallelize(Array("Monday","Tuesday","Wednesday","Thursday","Friday","Saturday"),2);