Setup secure Kafka_new
[Setup Kafka kraft MirrorMaker2 with Kerberos](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/Setup-secure-Kafka_new#setup-kafka-kraft-mirrormaker2-with-kerberos)
[Kafka authorization using ACLs](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/Setup-secure-Kafka_new#kafka-authorization-using-acls)
[REFERENCE LINKS:](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/Setup-secure-Kafka_new#reference-links)
[CURRENT ACLS:](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/Setup-secure-Kafka_new#current-acls)
1. Download kafka

From: https://kafka.apache.org/downloads

wget https://apachemirror.wuchna.com/kafka/2.13-3.5.1/kafka_2.13-3.5.1.tgz
2. Extract kafka

 tar xzf  kafka_2.13-3.5.1.tgz
3. Open the kafka folder. All kafka commands should be run in this kafka folder only:

cd kafka_2.13-3.5.1
mkdir kafka-secure && mv kafka_2.13-3.5.1 kafka-secure
Note:"Change the folder 'kafka_2.13-3.5.1' to 'kafka-secure' so that our path will be 'Kafka/kafka-secure/'."
4. Kafka cluster configuration

If you go to config/kraft folder inside the kraft directory, you will see a file called server.properties. This is a sample file which is provided by kafka, to show how kafka can be started without zookeeper
Create 3 new files from server.properties. This is because we will be creating a 3-node cluster

cd config/kraft
cp server.properties server1.properties
cp server.properties server2.properties
cp server.properties server3.properties
5. In server1.properties, modify the following properties. Please keep the other properties as is.

process.roles=broker,controller

node.id=1
port=6092

controller.quorum.voters=1@uat-kafka.pvt.ccilindia.com:16092,2@uat-kafka.pvt.ccilindia.com:16093,3@uat-kafka.pvt.ccilindia.com:16094

listeners=BROKER://uat-kafka.pvt.ccilindia.com:6092,CONTROLLER://uat-kafka.pvt.ccilindia.com:16092

inter.broker.listener.name=BROKER

controller.listener.names=CONTROLLER

listener.security.protocol.map=CONTROLLER:SASL_PLAINTEXT,SASL_PLAINTEXT:SASL_PLAINTET
sasl.enabled.mechanisms=GSSAPI
sasl.mechanism.inter.broker.protocol=GSSAPI
sasl.kerberos.service.name=kafkabroker
super.users=User:kafkabroker
allow.everyone.if.no.acl.found=true
sasl.kerberos.principal.to.local.rules=RULE:[1:$1@$0](.*@PVT.CCILINDIA.COM)s/@.*//,DEFAULT
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
acl.authorizer.group=authorizer
acl.authorizer.prefix=true


log.dirs=/Kafka/server1/kraft-combined-logs
Explained what these properties do:

node.id: This will act as the node Id in the cluster. This will help us identify which broker this is. It will also help us identify which kraft controller node this is.

controller.quorum.voters: This is used to indicate all the kraft controllers which are available. Here we are indicating that we will have 3 kraft controller nodes running on ports 16092, 16093 and 16094

listeners: Here we indicate that the broker will use port 9092 and the kraft controller will use port 16092

listener.security.protocol.map: Here the connection security details are added

process.roles: A node can act as a broker or controller or both. Here we are indicating that this node can be both a kafka broker and a kraft controller node.

inter.broker.listener.name: Here the broker listener name is set to PLAINTEXT

controller.listener.names: Here the controller listener name is set to CONTROLLER

log.dirs: This is the absolute path to the directory where Kafka will store its log files. In this example, Kafka will store its logs in the directory

sasl.enabled.mechanisms=GSSAPI: (Generic Security Services Application Program Interface) is enabled as one of the SASL (Simple Authentication and Security Layer) mechanisms. GSSAPI is used for authentication.

sasl.mechanism.inter.broker.protocol=GSSAPI: GSSAPI is also used as the SASL mechanism for inter-broker communication. It means Kafka brokers use GSSAPI for secure communication between themselves.

sasl.kerberos.service.name=kafkabroker: The Kerberos service name to "kafkabroker." Kerberos is a network authentication protocol, and this configuration identifies Kafka as a service with this name.

super.users=User:kafkabroker: A "super user" named "kafkabroker." Super users typically have elevated privileges in Kafka, allowing them to perform administrative tasks.

allow.everyone.if.no.acl.found=true: if no Access Control Lists (ACLs) are found (ACLs define who has access to Kafka topics and resources), then access is granted to everyone. It's a permissive setting that allows access if no specific restrictions are defined.

sasl.kerberos.principal.to.local.rules=RULE:[1:$1@$0](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/*@PVT.CCILINDIA.COM)s/@.*//,DEFAULT: A rules for translating Kerberos principals into Kafka usernames. It uses regular expressions to map Kerberos principal names to Kafka usernames. In this case, it appears to strip the realm information from the principal name.

Screenshot__30_

Note: Similarly, we can configure for Server2.properties and Server3.properties We can also refer Above image.**

6. "Please inform the Kerberos administrator to create a user, set the principal for the KDC (Key Distribution Center) server, and place all the keytab files in a separate 'krb5' folder within the '/Kafka/kafka-secure' directory, and generate the credential cache (cc) file for the user." to create the cc file please refer below link:(https://gitlab.ccilindia.net/commonlibs/artifactrepo/-/wikis/Developer/Generate-Credential-Cache-(CC)-files-on-Desktop)

Note: The Kerberos keytab file contains long-term security keys (or key material) for Kafka brokers and clients. These keys are used to authenticate and establish secure communication between Kafka components. Setting up the keytab file is an essential step in securing your Kafka cluster.

For configuration, please refer to the files below for the correct settings as they are

7. client.properties

sasl.mechanism=GSSAPI
security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker
sasl.jaas.config=com.sun.security.auth.module.Krb5LoginModule required \
    useTicketCache=true;
Note: You can also refer to below image configuration.Screenshot__32_

8. consumer.properties

bootstrap.servers=uat-kafka.pvt.ccilindia.com:6092
asl.mechanism=GSSAPI
security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker
sasl.jaas.config=com.sun.security.auth.module.Krb5LoginModule required \
   useTicketCache=true;
Note: You can also refer to the below configuration.

Screenshot__37_

9. jaas.conf

KafkaServer {
    com.sun.security.auth.module.Krb5LoginModule required debug=true
    useKeyTab=true
    storeKey=true
    keyTab="/Kafka/kafka-secure/krb5/kafkabroker.keytab"
    principal="kafkabroker/ddr-kafka.pvt.ccilindia.com@PVT.CCILINDIA.COM";
};
KafkaClient {
    com.sun.security.auth.module.Krb5LoginModule required debug=true
    useKeyTab=true
    storeKey=true
    useTicketCache=false
    keyTab="/Kafka/kafka-secure/krb5/kafkabroker.keytab"
    principal="kafkabroker/ddr-kafka.pvt.ccilindia.com@PVT.CCILINDIA.COM";
};
Note: You can also refer to below image configuration.

Screenshot__34_

Note: Change the path accordengly keyTab="/Kafka/kafka-secure/krb5/zookeeper.keytab"

10. producer.properties

bootstrap.servers=nuat-kafka.pvt.ccilindia.com:6092
compression.type=none
sasl.mechanism=GSSAPI
security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker
sasl.jaas.config=com.sun.security.auth.module.Krb5LoginModule required \
    useTicketCache=true;
Note: You can also refer to below image configuration.

Screenshot__11_

11.Kafka cluster id creation and log directory setup

First we need to create kafka cluster id before starting the servers. This can be done using the following command:

./bin/kafka-storage.sh random-uuid
Note down the uuid that comes after running the above statement.

./bin/kafka-storage.sh random-uuid
 9dJzdGvfTPaCY4e8klXaDQ
Next we need to format all the storage directories. This is basically the directory that we put in log.dirs property.

This can be done with the following command:

./bin/kafka-storage.sh format -t <uuid> -c <server_config_location>
Replace with the uuid that you got in the previous step. Replace <server_config_location> with the server property files

12. For Server 1:

./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server1.properties
13. For Server 2:

./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server2.properties
14. For Server 3:

./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server3.properties
This is the result that you get when you run the 3 commands

$ ./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server1.properties
Formatting /tmp/server1/kraft-combined-logs
$ ./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ./config/kraft/server2.properties
Formatting /tmp/server2/kraft-combined-logs
$ ./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server3.properties
Formatting /tmp/server3/kraft-combined-logs
15. Starting the kafka servers

The kafka servers can be started in daemon mode using the following commands:

16. First setup the heap properties

export KAFKA_HEAP_OPTS="-Xmx200M -Xms100M"
Here we are giving a very small max heap of 200M since we are running all the servers in a single local machine. If we have bigger servers we can give heap size of 1GB or Above.

17. Start Server 1:

export KAFKA_OPTS="-Dcom.sun.management.jmxremote.authenticate=false -Djava.security.krb5.conf=/Kafka/kafka-secure/krb5/krb5.conf -Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf";  nohup ./kafka-server-start.sh -daemon ../config/kraft/server1.properties &
18. Start Server 2:

export KAFKA_OPTS="-Dcom.sun.management.jmxremote.authenticate=false -Djava.security.krb5.conf=/Kafka/kafka-secure/krb5/krb5.conf -Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf";  nohup ./kafka-server-start.sh -daemon ../config/kraft/server2.properties &
19. Start Server 3:

export KAFKA_OPTS="-Dcom.sun.management.jmxremote.authenticate=false -Djava.security.krb5.conf=/Kafka/kafka-secure/krb5/krb5.conf -Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf";  nohup ./kafka-server-start.sh -daemon ../config/kraft/server3.properties &
20. To check whether server is up or not execute the command:

netstat -an | grep {portnumber}
b. To stop kafka server

./kafka-server-stop.sh -daemon ../config/kraft/server3.properties
21. This is used to obtain a Kerberos ticket for the user kafkabroker on the host ddr-kafka.pvt.ccilindia.com` :

kinit -c /Kafka/kafka-secure/krb5/krb5cc_producer1 -k -t /Kafka/kafka-secure/krb5/kafkabroker.keytab kafkabroker/ddr-kafka.pvt.ccilindia.com@PVT.CCILINDIA.COM
23.Create a kafka topic

The topic can be created using the following command:

./kafka-topics.sh --command-config ../config/producer.properties --create --topic your_topic_name_here --partitions 3 --replication-factor 3 --bootstrap-server UAT-kafka.pvt.ccilindia.com:6092
We are creating a topic with 3 partitions and 3 replicas since we have 3 nodes.

24. We can list the topics present in the cluster using the following command:

./kafka-topics.sh --command-config ../config/producer.properties --bootstrap-server UAT-kafka.pvt.ccilindia.com:6092 --list
25. We can describe the topics present in the cluster using the following command:

bin/kafka-topics.sh --bootstrap-server localhost:9093 --describe --topic your_topic_name_here
Running the above command gives the below result

$ bin/kafka-topics.sh --bootstrap-server localhost:9093 --describe --topic kraft-test
Topic: kraft-test       TopicId: vZKswHHlQk2mEOw0yzAGAA PartitionCount: 3       ReplicationFactor: 3    Configs: segment.bytes=1073741824
        Topic: kraft-test       Partition: 0    Leader: 3       Replicas: 3,2,1 Isr: 3,2,1
        Topic: kraft-test       Partition: 1    Leader: 2       Replicas: 2,3,1 Isr: 2,3,1
        Topic: kraft-test       Partition: 2    Leader: 2       Replicas: 2,3,1 Isr: 2,3,1
26. command to delete Kafka topic:

./kafka-topics.sh --command-config ../config/producer.properties --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --delete --topic your_topic_name_here
27. Commands for Kafka debugging on quorum:

export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-metadata-quorum.sh --command-config ../config/producer.properties --bootstrap-server  UAT-kafka:6092 describe --status
28. Producing and consuming data from kafka

a.Use the following command to start a kafka producer in the terminal

export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-producer.sh --producer.config ../config/producer.properties  --topic kraft-test --bootstrap-server uat-kafka.pvt.ccilindia.com:6092
b. In a different terminal, use the following command to start a kafka consumer

export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-consumer.sh --consumer.config ../config/consumer.properties  --topic kraft-test --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --from-beginning
29. In the producer terminal send a bunch of messages as shown below

export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-producer.sh --producer.config ../config/producer.properties  --topic kraft-test --bootstrap-server uat-kafka.pvt.ccilindia.com:6092
>message 1
>message 2
>message 3
>hello
>bye
30. In the consumer terminal, we would see the messages coming as shown below


export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-consumer.sh --consumer.config ../config/consumer.properties  --topic kraft-test --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --from-beginning                                                                       
message 1
message 2
message 3
hello
bye
Setup Kafka kraft MirrorMaker2 with Kerberos
Kafka MirrorMaker is a stand-alone tool for copying data between two Apache Kafka clusters. It is little more than a Kafka consumer and producer hooked together. Data will be read from topics in the origin cluster and written to a topic with the same name in the destination cluster.

STEP 1: Add the following cluster, security protocol and service name details in the connect-mirror-maker.properties file [Path: Kafka/kafka-secure/config ]

clusters = A, B

A.bootstrap.servers = uat-kafka.pvt.ccilindia.com:6092, uat-kafka.pvt.ccilindia.                                                                                        com:6093, uat-kafka.pvt.ccilindia.com:6094
B.bootstrap.servers = nuat-kafka.pvt.ccilindia.com:6092, nuat-kafka.pvt.ccilindi                                                                                        a.com:6093, nuat-kafka.pvt.ccilindia.com:6094

A->B.enabled = true
B->A.enabled = true


A->B.topics = .*
A->B.enabled = true
B->A.enabled = true
B->A.topics = .*

replication.factor=1

checkpoints.topic.replication.factor=1
heartbeats.topic.replication.factor=1
offset-syncs.topic.replication.factor=1

offset.storage.replication.factor=1
status.storage.replication.factor=1
config.storage.replication.factor=1

security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker
STEP 2: Run below command to start Mirrormaker

export KAFKA_OPTS="-Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf"; ./connect-mirror-maker.sh ../config/connect-mirror-maker.properties
SERVER:
export KAFKA_OPTS="-Djava.security.krb5.conf=/Kafka/kafka-secure/krb5/krb5.conf -Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf"; nohup ./kafka-server-start.sh ../config/server-1.properties &
PRODUCER:
export KRB5CCNAME=/home/kafka/krb5cc_auditdbdev;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-producer.sh --producer.config ../config/producer-kerb.properties --topic securekafkatesttopic --bootstrap-server uat-kafka.pvt.ccilindia.com:6092
CONSUMER:
export KRB5CCNAME=/home/kafka/krb5cc_auditdbdev;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-consumer.sh --consumer.config ../config/consumer-kerb.properties --topic securekafkatesttopic --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 -from-beginning
**Path to run commands: Kafka/kafka-secure/bin/
Path to view Server logs: Kafka/kafka-secure/logs/
Path to properties files: Kafka/kafka-secure/config/

Kafka authorization using ACLs
STEP 1: Access Control Lists (ACLs) provide important authorization controls for your Apache Kafka cluster data. It is important to set ACLs to give access of resources to the intended users.

Step 2: Add the below Properties in server1.properties server2.properties & server3.properties file for authorization using ACL

super.users=User:kafkabroker
allow.everyone.if.no.acl.found=false
sasl.kerberos.principal.to.local.rules=RULE:[1:$1@$0](.*@PVT.CCILINDIA.COM)s/@.*//,DEFAULT
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
STEP 3: Add file client.properties with the below properties to define properties for Kafka ACL as it uses super user which is keytab based whereas Producer and Consumer use Application users

sasl.mechanism=GSSAPI
security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker  
STEP 4: Run below commands to add ACLs.

To List ACL:
./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --list --topic securekafkatesttopic --group '*' --command-config /Kafka/kafka-secure/config/client.properties
To Add ACL:
./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --add --allow-principal User:auditdbdev --operation read --topic securekafkatesttopic --command-config /Kafka/kafka-secure/config/client.properties
[ to add WRITE permission ]

./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --add --allow-principal User:auditdbdev --operation write --topic securekafkatesttopic --command-config /Kafka/kafka-secure/config/client.properties
[ to add WRITE permission ]
Note: consumer will be failing unless "group" permissions have been given.

To Add ACLs for internal groups and topics:
./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --add --allow-principal User:auditdbdev --operation All --group 'applicationidasgroupname' --resource-pattern-type prefixed --command-config /Kafka/kafka-secure/config/client.properties
[ Set seperate acls for consumer groups using application id as group id using kafka streams ]

./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --add --allow-principal User:auditdbdev --operation All --topic topicprefix --resource-pattern-type prefixed --command-config /Kafka/kafka-secure/config/client.properties
[ topic prefix to be given as topic name to set permissions for internal topics ]
Note: It is recommended to use ACLs on prefixed resource pattern to configure control lists to allow client to manage all internal topics and consumer groups started with prefix as --resource-pattern-type prefixed.

To Remove ACL:
./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --remove --allow-principal User:auditdbdev --operation read --topic securekafkatesttopic --group '*' --command-config /Kafka/kafka-secure/config/client.properties
[ to remove READ permission ]

./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --remove --allow-principal User:auditdbdev --operation write --topic securekafkatesttopic --command-config /Kafka/kafka-secure/config/client.properties
[ to remove WRITE permission ]
REFERENCE LINKS:
https://docs.confluent.io/platform/current/kafka/authentication_sasl/authentication_sasl_gssapi.html
https://docs.confluent.io/platform/current/kafka/authorization.html#using-acls
CURRENT ACLS:
UatEnvironment: uat-kafka.pvt.ccilindia.com, PortNumbers: 6092,6093,6094
SuperUsers: kafkabroker

Please Refer bellow link

https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/CURRENT-ACLS
Setup secure Kafka_new
[Setup Kafka kraft MirrorMaker2 with Kerberos](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/Setup-secure-Kafka_new#setup-kafka-kraft-mirrormaker2-with-kerberos)
[Kafka authorization using ACLs](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/Setup-secure-Kafka_new#kafka-authorization-using-acls)
[REFERENCE LINKS:](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/Setup-secure-Kafka_new#reference-links)
[CURRENT ACLS:](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/Setup-secure-Kafka_new#current-acls)
1. Download kafka

From: https://kafka.apache.org/downloads

wget https://apachemirror.wuchna.com/kafka/2.13-3.5.1/kafka_2.13-3.5.1.tgz
2. Extract kafka

 tar xzf  kafka_2.13-3.5.1.tgz
3. Open the kafka folder. All kafka commands should be run in this kafka folder only:

cd kafka_2.13-3.5.1
mkdir kafka-secure && mv kafka_2.13-3.5.1 kafka-secure
Note:"Change the folder 'kafka_2.13-3.5.1' to 'kafka-secure' so that our path will be 'Kafka/kafka-secure/'."
4. Kafka cluster configuration

If you go to config/kraft folder inside the kraft directory, you will see a file called server.properties. This is a sample file which is provided by kafka, to show how kafka can be started without zookeeper
Create 3 new files from server.properties. This is because we will be creating a 3-node cluster

cd config/kraft
cp server.properties server1.properties
cp server.properties server2.properties
cp server.properties server3.properties
5. In server1.properties, modify the following properties. Please keep the other properties as is.

process.roles=broker,controller

node.id=1
port=6092

controller.quorum.voters=1@uat-kafka.pvt.ccilindia.com:16092,2@uat-kafka.pvt.ccilindia.com:16093,3@uat-kafka.pvt.ccilindia.com:16094

listeners=BROKER://uat-kafka.pvt.ccilindia.com:6092,CONTROLLER://uat-kafka.pvt.ccilindia.com:16092

inter.broker.listener.name=BROKER

controller.listener.names=CONTROLLER

listener.security.protocol.map=CONTROLLER:SASL_PLAINTEXT,SASL_PLAINTEXT:SASL_PLAINTET
sasl.enabled.mechanisms=GSSAPI
sasl.mechanism.inter.broker.protocol=GSSAPI
sasl.kerberos.service.name=kafkabroker
super.users=User:kafkabroker
allow.everyone.if.no.acl.found=true
sasl.kerberos.principal.to.local.rules=RULE:[1:$1@$0](.*@PVT.CCILINDIA.COM)s/@.*//,DEFAULT
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
acl.authorizer.group=authorizer
acl.authorizer.prefix=true


log.dirs=/Kafka/server1/kraft-combined-logs
Explained what these properties do:

node.id: This will act as the node Id in the cluster. This will help us identify which broker this is. It will also help us identify which kraft controller node this is.

controller.quorum.voters: This is used to indicate all the kraft controllers which are available. Here we are indicating that we will have 3 kraft controller nodes running on ports 16092, 16093 and 16094

listeners: Here we indicate that the broker will use port 9092 and the kraft controller will use port 16092

listener.security.protocol.map: Here the connection security details are added

process.roles: A node can act as a broker or controller or both. Here we are indicating that this node can be both a kafka broker and a kraft controller node.

inter.broker.listener.name: Here the broker listener name is set to PLAINTEXT

controller.listener.names: Here the controller listener name is set to CONTROLLER

log.dirs: This is the absolute path to the directory where Kafka will store its log files. In this example, Kafka will store its logs in the directory

sasl.enabled.mechanisms=GSSAPI: (Generic Security Services Application Program Interface) is enabled as one of the SASL (Simple Authentication and Security Layer) mechanisms. GSSAPI is used for authentication.

sasl.mechanism.inter.broker.protocol=GSSAPI: GSSAPI is also used as the SASL mechanism for inter-broker communication. It means Kafka brokers use GSSAPI for secure communication between themselves.

sasl.kerberos.service.name=kafkabroker: The Kerberos service name to "kafkabroker." Kerberos is a network authentication protocol, and this configuration identifies Kafka as a service with this name.

super.users=User:kafkabroker: A "super user" named "kafkabroker." Super users typically have elevated privileges in Kafka, allowing them to perform administrative tasks.

allow.everyone.if.no.acl.found=true: if no Access Control Lists (ACLs) are found (ACLs define who has access to Kafka topics and resources), then access is granted to everyone. It's a permissive setting that allows access if no specific restrictions are defined.

sasl.kerberos.principal.to.local.rules=RULE:[1:$1@$0](https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/*@PVT.CCILINDIA.COM)s/@.*//,DEFAULT: A rules for translating Kerberos principals into Kafka usernames. It uses regular expressions to map Kerberos principal names to Kafka usernames. In this case, it appears to strip the realm information from the principal name.

Screenshot__30_

Note: Similarly, we can configure for Server2.properties and Server3.properties We can also refer Above image.**

6. "Please inform the Kerberos administrator to create a user, set the principal for the KDC (Key Distribution Center) server, and place all the keytab files in a separate 'krb5' folder within the '/Kafka/kafka-secure' directory, and generate the credential cache (cc) file for the user." to create the cc file please refer below link:(https://gitlab.ccilindia.net/commonlibs/artifactrepo/-/wikis/Developer/Generate-Credential-Cache-(CC)-files-on-Desktop)

Note: The Kerberos keytab file contains long-term security keys (or key material) for Kafka brokers and clients. These keys are used to authenticate and establish secure communication between Kafka components. Setting up the keytab file is an essential step in securing your Kafka cluster.

For configuration, please refer to the files below for the correct settings as they are

7. client.properties

sasl.mechanism=GSSAPI
security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker
sasl.jaas.config=com.sun.security.auth.module.Krb5LoginModule required \
    useTicketCache=true;
Note: You can also refer to below image configuration.Screenshot__32_

8. consumer.properties

bootstrap.servers=uat-kafka.pvt.ccilindia.com:6092
asl.mechanism=GSSAPI
security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker
sasl.jaas.config=com.sun.security.auth.module.Krb5LoginModule required \
   useTicketCache=true;
Note: You can also refer to the below configuration.

Screenshot__37_

9. jaas.conf

KafkaServer {
    com.sun.security.auth.module.Krb5LoginModule required debug=true
    useKeyTab=true
    storeKey=true
    keyTab="/Kafka/kafka-secure/krb5/kafkabroker.keytab"
    principal="kafkabroker/ddr-kafka.pvt.ccilindia.com@PVT.CCILINDIA.COM";
};
KafkaClient {
    com.sun.security.auth.module.Krb5LoginModule required debug=true
    useKeyTab=true
    storeKey=true
    useTicketCache=false
    keyTab="/Kafka/kafka-secure/krb5/kafkabroker.keytab"
    principal="kafkabroker/ddr-kafka.pvt.ccilindia.com@PVT.CCILINDIA.COM";
};
Note: You can also refer to below image configuration.

Screenshot__34_

Note: Change the path accordengly keyTab="/Kafka/kafka-secure/krb5/zookeeper.keytab"

10. producer.properties

bootstrap.servers=nuat-kafka.pvt.ccilindia.com:6092
compression.type=none
sasl.mechanism=GSSAPI
security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker
sasl.jaas.config=com.sun.security.auth.module.Krb5LoginModule required \
    useTicketCache=true;
Note: You can also refer to below image configuration.

Screenshot__11_

11.Kafka cluster id creation and log directory setup

First we need to create kafka cluster id before starting the servers. This can be done using the following command:

./bin/kafka-storage.sh random-uuid
Note down the uuid that comes after running the above statement.

./bin/kafka-storage.sh random-uuid
 9dJzdGvfTPaCY4e8klXaDQ
Next we need to format all the storage directories. This is basically the directory that we put in log.dirs property.

This can be done with the following command:

./bin/kafka-storage.sh format -t <uuid> -c <server_config_location>
Replace with the uuid that you got in the previous step. Replace <server_config_location> with the server property files

12. For Server 1:

./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server1.properties
13. For Server 2:

./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server2.properties
14. For Server 3:

./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server3.properties
This is the result that you get when you run the 3 commands

$ ./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server1.properties
Formatting /tmp/server1/kraft-combined-logs
$ ./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ./config/kraft/server2.properties
Formatting /tmp/server2/kraft-combined-logs
$ ./bin/kafka-storage.sh format -t 9dJzdGvfTPaCY4e8klXaDQ -c ../config/kraft/server3.properties
Formatting /tmp/server3/kraft-combined-logs
15. Starting the kafka servers

The kafka servers can be started in daemon mode using the following commands:

16. First setup the heap properties

export KAFKA_HEAP_OPTS="-Xmx200M -Xms100M"
Here we are giving a very small max heap of 200M since we are running all the servers in a single local machine. If we have bigger servers we can give heap size of 1GB or Above.

17. Start Server 1:

export KAFKA_OPTS="-Dcom.sun.management.jmxremote.authenticate=false -Djava.security.krb5.conf=/Kafka/kafka-secure/krb5/krb5.conf -Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf";  nohup ./kafka-server-start.sh -daemon ../config/kraft/server1.properties &
18. Start Server 2:

export KAFKA_OPTS="-Dcom.sun.management.jmxremote.authenticate=false -Djava.security.krb5.conf=/Kafka/kafka-secure/krb5/krb5.conf -Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf";  nohup ./kafka-server-start.sh -daemon ../config/kraft/server2.properties &
19. Start Server 3:

export KAFKA_OPTS="-Dcom.sun.management.jmxremote.authenticate=false -Djava.security.krb5.conf=/Kafka/kafka-secure/krb5/krb5.conf -Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf";  nohup ./kafka-server-start.sh -daemon ../config/kraft/server3.properties &
20. To check whether server is up or not execute the command:

netstat -an | grep {portnumber}
b. To stop kafka server

./kafka-server-stop.sh -daemon ../config/kraft/server3.properties
21. This is used to obtain a Kerberos ticket for the user kafkabroker on the host ddr-kafka.pvt.ccilindia.com` :

kinit -c /Kafka/kafka-secure/krb5/krb5cc_producer1 -k -t /Kafka/kafka-secure/krb5/kafkabroker.keytab kafkabroker/ddr-kafka.pvt.ccilindia.com@PVT.CCILINDIA.COM
23.Create a kafka topic

The topic can be created using the following command:

./kafka-topics.sh --command-config ../config/producer.properties --create --topic your_topic_name_here --partitions 3 --replication-factor 3 --bootstrap-server UAT-kafka.pvt.ccilindia.com:6092
We are creating a topic with 3 partitions and 3 replicas since we have 3 nodes.

24. We can list the topics present in the cluster using the following command:

./kafka-topics.sh --command-config ../config/producer.properties --bootstrap-server UAT-kafka.pvt.ccilindia.com:6092 --list
25. We can describe the topics present in the cluster using the following command:

bin/kafka-topics.sh --bootstrap-server localhost:9093 --describe --topic your_topic_name_here
Running the above command gives the below result

$ bin/kafka-topics.sh --bootstrap-server localhost:9093 --describe --topic kraft-test
Topic: kraft-test       TopicId: vZKswHHlQk2mEOw0yzAGAA PartitionCount: 3       ReplicationFactor: 3    Configs: segment.bytes=1073741824
        Topic: kraft-test       Partition: 0    Leader: 3       Replicas: 3,2,1 Isr: 3,2,1
        Topic: kraft-test       Partition: 1    Leader: 2       Replicas: 2,3,1 Isr: 2,3,1
        Topic: kraft-test       Partition: 2    Leader: 2       Replicas: 2,3,1 Isr: 2,3,1
26. command to delete Kafka topic:

./kafka-topics.sh --command-config ../config/producer.properties --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --delete --topic your_topic_name_here
27. Commands for Kafka debugging on quorum:

export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-metadata-quorum.sh --command-config ../config/producer.properties --bootstrap-server  UAT-kafka:6092 describe --status
28. Producing and consuming data from kafka

a.Use the following command to start a kafka producer in the terminal

export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-producer.sh --producer.config ../config/producer.properties  --topic kraft-test --bootstrap-server uat-kafka.pvt.ccilindia.com:6092
b. In a different terminal, use the following command to start a kafka consumer

export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-consumer.sh --consumer.config ../config/consumer.properties  --topic kraft-test --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --from-beginning
29. In the producer terminal send a bunch of messages as shown below

export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-producer.sh --producer.config ../config/producer.properties  --topic kraft-test --bootstrap-server uat-kafka.pvt.ccilindia.com:6092
>message 1
>message 2
>message 3
>hello
>bye
30. In the consumer terminal, we would see the messages coming as shown below


export KRB5CCNAME=/Kafka/kafka-secure/krb5/krb5cc_producer1;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-consumer.sh --consumer.config ../config/consumer.properties  --topic kraft-test --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --from-beginning                                                                       
message 1
message 2
message 3
hello
bye
Setup Kafka kraft MirrorMaker2 with Kerberos
Kafka MirrorMaker is a stand-alone tool for copying data between two Apache Kafka clusters. It is little more than a Kafka consumer and producer hooked together. Data will be read from topics in the origin cluster and written to a topic with the same name in the destination cluster.

STEP 1: Add the following cluster, security protocol and service name details in the connect-mirror-maker.properties file [Path: Kafka/kafka-secure/config ]

clusters = A, B

A.bootstrap.servers = uat-kafka.pvt.ccilindia.com:6092, uat-kafka.pvt.ccilindia.                                                                                        com:6093, uat-kafka.pvt.ccilindia.com:6094
B.bootstrap.servers = nuat-kafka.pvt.ccilindia.com:6092, nuat-kafka.pvt.ccilindi                                                                                        a.com:6093, nuat-kafka.pvt.ccilindia.com:6094

A->B.enabled = true
B->A.enabled = true


A->B.topics = .*
A->B.enabled = true
B->A.enabled = true
B->A.topics = .*

replication.factor=1

checkpoints.topic.replication.factor=1
heartbeats.topic.replication.factor=1
offset-syncs.topic.replication.factor=1

offset.storage.replication.factor=1
status.storage.replication.factor=1
config.storage.replication.factor=1

security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker
STEP 2: Run below command to start Mirrormaker

export KAFKA_OPTS="-Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf"; ./connect-mirror-maker.sh ../config/connect-mirror-maker.properties
SERVER:
export KAFKA_OPTS="-Djava.security.krb5.conf=/Kafka/kafka-secure/krb5/krb5.conf -Djava.security.auth.login.config=/Kafka/kafka-secure/config/jaas.conf"; nohup ./kafka-server-start.sh ../config/server-1.properties &
PRODUCER:
export KRB5CCNAME=/home/kafka/krb5cc_auditdbdev;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-producer.sh --producer.config ../config/producer-kerb.properties --topic securekafkatesttopic --bootstrap-server uat-kafka.pvt.ccilindia.com:6092
CONSUMER:
export KRB5CCNAME=/home/kafka/krb5cc_auditdbdev;KAFKA_HEAP_OPTS="-Djava.security.krb5.conf=/etc/krb5.conf -Dsun.security.krb5.debug=true"; ./kafka-console-consumer.sh --consumer.config ../config/consumer-kerb.properties --topic securekafkatesttopic --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 -from-beginning
**Path to run commands: Kafka/kafka-secure/bin/
Path to view Server logs: Kafka/kafka-secure/logs/
Path to properties files: Kafka/kafka-secure/config/

Kafka authorization using ACLs
STEP 1: Access Control Lists (ACLs) provide important authorization controls for your Apache Kafka cluster data. It is important to set ACLs to give access of resources to the intended users.

Step 2: Add the below Properties in server1.properties server2.properties & server3.properties file for authorization using ACL

super.users=User:kafkabroker
allow.everyone.if.no.acl.found=false
sasl.kerberos.principal.to.local.rules=RULE:[1:$1@$0](.*@PVT.CCILINDIA.COM)s/@.*//,DEFAULT
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
STEP 3: Add file client.properties with the below properties to define properties for Kafka ACL as it uses super user which is keytab based whereas Producer and Consumer use Application users

sasl.mechanism=GSSAPI
security.protocol=SASL_PLAINTEXT
sasl.kerberos.service.name=kafkabroker  
STEP 4: Run below commands to add ACLs.

To List ACL:
./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --list --topic securekafkatesttopic --group '*' --command-config /Kafka/kafka-secure/config/client.properties
To Add ACL:
./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --add --allow-principal User:auditdbdev --operation read --topic securekafkatesttopic --command-config /Kafka/kafka-secure/config/client.properties
[ to add WRITE permission ]

./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --add --allow-principal User:auditdbdev --operation write --topic securekafkatesttopic --command-config /Kafka/kafka-secure/config/client.properties
[ to add WRITE permission ]
Note: consumer will be failing unless "group" permissions have been given.

To Add ACLs for internal groups and topics:
./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --add --allow-principal User:auditdbdev --operation All --group 'applicationidasgroupname' --resource-pattern-type prefixed --command-config /Kafka/kafka-secure/config/client.properties
[ Set seperate acls for consumer groups using application id as group id using kafka streams ]

./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --add --allow-principal User:auditdbdev --operation All --topic topicprefix --resource-pattern-type prefixed --command-config /Kafka/kafka-secure/config/client.properties
[ topic prefix to be given as topic name to set permissions for internal topics ]
Note: It is recommended to use ACLs on prefixed resource pattern to configure control lists to allow client to manage all internal topics and consumer groups started with prefix as --resource-pattern-type prefixed.

To Remove ACL:
./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --remove --allow-principal User:auditdbdev --operation read --topic securekafkatesttopic --group '*' --command-config /Kafka/kafka-secure/config/client.properties
[ to remove READ permission ]

./kafka-acls.sh --bootstrap-server uat-kafka.pvt.ccilindia.com:6092 --remove --allow-principal User:auditdbdev --operation write --topic securekafkatesttopic --command-config /Kafka/kafka-secure/config/client.properties
[ to remove WRITE permission ]
REFERENCE LINKS:
https://docs.confluent.io/platform/current/kafka/authentication_sasl/authentication_sasl_gssapi.html
https://docs.confluent.io/platform/current/kafka/authorization.html#using-acls
CURRENT ACLS:
UatEnvironment: uat-kafka.pvt.ccilindia.com, PortNumbers: 6092,6093,6094
SuperUsers: kafkabroker

Please Refer bellow link

https://gitlab.ccilindia.net/devopsmonks/sre/-/wikis/CURRENT-ACLS