## Overview

The Database Workbook allows you to review the types and redundancy of several database versions. This Workbook focuses solely on the following databases:

* Azure SQL Database
* Azure Synapse Analytics
* Cosmos DB
* MySQL
* Redis
* [PostgreSQL](https://github.com/Azure/reliability-workbook/wiki/Databases#postgresql)


# PostgreSQL
## Summary

In the Summary, you can review an overview of non-recommended options on the PostgreSQL databases.

|Column|Description|Recommendation|
|--------|-------------|--------|
|Resource Total|Represents the total number of resources. The bar below the number indicates the percentage of resources with recommended settings.| - |
|Failed Status|Indicates the count of databases that have the status of stopped.| - |
|Non-production SKU|Represents the number of PostgreSQL datbases that are not using production grade sku. |Burstable is considered a development non-production comptuer tier.|
|No Availability Zone|Indicates the count of datbases that do not span across zones.|Enable high availability first on the database, and then select a zone option. Select a computer tier of General Purpose or Memory Optimized for availabilty zone options.|
|No High Availability|Indicates the count of databases that do not have high availabilty options enabed.|Enable high availability on the database. Select a computer tier of General Purpose or Memory Optimized for availabilty zone options..|
|No Geo Backup|Indicates the count of databases that do not have automatic geo redundant backups created.|Configure backups for geo redundancy.|[PostgreSQL](https://github.com/Azure/reliability-workbook/wiki/Databases#postgresql)