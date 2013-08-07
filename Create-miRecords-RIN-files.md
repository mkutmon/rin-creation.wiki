**Download current miRecords target information**

* Go to [http://mirecords.biolead.org/download.php](http://mirecords.biolead.org/download.php) 
* Download the latest release of miRecords.
* Open the .xls file in Excel and save it as a comma-separated file (.csv) with tab as the delimiter. 

***

**Download the identifier mapping databases from BridgeDb**

* Download the database for gene products for the relevant species from [http://bridgedb.org/data/gene_database/](http://bridgedb.org/data/gene_database/)
  * Hs_Derby_xxxxxxxx.bridge = Homo sapiens
  * Mm_Derby_xxxxxxxx.bridge = Mus musculus
  * Rn_Derby_xxxxxxxx.bridge = Rattus norvegicus
  * ...
* Download the microRNA mapping database (maps from miRBase id to accession) from [https://github.com/mkutmon/rin-creation/blob/master/mirna-mapping/mirbase-v19.bridge](https://github.com/mkutmon/rin-creation/blob/master/mirna-mapping/mirbase-v19.bridge)

***

**Download the conversion tool**

* You can build the tool yourself:
  * git clone https://github.com/mkutmon/rin-creation.git
  * cd RINCreator
  * Run 'ant' to create the jar file
  * You can find the jar file in the newly created 'dist' directory

* Download the latest uploaded conversion.jar file from [https://github.com/mkutmon/rin-creation](https://github.com/mkutmon/rin-creation) - check conversion-xxxx-xx-xx.jar

