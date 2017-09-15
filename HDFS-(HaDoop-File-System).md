- 하둡버젼 : 1.1.2

- JDK : 1.7.0_21

 

# 1 . SSH서버와 Rsync 를 설치합니다.

`$ sudo apt-get install ssh`

`$ sudo apt-get install rsync`


2. 하둡을 설치합니다.

http://apache.mirror.cdnetworks.com/hadoop/common/

hadoop-1.1.2-bin.tar.gz 를 다운받고 압축을 풀어줍니다.


3. 하둡을 저장할 디렉토리를 만들고 위치를 옮겨줍니다.

$ mkdir /home/dnon/hadoop

$ mv hadoop-1.1.2 /home/dnon/hadoop/


4. 하둡 환경변수를 추가해줍니다.

- profile 파일에 아래와 같은 내용을 추가합니다.

- cd

- $ vi .profile

export HADOOP_HOME=/home/dnon/hadoop/hadoop-1.1.2
export PATH=${PATH}:${HADOOP_HOME}/bin

export HADOOP_HOME_WARN_SUPPRESS="TRUE"

- profile에 내용을 추가하였으면 내용을 적용시킬 차례입니다.

- $ source .profile


5. 하둡환경설정 파일에 아래 내용을 추가합니다.

- $ vi $HADOOP_HOME/conf/hadoop-env.sh

export JAVA_HOME=/usr/lib/jvm/jdk1.7.0_21

export HADOOP_HOME=/home/dnon/hadoop/hadoop-1.1.2

export HADOOP_LOG_DIR=${HADOOP_HOME}/log

export HADOOP_HOME_WARN_SUPPRESS="TRUE"


6. SSH 암호키 생성및 복사합니다.

- 우선 루트로 이동합니다.

- 암호키를 생성합니다.

- 공개키를 복사합니다.

- SSH 접속 테스트를 합니다.

$ cd

$ ssh-keygen -t dsa

ksh@ksh-550P5C-550P7C:/$ sudo ssh-keygen -t dsa -P ""

[sudo] ksh의 암호: 
Generating public/private dsa key pair.
Enter file in which to save the key (/root/.ssh/id_dsa): 
Created directory '/root/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /root/.ssh/id_dsa.
Your public key has been saved in /root/.ssh/id_dsa.pub.
The key fingerprint is:
SHA256:8AmVdjYeJBTSgcXRsw41MTx86yersnz9xM6XBxjkjuQ root@ksh-550P5C-550P7C
The key's randomart image is:
+---[DSA 1024]----+
|      .*OX+.     |
|      .o=.&.o    |
|      o. = @ .   |
|       +..+ +    |
|        S= + o   |
|          E =.o  |
|           . +o..|
|       .. . o+ .o|
|        o+.. .+..|
+----[SHA256]-----+


$ cd .ssh

$ cat id_dsa.pub >> authorized_keys

$ ssh localhost


7. HDFS설정파일과 MAPREDUCE 설정파일을 수정합니다.

- $ cd $HADOOP_HOME/conf


- $ vi core-site.xml

- 아래 내용을 추가합니다.

  <property>
      <name>fs.default.name</name>
      <value>hdfs://localhost:9000</value>
  </property>

  <property>
      <name>hadoop.tmp.dir</name>
      <value>/home/dnon/hadoop/hadoop-1.1.2-${user.name}</value>
  </property>


- $vi hdfs-site.xml

- 아래 내용을 추가합니다.

  <property>
    <name>dfs.name.dir</name>
    <value>/home/dnon/hadoop/hadoop-1.1.2/dfs/name</value>
  </property>

  <property>
    <name>dfs.name.edits.dir</name>
    <value>${dfs.name.dir}</value>
  </property>

  <property>
    <name>dfs.data.dir</name>
    <value>/home/dnon/hadoop/hadoop-1.1.2/dfs/data</value>
  </property>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>


- $ vi mapred-site.xml

  <property>
    <name>mapred.job.tracker</name>
    <value>localhost:9001</value>
  </property>
  <property>
    <name>mapred.local.dir</name>
    <value>${hadoop.tmp.dir}/mapred/local</value>
  </property>

  <property>
    <name>mapred.system.dir</name>
    <value>${hadoop.tmp.dir}/mapred/system</value>
  </property>


8. 하둡을 실행해봅니다.

- 하둡을 실행합니다.

$ $HADOOP_HOME/bin/hadoop namenode -format

$ $HADOOP_HOME/bin/start-all.sh


- 하둡이 잘 올라갔는지 확인합니다.

$ jps

NameNode

Jps

JobTracker

DataNode

SecondaryNameNode

TaskTracker


9. 하둡을 테스트합니다.

- 하둡파일시스템에 input 이라는 디렉토리를 생성합니다.

- 생성한 input 디렉토리에 CHANGES.txt 파일을 복사합니다.

- CHANGES.txt 파일을 대상으로 단어수체크 예제를 실행시켜 봅니다.

- 결과를 확인해봅니다.

$ cd $HADOOP_HOME

$ hadoop fs -mkdir input

$ hadoop fs -put CHANGES.txt input/

$ hadoop fs -ls input/

$ bin/hadoop jar hadoop-examples-1.1.2.jar wordcount input output

$ hadoop fs -cat output/part-r-00000
