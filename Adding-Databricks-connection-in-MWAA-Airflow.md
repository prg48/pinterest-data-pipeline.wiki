# Adding Databricks connection in MWAA Airflow

Welcome to **Adding Databricks connection in MWAA Airflow** wiki! This wiki demonstrates how we can setup a databricks connection in MWAA Airflow.

| ![find admin](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/airflow-databricks-connection/1-admin-location.jpg) |
| :------------------------------------------------: |
| Find Admin                             |

* First login to Airflow from the MWAA service console in your AWS console. Then, locate **Admin** and then **Connections**. This will take you to the connections page. It is setup with handful of default connections.

| ![locate databricks_default connection](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/airflow-databricks-connection/2-locate-databricks-default.jpg) |
| :------------------------------------------------: |
| locate databricks_default connection                            |

* Locate the **databricks_default** connection from the connections page and click on the little **edit icon** on the left of the connection.

| ![databricks connection](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/airflow-databricks-connection/3-connection.jpg) |
| :------------------------------------------------: |
| databricks connection                       |

* In the edit connection page for **databricks_default**, leave the **Connection Id** and **Connection Type** as it is. For the **Host**, enter your **Databricks workspace host URL**. In the **Login** and **Password**, enter your **Databricks Service Principal Client ID** and **Databricks Service Principal Client Secret** respectively. Finally, In the **Extra**, enter the following JSON code and save the connection:

```json
{
    "service_principal_oauth": true
}
```