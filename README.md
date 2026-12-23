
# 🛒 AWS E-Commerce Application with Amazon RDS

A cloud-based E-Commerce application deployed on Amazon Web Services (AWS), integrating Amazon EC2, Amazon RDS, Application Load Balancer, VPC networking, and secure server management.

This project demonstrates hands-on experience in cloud infrastructure provisioning, application deployment, relational database integration, networking, and application availability.

---

## 🚀 Project Overview

The objective of this project is to deploy an E-Commerce application on AWS with a dedicated relational database and load-balanced infrastructure.

The application supports product browsing, shopping cart management, order placement, and receipt generation.

---

## 🛠️ AWS Services Used

| AWS Service | Purpose |
|-------------|---------|
| Amazon EC2 | Application hosting |
| Amazon RDS | Relational database management |
| Amazon VPC | Cloud networking |
| Subnets | Network segmentation |
| Security Groups | Network access control |
| Application Load Balancer | Application traffic distribution |
| Target Groups | Request routing and health checks |
| AWS IAM | Roles and access management |
| AWS Systems Manager | Server management and access |

---

## 🏗️ Architecture Overview

```mermaid
flowchart TD
    A[Users] --> B[Domain Name]
    B --> C[Application Load Balancer]
    C --> D[Target Group]
    D --> E[EC2 Application Server]
    E --> F[Backend API]
    F --> G[Amazon RDS]
    H[AWS Systems Manager] -.-> E
    I[IAM Role] -.-> E
```

The application receives user requests through the domain and Application Load Balancer. Requests are forwarded to the application infrastructure, where the backend communicates with Amazon RDS for database operations.

---

## ✨ Project Features

- Cloud-based E-Commerce application deployment
- Amazon RDS database integration
- Frontend and backend connectivity
- VPC and subnet configuration
- Application Load Balancer integration
- Target group configuration and health checks
- IAM role-based access management
- Server management using AWS Systems Manager
- Domain-based application access
- Product browsing
- Shopping cart management
- Order placement and receipt generation

---

## ⚙️ Implementation and Screenshots

### 1. VPC and Subnet Configuration

Configured the networking infrastructure required for application deployment.

![Subnet Configuration](screenshots/subnets.png)

### 2. EC2 Server Deployment

Provisioned EC2 servers for hosting application components.

![EC2 Servers](screenshots/servers.png)

### 3. IAM Role and Systems Manager

Configured the IAM role required for AWS Systems Manager access.

![SSM Role](screenshots/ssm-role.png)

### 4. Application Load Balancer

Configured an Application Load Balancer to handle incoming application traffic.

![Application Load Balancer](screenshots/ALB.png)

### 5. Target Group Configuration

Configured target groups for application request routing and health checks.

![Target Groups](screenshots/tg.png)

### 6. Application Access Through ALB

Verified application accessibility through the Application Load Balancer endpoint.

![ALB Access](screenshots/hitting-alb.png)

### 7. Domain-Based Application Access

Verified application accessibility using the configured domain name.

![Domain Access](screenshots/domain-hitting.png)

### 8. Backend and Database Connectivity

Configured backend connectivity and integrated the application with Amazon RDS for relational database operations.

![Backend Connectivity](screenshots/Backend-connection.png)

### 9. Application Service Status

Verified that the application service was active and running.

![Application Status](screenshots/running-active.png)

---

## 🛍️ Application Functionality

### 10. Application Interface

E-Commerce application interface for browsing available products.

![Application Interface](screenshots/music.png)

### 11. Shopping Cart

Verified the functionality of adding products to the shopping cart.

![Shopping Cart](screenshots/cart-adding.png)

### 12. Order Placement

Tested the application order placement workflow.

![Order Placement](screenshots/placing-order.png)

### 13. Order Management

Verified the application order details.

![Orders](screenshots/orders.png)

### 14. Receipt Generation

Verified receipt generation after placing an order.

![Receipt](screenshots/receipt.png)

---

## 🗄️ Amazon RDS Integration

Amazon RDS was integrated into the application architecture to support relational database operations.

The database layer supports application data management, including product information and order-related operations.

Key implementation areas:

- Relational database configuration
- Backend-to-database connectivity
- Database network access configuration
- Application data management
- Database connectivity verification

---

## 🔐 Security and Networking

- Network segmentation using Amazon VPC and subnets
- Security group-based access control
- IAM role-based permissions
- Server management through AWS Systems Manager
- Controlled application and database connectivity
- Separation of application and database layers

---

## 📂 Repository Structure

```text
aws-ecommerce-rds-deployment/
│
├── screenshots/
│   ├── subnets.png
│   ├── servers.png
│   ├── ssm-role.png
│   ├── ALB.png
│   ├── tg.png
│   ├── hitting-alb.png
│   ├── domain-hitting.png
│   ├── Backend-connection.png
│   ├── running-active.png
│   ├── music.png
│   ├── cart-adding.png
│   ├── placing-order.png
│   ├── orders.png
│   └── receipt.png
│
└── README.md
```

---

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Deploying cloud-based applications on AWS
- Integrating Amazon RDS with application backends
- Configuring VPC networking and subnets
- Managing EC2 application servers
- Configuring Application Load Balancers and target groups
- Managing IAM roles and Systems Manager access
- Troubleshooting application connectivity
- Testing end-to-end E-Commerce application functionality
- Documenting AWS infrastructure and implementation

---

## 📌 Project Status

- Implementation: Completed
- Application deployment: Tested during implementation
- Database integration: Completed
- Application functionality: Tested
- Repository: Project documentation and implementation screenshots

This repository serves as a technical portfolio documenting the AWS implementation. Screenshots represent the environment during project execution and do not guarantee current live application availability.

---

## 👩‍💻 Author

**SRIKAKULAM VYSHNAVI**

Cloud & DevOps Enthusiast | AWS | Cloud Infrastructure

- GitHub: [Vyshnavi132005](https://github.com/Vyshnavi132005)
- LinkedIn: [Vyshnavi Srikakulam](https://www.linkedin.com/in/vyshnavi-srikakulam/)

---

⭐ If you find this project useful, consider starring the repository.
