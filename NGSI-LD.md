Welcome to the dasi-breaker wiki!

Discussion and report on NGSI-LD
![Architecture](https://github.com/vaimee/dasi-breaker/blob/a53d0bc1a95daf75e8751e0bb160f0b706f7faf1/imgs/Scorpio-architecture.png)

**The ideal solution would be to change the storage from Postgres (SQL) to SEPA (SPARQL)**

**JdbcTemplate ==> DAO**
* eu.neclab.ngsildbroker.storagemanager.config
* * JdbcConfig.java

**WRITE**
* eu.neclab.ngsildbroker.entityhandler.services (_eu.neclab.ngsildbroker.storagemanager.repository_)
* * **StorageWriterDAO.java**

**READ**
* eu.neclab.ngsildbroker.commons.storage
* * **StorageReaderDAO.java**
* eu.neclab.ngsildbroker.storagemanager.repository
* * **EntityStorageReaderDAO.java**
* eu.neclab.ngsildbroker.entityhandler.services
* * EntityInfoDAO.java
* eu.neclab.ngsildbroker.subscriptionmanager.service
* * SubscriptionInfoDAO.java
* eu.neclab.ngsildbroker.historymanager.repository
* * HistoryDAO.java
