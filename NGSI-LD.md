Welcome to the dasi-breaker wiki!

Discussion and report on NGSI-LD
![Architecture](https://github.com/vaimee/dasi-breaker/blob/a53d0bc1a95daf75e8751e0bb160f0b706f7faf1/imgs/Scorpio-architecture.png)

**The ideal solution would be to change the storage from Postgres (SQL) to SEPA (SPARQL)**

1) READ
* eu.neclab.ngsildbroker.commons.storage.StorageReaderDAO
* eu.neclab.ngsildbroker.storagemanager.repository.EntityStorageReaderDAO;
2) WRITE
* eu.neclab.ngsildbroker.storagemanager.repository.StorageWriterDAO;