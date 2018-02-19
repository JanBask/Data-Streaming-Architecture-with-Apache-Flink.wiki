Unlike legacy centralized databases, data warehouses the data streaming applications work with the stream of events and local state of applications, which may have the event of history. The architecture of data streaming is used to produce event’s streams over the time and does not use static datasets. Today in the world of Big Data the concept of data streaming is used widely as it has the following advantages:

* It can decrease the latency from signal to decision
* The historic and real-time data can be used and handled uniquely
* It can handle even time travel like real-time queries
* Data processing stack is just simplified
* Feature of rollback and version update of the application and their state

This article discusses the role of Apache Flink in data streaming. It is an open source architecture paradigm, which can be used to build the representative applications. 

## Brief Introduction to Apache Flink

Flink means quick. Apache Flink means processing and streaming of big data. The data processing is done in batches in Flink of Apache. The developers can build even complex pipelines for data processing, which they can execute even in adistributed environment. The most compelling feature of Flink is the support for batch and stream data processing. 
 
Here the streaming of data is the biggest game changer for big data developers. The developers can even rapidly process the depreciated data, which might become useless if not processed quickly. An example of such data is stock price and fraud detection data. Moreover, for the unbounded data again stream processing can be a natural and topmost choice for the big data developers.

However, there are a number of existing system for application development using batch processing concepts for finite data size, but are not much suitable for such type of systems. Apache Flink is designed and gives the facility of streaming and batch processing of data which makes it quite dynamic and acceptable.

### Features of Apache Flink

Apache Flink is basically inspired by the Data Flow model of Google. The tool supports Java API of stream processing and Scala Programming languages. Following are the features of Flink due to which it is getting popular:

* **Support for Stream and Batch Processing**: Apache Flink provides a single system for stream and batch data processing. Though batch processing facility is also available in other applications,Flink provides adifferent and leveraging set of data operations for batch and stream processing.
* **Supports Python/Scala and Java Languages**: While mainly Java is used  applications in Flink, but the user can also use Python, Java or Scala languages to write any data processing application in Flink. Usually the users are comfortable with Java programming language. Flink can also be integrated with Apache web-based notebook Zeppelin, which is used for data analytics.
* **Various extensions for input and output**: For reading and writing the data Flink has a number of connectors which are called source and sinks respectively. The connectors used by Flink are Kinesis, Kafka, RabbitMQ and others while the databases JDBC, HBase, MongoDB and other databases are also used by Flink and the filesystem used by Flink are S3 and HDFS.
*** Strong Computational Model**: The data processing applications can be built as a sequence of pipelines in Flink. The APIs used in Flink is similar to that of Apache Spark. The instances used in Flink are DataStream for streaming, DataSet for creating batches and transformations are applied by thefilter, map, groupBy, etc. 
Useful and Powerful Processing Libraries: On top of the stream and batch processing Flink has a number of other useful libraries. The useful Flink libraries include graph processing (Gelly), Machine learning libraries (ML) and complex event processing (CEP).
*** Fault Tolerance and Flow Control**: Flink has good fault tolerance power so even in case of hardware failure it can process the data accurately. The reason behind such capability is the lightweight checkpointing mechanism implemented in Flink. Apart from this the data flow can also be controlled in Flink. For slow processing data pipeline, it can backpressure the previous steps of thedata source to produce the new data elements slowly.
*** Vibrant Community**: Since the launch of Flink a vibrant community has been developed by the Flink developers. There are many big, medium and small company’s employees added to this community including Alibaba, Zalando and others. The community members help each other in getting the solution of any typical problem and delivering the quality applications.
Data Artisans: Flink creators company DataArtisans provides the commercial support as well to the Flink users and others. The support is provided for Apache Flink only. 

### Difference between Spark and Flink

You may think Apache Spark and Flinkare similar but there are many advantages of Flink over Spark. Even the developers are preferring a project or application developed on Flink rather than Spark due  toits advantages. Following are the biggest advantages of Flink and the reason for its preference:

Final Words
Apart from above-listed features and benefits there are a number of other benefits, of Apache Flink. Like windowing concept of stream processing and time effects. Rather than clock time approach the event time approach is used in Flink which makes it quite accurate and synchronized.
