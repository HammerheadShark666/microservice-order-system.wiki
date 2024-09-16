
### Overview

The microservice resources are hosted on Azure in the UK South region.

### App Service Plans

There are three App Service Plans, one each for the APIs, functions and Grpc calls.

<img src="https://github.com/user-attachments/assets/068341e3-df7e-438c-b59c-159ad1181474" width="100%"/>  
 
### App Services

There are two sets of App Services, one for the APIs and one for the Grpc calls.

#### API App Services

The APIs are hosted in containers on a Linux operating system.
 
<img src="https://github.com/user-attachments/assets/638dc982-656a-44cf-9fab-03ea5581105f" width="80%"/>

&nbsp;  

The API App Services have the same App Service Plan.

<img src="https://github.com/user-attachments/assets/291fb62c-c6cd-4b26-ac36-2c7edab9699b" width="80%"/>
 
#### Grpc App Services

The Gprc App Services are hosted on a Linux operating system.

<img src="https://github.com/user-attachments/assets/8b592a1e-0edb-403c-b94e-62e73ebc3dde" width="90%"/>

&nbsp;  

The Gprc App Services have the same App Service Plan.

<img src="https://github.com/user-attachments/assets/7096421f-2327-469f-b29c-7e988c1ef09b" width="25%"/>

### Azure Functions  

There are 5 Azure Functions.

<img src="https://github.com/user-attachments/assets/30420382-3b3e-4c2a-b05f-9373d5decaa0" width="100%"/>  

&nbsp;  

The Azure Functions have the same App Service Plan.

<img src="https://github.com/user-attachments/assets/62623c00-320a-41cd-b9c3-e39d758eadca" width="50%"/>  
 
### Application Insights

The APIs, functions and Grpc resources have Application Insights monitoring them.

<img src="https://github.com/user-attachments/assets/6f240876-c6cd-45ba-a737-ff182c037a43" width="100%"/>  
 
### Container Registry

The API container images are stored in the Container Register and are used when deploying APIs via CICD.
 
<img src="https://github.com/user-attachments/assets/ba62da6c-180f-43c1-b0f1-cd54955252f8" width="40%"/> 
   
### Virtual Network
 
The APIs are all contained with in a Virtual Network.  Only prod-ap-ms-order-api-gateway has full public access, the other APIs can only be accessed within the Virtual Network.  Which means that public access to the APIs can only be done through the prod-ap-ms-order-api-gateway API.

<img src="https://github.com/user-attachments/assets/d5e5c542-4ced-47fd-ac4c-0849deee1529" width="100%"/>  

### Storage Accounts 

There are two Storage Accounts, one for App Services and one for Functions.

<img src="https://github.com/user-attachments/assets/cb362aa0-4f0e-4c58-87df-47897d4b3f28" width="100%"/>  


### Service Bus

A single Service Bus Namespace is used for the system.

<img src="https://github.com/user-attachments/assets/4c29c5a0-a100-4c96-9227-254d2d539283" width="100%"/>  

&nbsp;

The Service Bus Namespace containers four queues.

<img src="https://github.com/user-attachments/assets/e11eace2-370e-431f-95f7-5ead7c9ac96f" width="80%"/>  

### Key Vault

The key vault contains sensitive information that is used by the Microservice Order System.

<img src="https://github.com/user-attachments/assets/97121164-1891-47f7-bd7c-29d7a589074d" width="100%"/>  

### Managed Identity

A managed identity has been setup to authenticate access between resources.

<img src="https://github.com/user-attachments/assets/0bc0ab4a-d29a-48cc-831b-ee388ec9fb51" width="100%"/>

&nbsp;

The managed identity is used to provide access between Web Apps/Functions and the Service Bus Namespace.

<img src="https://github.com/user-attachments/assets/ca60c2cf-76c2-46cf-82bc-a3f4bb8cc7f3" width="100%"/>

&nbsp;  

The managed identity is also used to access the database.

<img src="https://github.com/user-attachments/assets/0b857728-703f-4f3d-8659-36fe3d90bc95" width="100%"/>

