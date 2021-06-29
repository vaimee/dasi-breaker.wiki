Welcome to the dasi-breaker wiki!

Discussion and report on NGSI-LD
![Architecture](https://github.com/vaimee/dasi-breaker/blob/a53d0bc1a95daf75e8751e0bb160f0b706f7faf1/imgs/Scorpio-architecture.png)

**The ideal solution would be to change the storage from Postgres (SQL) to SEPA (SPARQL)**

**JdbcTemplate**

./Commons/src/main/java/eu/neclab/ngsildbroker/commons/storage/StorageReaderDAO.java
./Commons/src/main/java/eu/neclab/ngsildbroker/commons/storage/dasibreaker/StorageReaderDAO_test.java
./Commons/src/main/java/eu/neclab/ngsildbroker/commons/storage/dasibreaker/StorageReaderDAOsql.java
./Core/EntityManager/src/main/java/eu/neclab/ngsildbroker/entityhandler/services/EntityInfoDAO.java
./Core/EntityManager/src/main/java/eu/neclab/ngsildbroker/entityhandler/services/StorageWriterDAO.java
./Core/SubscriptionManager/src/main/java/eu/neclab/ngsildbroker/subscriptionmanager/service/SubscriptionInfoDAO.java
./History/HistoryManager/src/main/java/eu/neclab/ngsildbroker/historymanager/repository/HistoryDAO.java
./Storage/StorageManager/src/main/java/eu/neclab/ngsildbroker/storagemanager/config/JdbcConfig.java
./Storage/StorageManager/src/main/java/eu/neclab/ngsildbroker/storagemanager/repository/EntityStorageReaderDAO.java
./Storage/StorageManager/src/main/java/eu/neclab/ngsildbroker/storagemanager/repository/StorageWriterDAO.java