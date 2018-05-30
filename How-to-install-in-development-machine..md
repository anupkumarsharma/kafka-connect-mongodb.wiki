Follow the below steps to run the connector in local development machine. These are steps for standalone mode. One can easily follow and adapt to distributed mode.

1. Clone the repository and build it
* Run mvn clean and mvn package
2. Locate the jar. It should be in ./target/connect-mongodb-1.1-jar-with-dependencies.jar. Note- You can copy the jar with no dependencies, along with folder to ensure all the dependencies are intact. 
3. Copy this jar to you Kafka connect connector path. [Link](https://docs.confluent.io/current/connect/userguide.html). For confluent cli, it likely to be in /confluent-4.0.0/share/java/*. This can also be found from the configuration of kafka connect. Run ./confluent log connect and check the value of plugin.path = [./confluent-tools/confluent-4.0.0/share/java]

4. Add the classpath of the jar - export CLASSPATH=<<Full Path>>/confluent-4.0.0/share/java/<<connectorfolder>>/*
5. create mongoconnector.properties. This is just an example

`name=mongodb-source-connector
connector.class=org.apache.kafka.connect.mongodb.MongodbSourceConnector
tasks.max=1
host=100.78.246.190
port=27017
uri=mongodb://<usernameornull>:<passwordornull>!@<hostname>:27017
batch.size=100
schema.name=mongodbschema
topic.prefix=baz
databases=foo
converter.class=org.apache.kafka.connect.mongodb.converter.JsonStructConverter`

If uri is provided, it reads uri else uses host and port to connect to mongo

6. create kafka.properties

` # These are defaults. This file just demonstrates how to override some settings.
bootstrap.servers=localhost:9092

# The converters specify the format of data in Kafka and how to translate it into Connect data. Every Connect user will
# need to configure these based on the format they want their data in when loaded from or stored into Kafka
key.converter=org.apache.kafka.connect.storage.StringConverter
value.converter=org.apache.kafka.connect.storage.StringConverter

# The internal converter used for offsets and config data is configurable and must be specified, but most users will
# always want to use the built-in default. Offset and config data is never visible outside of Copcyat in this format.
internal.key.converter=org.apache.kafka.connect.json.JsonConverter
internal.value.converter=org.apache.kafka.connect.json.JsonConverter
internal.key.converter.schemas.enable=true
internal.value.converter.schemas.enable=true

offset.storage.file.filename=/tmp/connect.offsets

# Flush much faster than normal, which is useful for testing/debugging
offset.flush.interval.ms=5000

# Reload metadata faster too so consumer picks up new topics
consumer.metadata.max.age.ms=10000 `

7. Run in standalone mode ./connect-standalone kafka.properties  mongoconnector.properties 

                                                                         