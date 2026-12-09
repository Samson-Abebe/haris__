# Haris Pharmaceuticals – Drug Sales & Pharmacy Management System

<image alt="Haris Pharmaceuticals" />

**Live Demo:** https://haris-1.onrender.com

**Developer:** Samson Abebe  
**Project Type:** Full-Stack Web Application  
**Deployment:** Render

## 1. Project Overview

Haris Pharmaceuticals Drug Sales & Pharmacy Management System is a web-based business application developed to manage and automate the daily operations of a pharmaceutical distribution and sales business.

The system connects sales operations, cashier activities, inventory management, credit approval, banking transactions, commission management, and administrative operations through a centralized platform.

It implements a role-based access control system that allows different employees to perform their responsibilities while maintaining an organized approval workflow.

The application is designed to improve accountability, reduce manual work, maintain accurate inventory records, and provide management with real-time visibility into business operations.

## 2. Demo Access

You can access the live application using the following demonstration accounts.

| Role | Phone Number | Password |
|---|---|---|
| Admin | +251934190000 | 12345 |
| Cashier | +251934190092 | 12345 |
| Store Manager | +251934190090 | 12345 |
| Sales | +251934190099 | 12345 |

**Important:** These are demonstration credentials. Use them only for testing the application. Do not enter real customer, banking, or business information into a public demo environment. Change these credentials if they are not dedicated demo accounts.

## 3. User Roles and Responsibilities

The system provides different access levels based on employee responsibilities.

### A. Administrator

The administrator oversees the application and its user access.

Main responsibilities:
- Access administrative functions.
- Manage application users and accounts.
- Monitor business operations.
- Access relevant management information.
- approved credit 

### B. Store Manager

The store manager is responsible for pharmaceutical inventory and stock control.

Main responsibilities:
- Manage incoming stock.
- Record stock additions.
- Control outgoing stock.
- Release stock after sales approval.
- Monitor available inventory.
- View expired pharmaceutical products.
- Monitor products approaching expiration.
- Maintain accurate stock records.

**Stock control workflow:** Stock is issued from inventory after the relevant sales transaction has passed the approval process.

### C. Cashier

The cashier handles payment verification and sales transaction approval.

Main responsibilities:
- Review sales receipts.
- Verify customer payment information.
- Check submitted bank payment slips.
- Approve verified bank slips.
- Process and approve eligible sales transactions.
- Forward approved transactions through the sales and inventory workflow.

This role provides an important financial verification step before stock is released.

### D. Sales Representative

The sales representative handles actual customer-facing sales operations.

Main responsibilities:
- Handle customer interactions.
- Register and process sales.
- Prepare sales transactions.
- Generate sales information and receipts.
- Submit transactions for approval.
- Handle customer sales activities.

## 4. Main System Features

### 4.1 Dashboard

A centralized dashboard provides an overview of business operations.

- Sales and operational information.
- Available stock overview.
- Expired stock monitoring.
- Important business activities.
- Financial and management information.


### 4.2 Pharmaceutical Inventory Management

- Register and manage pharmaceutical products.
- Monitor available stock quantities.
- Record incoming stock.
- Control outgoing stock.
- Monitor inventory movements.
- Identify expired products.
- Display products approaching expiration.
- Maintain organized inventory records.

### 4.3 Drug Sales Management

- Process pharmaceutical sales.
- Manage customer transactions.
- Generate sales receipts.
- Track sales approval status.
- Verify payment before finalizing eligible transactions.
- Coordinate approved sales with inventory operations.

### 4.4 Bank Slip Verification

- Receive customer bank payment information.
- Review submitted bank slips.
- Verify payment evidence.
- Approve verified payment slips.
- Support controlled sales approval workflows.

### 4.5 Credit Sales Management

The system includes credit management functionality to support controlled customer credit sales.

- Manage credit sales transactions.
- Review available customer credit.
- Approve eligible credit requests.
- Control credit approval based on available credit limits.
- Track approved credit transactions.

### 4.6 Withholding Tax Management

The system supports withholding tax collection and tracking during sales operations.

- Calculate withholding tax on applicable sales.
- Record withholding tax amounts.
- Support financial monitoring and reporting.

### 4.7 Commission Management

The application includes a commission management module.

- Configure commission rates.
- Calculate sales commissions.
- Track commission amounts.
- Generate commission reports.
- Manage commission payment records.
- Monitor commission-related transactions.

### 4.8 Financial and Business Reports

The system provides reporting functionality to help management monitor business activities.

Reports include:
- Sales reports.
- Inventory reports.
- Expired stock reports.
- Credit sales reports.
- Withholding tax reports.
- Commission reports.
- Commission payment reports.

## 5. Business Workflow

One of the most important aspects of this application is its multi-role approval workflow.

The system coordinates the activities of sales representatives, cashiers, and store managers.

### Sales and Inventory Approval Process

1. **Sales Representative:** Handles the customer and creates the sales transaction.
2. **Cashier:** Reviews payment receipts and verifies bank slips where applicable.
3. **Credit Approval:** Eligible credit transactions are reviewed against available customer credit.
4. **Sales Approval:** The transaction proceeds through the required approval process.
5. **Store Manager:** Releases the corresponding stock after sales approval.
6. **System:** Maintains transaction and inventory records for reporting and monitoring.

This workflow helps ensure that sales, payments, and inventory movements are properly coordinated.

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| MongoDB | NoSQL database |
| PyMongo | Database integration |
| Jinja2 | Dynamic HTML rendering |
| HTML5 | Web structure |
| CSS3 | Styling |
| JavaScript | Frontend interactions |
| Tailwind CSS | Responsive UI styling |
| Select2 | Searchable dropdowns |
| Chart.js | Dashboard visualization |
| ReportLab | PDF and document generation |
| Git & GitHub | Version control |
| Render | Cloud application deployment |

## 7. System Architecture

The application follows a client-server architecture.

**Frontend**
- HTML templates.
- CSS and responsive layouts.
- JavaScript interactions.
- Dynamic Jinja2 rendering.

**Backend**
- Python and Flask.
- Application routes.
- Authentication and role-based access.
- Sales and inventory business logic.
- Approval and financial calculations.

**Database**
- MongoDB.
- PyMongo database integration.
- Persistent storage of operational and business records.

## 8. Installation and Local Development

### Requirements

- Python 3.10 or newer.
- MongoDB or MongoDB Atlas.
- Git.
- pip.

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_DIRECTORY
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Linux:

```bash
source venv/bin/activate
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file and configure the required credentials.

```env
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=your_secret_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Never upload private credentials or production environment variables to GitHub.

### Step 5: Run the Application

```bash
python main.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

## 9. Deployment

The application is deployed on Render.

**Live Application:**

https://haris-1.onrender.com

The production application uses a cloud-hosted database configuration and environment variables for application settings and credentials.

## 10. Development Contributions

**Developer: Samson Abebe**

I designed and developed this application to address real-world pharmaceutical sales and inventory management requirements.

My development contributions include:

- Developing the Flask backend architecture.
- Designing and integrating the MongoDB database.
- Implementing role-based user access.
- Developing separate workflows for sales, cashier, and store management.
- Implementing pharmaceutical inventory management.
- Developing sales processing and approval workflows.
- Implementing bank slip verification functionality.
- Developing credit sales approval logic.
- Implementing withholding tax calculations.
- Developing commission calculation and management.
- Creating dashboard and business reporting functionality.
- Implementing expired stock monitoring.
- Integrating frontend components with backend functionality.
- Configuring the application for cloud deployment.

## 11. Key Learning Outcomes

This project demonstrates practical experience in:

- Full-stack Python development.
- Flask application architecture.
- MongoDB database design.
- Role-based access control (RBAC).
- Multi-user business workflows.
- Inventory and stock management.
- Transaction processing and approval systems.
- Credit management.
- Financial calculations and reporting.
- Business process automation.
- Cloud deployment and environment configuration.

## 12. Project Information

| Information | Details |
|---|---|
| Project | Haris Pharmaceuticals |
| Application | Drug Sales & Pharmacy Management System |
| Developer | Samson Abebe |
| Backend | Python / Flask |
| Database | MongoDB |
| Hosting | Render |
| Demo | https://haris-1.onrender.com |

---
*Building practical software solutions that automate business operations, improve accountability, and simplify complex workflows.*
![sample](screenshots/photo_2026-12-08_16-57-31.jpg)
![sample](screenshots/photo_2026-12-08_16-57-59.jpg)
![sample](screenshots/photo_2026-12-08_16-58-05.jpg)
![sample](screenshots/photo_2026-12-08_16-58-13.jpg)
![sample](screenshots/photo_2026-12-08_16-58-26.jpg)

	



