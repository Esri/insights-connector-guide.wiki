Missing or invalid files in the connector type bundle will result in an error when adding a connector type. Use the following information to determine the cause of the errors and how to resolve them. In each instance, you must remove the connector type bundle before uploading a new one.

* **This folder does not contain the required JDBC driver. Remove the folder and upload a folder with a valid JDBC driver.**: The JDBC driver for the database is either missing or invalid. 

  If the JDBC driver is missing, download the required driver, add it to the connector bundle, and try adding the connector again. 

  If the bundle includes a JDBC driver, then the driver is invalid and must be replaced. Verify which JDBC driver and version is required, replace the invalid file in the bundle with a valid one, and try adding the connector again.

* **This folder does not contain all of the required JDBC drivers. Remove the folder and upload a folder with all of the required files.**

* **This folder contains an unsupported JDBC driver version. Remove the folder and upload a folder with a supported JDBC driver.**

* **This folder contains unsupported file types. Remove the folder and upload a folder with supported files.**

* **The configuration file is missing or invalid. Remove the folder and upload a folder with a valid configuration file.**

* **This folder contains multiple configuration files. Remove the folder and upload a folder with one configuration file.**

* **The SQL dialect configuration file is missing. Remove the folder and upload a folder with a SQL dialect configuration file.**

* **The SQL dialect configuration file is invalid. Remove the folder and upload a folder with a valid SQL dialect configuration file.**

* **This folder contains multiple SQL dialect configuration files. Remove the folder and upload a folder with one SQL dialect configuration file.**

* **The capabilities configuration file is missing or invalid. Remove the folder and upload a folder with a valid capabilities configuration file.**

* **The database type could not be registered. Check your configuration files and try again.**