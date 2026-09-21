# Nyondo General Hardware LTD

**Smart Stock, Seamless Sale**

Nyondo General Hardware LTD is a Django-based inventory, sales, and credit management system designed to help a hardware business manage its daily operations digitally.

The system provides tools for managing products, tracking stock, recording sales, handling customer credit, monitoring payments, and managing different levels of access for staff members.

---

##  Project Overview

Hardware businesses often manage large numbers of products, sales transactions, customer credit accounts, and stock movements. Managing these activities manually can make it difficult to track inventory, monitor credit, and maintain accurate sales records.

Nyondo General Hardware LTD provides a centralized system where authorized staff can manage these operations from one platform.

The application focuses on:

* Inventory management
* Sales management
* Customer credit management
* Payment tracking
* Staff role management
* Business transaction records
* Delivery and transport rules

---

##  Key Features

###  Inventory Management

* Add and manage hardware products
* Track available stock
* Update product quantities
* Monitor stock levels
* Organize products by category
* Prevent sales when stock is insufficient

###  Sales Management

* Record customer purchases
* Calculate transaction totals
* Update stock automatically after sales
* Generate and manage sales records
* Support different payment methods

### Credit Management

The system supports customer credit transactions based on defined business rules.

Credit-eligible customers can purchase selected products on credit while their outstanding balances are tracked by the system.

###  User Roles

The application provides role-based access for different employees:

| Role                | Main Responsibility                    |
| ------------------- | -------------------------------------- |
| **Admin**           | Manages the overall system and users   |
| **Store Manager**   | Manages inventory and stock operations |
| **Sales Attendant** | Handles customer sales                 |
| **Accounts**        | Manages payments and credit records    |

Each role has access to functionality relevant to their responsibilities.

---

##  Transport & Delivery Rules

The system includes business rules for customer deliveries.

* Deliveries within **10 km** are free when the sale amount is **500,000 UGX or more**.
* Otherwise, a **30,000 UGX** transport fee applies.

These rules are automatically considered when processing applicable sales.

---

##  Customer Credit Rules

The system also includes product-specific credit rules.

Customers categorized as **Salary Earners** can purchase the following products on credit:

* Cement
* Iron sheets
* Iron bars

Other products are not eligible for this specific credit arrangement.

---

##  Technologies Used

### Backend

* **Python**
* **Django**
* **SQLite/MySQL** *(update this if your final database is different)*

### Frontend

* **HTML**
* **CSS**
* **Django Templates**

### Development Tools

* Git
* GitHub
* VS Code
* Python Virtual Environment

---

##  Project Architecture

The project follows Django's Model-View-Template architecture.

```text
Nyondo-Final-Project/
│
├── manage.py
│
├── project/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── app/
│   ├── migrations/
│   ├── templates/
│   ├── static/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── admin.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

> Replace `project/` and `app/` with your actual Django folder and application names if they are different.

---



##  Authentication & Authorization

Users must log in to access protected areas of the system.

Role-based permissions help ensure that employees only access functionality related to their responsibilities.

For example:

* Sales attendants can process sales.
* Store managers can manage inventory.
* Accounts staff can manage financial records.
* Administrators can manage the wider system.

---

##  Main System Modules

The application is organized around several core business modules:

```text
Authentication
      │
      ├── User Management
      │
      ├── Inventory
      │     ├── Products
      │     ├── Categories
      │     └── Stock
      │
      ├── Sales
      │     ├── Orders
      │     ├── Payments
      │     └── Receipts
      │
      ├── Credit
      │     ├── Customers
      │     ├── Credit Sales
      │     └── Outstanding Balances
      │
      └── Delivery
            ├── Distance
            └── Transport Charges
```

---

##  Business Objectives

The system was developed to help a hardware business:

1. Reduce manual record keeping.
2. Improve inventory tracking.
3. Make sales recording easier.
4. Track customer credit more effectively.
5. Improve accountability between staff roles.
6. Apply business rules consistently.
7. Provide centralized access to important business information.

---

##  Testing

The project can be tested using Django's testing framework.

Run the test suite with:

```bash
python manage.py test
```

Testing focuses on important system functionality such as:

* User authentication
* Product management
* Stock updates
* Sales transactions
* Credit rules
* Payment records
* Business logic

---

##  Security Considerations

The application uses Django's built-in security features, including:

* Authentication
* Password hashing
* CSRF protection
* Session management
* Permission-based access
* Server-side validation

Sensitive configuration values should be stored using environment variables rather than committed directly to the repository.

---

##  Future Improvements

Potential improvements include:

* Online payment integration
* SMS notifications for customers
* Automated invoice generation
* Advanced sales reports
* Low-stock notifications
* Customer notification system
* Cloud deployment
* PostgreSQL production database
* REST API integration
* Mobile-friendly improvements

---

## What I Learned

Building this project provided practical experience in:

* Django application development
* Database design
* CRUD operations
* Authentication and authorization
* Role-based access control
* Business logic implementation
* Inventory management
* Credit management
* Form validation
* Git and GitHub workflow
* Building software around real business requirements

---

## Developer

**Brendalyn Musoki**

Software & AI Engineer

GitHub: `brendalyn-max`

---

## License

This project was developed as a portfolio and educational project.

---

## Project Status

**Status:** Completed / Portfolio Project

The project demonstrates how a real-world hardware business can use a web-based system to manage inventory, sales, customer credit, and business operations from a centralized platform.
