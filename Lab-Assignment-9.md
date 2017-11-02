ADVANCED SOFTWARE ENGINEERING LAB ASSIGNMENT 9 
1.Create REST services for CRUD operation in MongoDB for any oneof the below mentioned usecases:
i)Use YELP node js API to fetch the review/restaurant/business data from YELP.Yelp API forNode.js

KEY FEATURES of MongoDB

High Performance: MongoDB provides high performance data persistence. It supports embedded data models to reduce I/O activity on a database system, as well as indexes for faster queries, and can include keys from embedded documents and arrays
High Availability: To provide high quality availability, MongoDb’s replication facility (known as replica sets) provide both automatic failover and data redundancy. A replica set is a group of MongoDB servers that maintain the same data set and provide both redundancy and increased data availability
Automatic Scaling: MongoDB provides horizontal scalability as part of its core functionality. Automatic sharding distributes data across a cluster of machines, while replica sets can provide eventually-consistent reads for low-latency deployments

About Yelp : 
Yelp is an American multinational corporation headquartered in San Francisco, California. It develops, hosts and markets Yelp.com and the Yelp mobile app, which publish crowd-sourced reviews about local businesses, as well as the online reservation service Yelp Reservations. The company also trains small businesses in how to respond to reviews, hosts social events for reviewers, and provides data about businesses, including health inspection scores.

Yelp account is created. An app is created we got client id and client secret.

![](https://github.com/BNRao/ASC-Lab-3-assignment/blob/master/Lab%209/Documentation/Yelp.png)

On giving city name , retrieving few restaurants

![](https://github.com/BNRao/ASC-Lab-3-assignment/blob/master/Lab%209/Documentation/list.jpeg)

CRUD operations were performed. Creating the database, reading the data from database, deleting the data .
Below are the screenshots :

![](https://github.com/BNRao/ASC-Lab-3-assignment/blob/master/Lab%209/Documentation/Home.jpeg)


![](https://github.com/BNRao/ASC-Lab-3-assignment/blob/master/Lab%209/Documentation/View.jpeg)


![](https://github.com/BNRao/ASC-Lab-3-assignment/blob/master/Lab%209/Documentation/Search.jpeg)

mLab is a fully managed cloud database service that hosts MongoDB databases. mLab runs on cloud providers Amazon, Google, and Microsoft Azure, and has partnered with platform-as-a-service providers.

Data in mlab stored : 

![](https://github.com/BNRao/ASC-Lab-3-assignment/blob/master/Lab%209/Documentation/mongodb1.png)

Data in mlab after deleting one record

![](https://github.com/BNRao/ASC-Lab-3-assignment/blob/master/Lab%209/Documentation/mongodb.png)


Source Code link - https://github.com/BNRao/ASC-Lab-3-assignment/tree/master/Lab%209/Source
Documentation link - https://github.com/BNRao/ASC-Lab-3-assignment/tree/master/Lab%209/Documentation