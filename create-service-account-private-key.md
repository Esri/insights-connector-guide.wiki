# Create a service account and private key

Google BigQuery uses service account authentication when you create a connection from ArcGIS Insights. The following connection parameters are required to authenticate BigQuery connections:
* **Service account email**. You can use the email address from an existing service account, or [create a new one](#create-a-service-account).
* **Private key**. The private key must be a JSON format. It is recommended that you [create a new private key](#create-a-private-key) for each BigQuery connection.

## Create a service account
The email address from a service account is a required parameter to create a database connection to BigQuery. If you have an existing service account, you can use the corresponding email from that account. 

Complete the following steps to create a service account: 

## Create a private key
A private key is also required to create a database connection to BigQuery. The private key must be created using the same service account used for the **Service account email** parameter. A new private key should be created for each BigQuery connection, rather than using an existing private key. The private key must be a JSON format.

Complete the following steps to create a private key:

## Next steps
Now that you have created a service account and private key, the next step is to create a connection to BigQuery. For more information, see [Create a database connection](https://doc.arcgis.com/en/insights/latest/get-started/create-a-database-connection.htm).