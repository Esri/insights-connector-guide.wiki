# Create a connector type bundle

A connector type bundle is used to [add a connector type](https://doc.arcgis.com/en/insights/latest/administer/manage-connector-types.htm) for [additional database platforms](https://doc.arcgis.com/en/insights/latest/administer/supported-databases.htm#ESRI_SECTION1_63251BD89E994370B058A18396E1C1DC). A connector type bundle includes the following components:
* A JDBC or ODBC vendor file
* A properties file (properties.yml)
* A SQL dialect file (sqldialect.yml)

Complete the following steps to create a connector type bundle:
1. Download the required JDBC or ODBC file for your database and version. For information on which file to download, reference the database help documentation or contact your database account manager.
2. Download the properties.yml file and sqldialect.yml file. 
   > **Note:** If you are adding a DB2, Amazon Redshift, or MySQL database connector, download the sample files for that database and skip to step 4. Otherwise, download the properties.yml and sqldialect.yml templates.
3. Configure the properties.yml file and sqldialect.yml file for your database type using the inline instructions.
4. Save all three files in a folder. 
5. Compress the folder into a .zip format.

The connector type bundle can now be used to add a connector type.