Limited testing has been performed on Amazon Redshift and MySQL. The following limitations and workarounds have been found during that testing. Additional limitations may exist for these and other databases that are not supported out of the box. If you encounter other limitations or errors, you can report them using the [Issues](https://github.com/Esri/insights-connector-guide/issues) tab.

# Amazon Redshift
Redshift does not support `generate_series` using date fields. Therefore, time series graphs may return a time-out error when created using data from Redshift. You can copy the database dataset to your workbook and use the new dataset to create a time series graph.

Redshift does not support `st_centroid`, which is required for the `findNearest` capability. Therefore, datasets from Redshift cannot be used as inputs for Find Nearest. You can copy the database dataset to your workbook and use the new dataset to run Find Nearest.

Milliseconds will be truncated from date/time data in Redshift tables when used in Python and R scripts. Truncated date/time values may affect the accuracy of the results in some scripts.

# MySQL
MySQL does not support many spatial functions using geographic coordinate systems, including enable locations. Datasets with latitude and longitude coordinates, including World Geodetic System 1984 (SRID 4326), will not be drawn on a map. You can copy the database dataset to your workbook and use the new dataset to access all spatial functions.

Issues with certain versions of the MySQL JDBC driver cause joins between tables to fail. The recommended JDBC driver for MySQL is `mysql-connector-java-8.0.17.jar`. If you have already added a MySQL connector using a different JDBC driver version, you can delete the connector and re-add it using version 8.0.17. All existing database connections to MySQL will continue to work once the connector is added.

Version 8.0.17 of the MySQL JDBC driver does not support time values of 24:0:0. This issue may occur on time series graphs, calculated fields, or temporal filters that return a time value of exactly 24:0:0. 

MySQL does not support full joins. A **Something went wrong** error will be returned if you create a relationship between to MySQL tables with the Full relationship type. The other relationship types (**Inner**, **Left**, and **Right**) are supported for MySQL tables. You can copy the database datasets to your workbook and use the new datasets to create a full join.
