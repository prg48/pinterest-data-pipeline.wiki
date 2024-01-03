# Setting up Databricks Service Principal with OAuth 

Welcome to the **Setting up Databricks Service Principal with OAuth** wiki! This wiki demonstrates how we can setup **Service Principal** in **Databricks console** for automation with Iac tools like **Terraform**.

| ![adding a service principal](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/databricks-service-principal/1-add-service-principal.jpg) |
| :------------------------------------------------: |
| Adding a Service Principal                              |

* Log in to your Databricks account and locate **User Management**. Then click on the **Service Principal** tab on the top and click on **Add service Principal**. Name your Service Principal, then add.

| ![giving admin role to service principal](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/databricks-service-principal/1-add-service-principal.jpg) |
| :------------------------------------------------: |
| Granting Admin role to Service Principal                              |

* Click on the newly created Service Principal, and in the **Roles** tab, enable **Account admin**.

| ![grant access button](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/databricks-service-principal/3-grant-access-button.jpg) |
| :------------------------------------------------: |
| Granting Access button                             |

| ![give user role to service principal](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/databricks-service-principal/3-grant-access-button.jpg) |
| :------------------------------------------------: |
| Give user role to Service Principal                            |

* In the **Permissions** tab, Click on **Grant access**. After that, in the **User, Group or Service Principal** dropdown, write the name of your Service Principal Name, and in the **Role** dropdown, provide your Service Principal **Service principal: User** role and save it.

| ![generate secret button](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/databricks-service-principal/5-generate-OAuth-secret.jpg) |
| :------------------------------------------------: |
| Generate Secret button                      |

* In the **Principal information** tab, click on **Generate secret**.

| ![secret](https://github.com/prg48/pinterest-data-pipeline/blob/main/images/databricks-service-principal/6-generated-secret.jpg) |
| :------------------------------------------------: |
| Secret                          |

* Finally, After clicking on **Generate Secret**, The console will provide the **Secret** and **Client ID**. Make note of these as they are required to authenticate on databricks with Iac tools for provisioning and managing resources.