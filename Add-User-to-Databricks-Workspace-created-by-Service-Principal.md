# Add User to Databricks Workspace created by Service Principal

Welcome to the **Add User to Databricks Workspace created by Service Principal** wiki!. This wiki demonstrate how we can add a **User** to the workspace provisioned with Iac tools through the **Service Principal**. This allows us to login to the workspace UI with the databricks credentials (email and password) of the user.

| ![locate workspaces](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/add-user-to-db-wrkspace/1-workspace.jpg) |
| :------------------------------------------------: |
| Locate workspaces                            |

* Log in to your databricks console and locate your workspace created by your **Service Pricipal** in the **Workspaces** tab and click on it.

| ![Add permissions button](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/add-user-to-db-wrkspace/2-add-permission-button.jpg) |
| :------------------------------------------------: |
| Add permissions button                           |

* In the workspace created by your **Service Principal**, click on **Add permissions**.

| ![give user admin permission](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/add-user-to-db-wrkspace/3-add-user-as-admin.jpg) |
| :------------------------------------------------: |
| give user admin permission                          |

* Finally, in the permissions overlay, for **User, group, or service principal**, enter your email or name used for your databricks account, and for **Permission**, provide **Admin** permission and save it. You can then log in to the workspace with your user credentials.