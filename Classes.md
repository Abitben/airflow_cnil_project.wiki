## Google Connector 

### Libraries Used

The GoogleConnector class uses the following libraries:

* google.oauth2.service_account: This library is used to authenticate with Google Cloud services using a service account key file. It provides credentials that are required to interact securely with Google Cloud APIs.

* google.cloud.bigquery: This library enables interaction with Google BigQuery, a fully managed, serverless data warehouse. It allows for creating, managing, and querying datasets in BigQuery.

* google.cloud.storage: This library is used to interact with Google Cloud Storage, enabling the management of buckets and objects within Google Cloud’s storage service.

* google.cloud.exceptions.NotFound: This library provides exceptions handling specific to Google Cloud operations. For example, it can handle situations when a specified resource, like a bucket or table, is not found.

### Methods

The GoogleConnector class contains the following methods:

__init__(self, credentials_path, project_id):

This is the initializer method that sets up a connection to Google Cloud services.

* Parameters:
credentials_path (str): The file path to the service account JSON file needed for authentication.
project_id (str): The Google Cloud Platform project ID you want to connect to.

* Attributes:
credentials: The credentials object created using the service account file, which is used to authenticate the user with Google Cloud.
bq_client: An instance of the BigQuery client that allows interactions with the BigQuery API.
storage_client: An instance of the Cloud Storage client for interacting with storage buckets.

### How to Use (Inheritance)

The GoogleConnector class is designed to be used as a base class, providing foundational functionality for interacting with Google Cloud services. You can inherit from this class to create more specific connectors or tools that utilize BigQuery and Cloud Storage operations. 