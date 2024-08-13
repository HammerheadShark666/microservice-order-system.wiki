## Microservice Order System - Overview

The Microservice Order System (MOS) is the backend of an ordering system that demonstrates microservices and cloud technologies.

The main functionality of the system allows customers to register and order books.  On the admin side, books can be added and orders can be completed.
 
It is built using .NET 8 (C#), with an Sql Server database and is hosted on Azure.
 
&nbsp;  

## Microservice Order System - Architecture

The system is made of 7 microservice areas:	

* Register 
* Authentication   
* Customer 
* Customer-address 
* Order 
* Order-history 
* Book 
 
The areas are made of APIs, Azure Functions and Google Remote Procedure Calls (GRPC).

Service bus queues are used to hold messages for Azure Functions to process.

The microservice APIs are accessed via a gateway API.

The diagram below shows how the microservice areas and how they interact with each other.

In this microservices example, a single database is used, in a real system each area might have it's own database.

&nbsp;  

![Microservice Order System Architecture](https://github.com/user-attachments/assets/770d7188-79f1-42b7-a8c9-e808756b4aeb)

&nbsp;  

## Microservice Order System 

### Register 

- [Register (Azure Function - Http Trigger)](https://github.com/HammerheadShark666/mos-register-az-function/wiki)

### Authentication   

- [Authentication (Api)](https://github.com/HammerheadShark666/mos-authentication-api/wiki)

### Customer 

- [Customer (Api)](https://github.com/HammerheadShark666/mos-customer-api/wiki)
- [Add Customer (Azure Function - Service Bus Trigger)](https://github.com/HammerheadShark666/mos-customer-az-function/wiki)

### Customer-address 

- [Customer Address (Api)](https://github.com/HammerheadShark666/mos-customer-address-api/wiki)
- [Add Customer Address (Azure Function - Service Bus Trigger)](https://github.com/HammerheadShark666/mos-customer-address-az-function/wiki) 
- [Customer Address (GRPC)](https://github.com/HammerheadShark666/mos-customer-address-grpc/wiki)

### Order 

- [Order (Api)](https://github.com/HammerheadShark666/mos-order-api/wiki) 
- [Order History Added (Azure Function - Service Bus Trigger)](https://github.com/HammerheadShark666/mos-order-history-added-az-function/wiki)

### Order-history 

- [Order History (Api)](https://github.com/HammerheadShark666/mos-order-history-api/wiki)
- [Order Completed (Azure Function - Service Bus Trigger)](https://github.com/HammerheadShark666/mos-order-completed-az-function/wiki)

### Book 

- [Book (Api)](https://github.com/HammerheadShark666/mos-books-api/wiki)
- [Books (GRPC)](https://github.com/HammerheadShark666/mos-books-grpc/wiki)


### Gateway

- [Gateway (Api)](https://github.com/HammerheadShark666/mos-gateway-api/wiki)
  

### Database
 
- [Database](https://github.com/HammerheadShark666/mos-customer-address-grpc/wiki)

### Hosting
 
- [Azure Hosting](https://github.com/HammerheadShark666/mos-customer-address-grpc/wiki)

### Continuous Integration and Continuous Delivery (CICD)

- [Continuous Integration and Continuous Delivery (CICD)](https://github.com/HammerheadShark666/mos-customer-address-grpc/wiki)


Web Apps
Networking
Functions
Service Bus Queue



