# Salon Appointment Scheduler

A command-line appointment scheduling application developed using Bash and PostgreSQL. The system allows customers to select salon services, register their contact information, and schedule appointments through an interactive terminal interface.

The application uses a relational database to manage customer records, available salon services, and appointment information. It demonstrates practical applications of SQL queries, database relationships, data insertion, and Bash scripting.

## Project Overview

The Salon Appointment Scheduler simplifies the process of recording customer appointments through a terminal-based interface.

When the application starts, it displays the available salon services. Customers can select a service, provide their phone number, and specify their preferred appointment time.

The system checks whether the customer already exists in the database. If the customer is new, the application collects their name and creates a customer record before saving the appointment.

This approach helps maintain customer records and associate appointments with the appropriate services.

## Features

- **Service Selection:** Display available salon services and allow customers to select their preferred service.
- **Customer Registration:** Register new customers using their phone number and name.
- **Customer Lookup:** Search existing customer records using their phone number.
- **Appointment Scheduling:** Record appointments based on the selected service and preferred time.
- **Data Persistence:** Store customer, service, and appointment information in PostgreSQL.
- **Input Validation:** Verify service selections and request another selection when the provided service ID is invalid.
- **Appointment Confirmation:** Display a confirmation message containing the selected service, appointment time, and customer name.

## Available Salon Services

The database includes three sample salon services:

| Service ID | Service |
|---|---|
| 1 | Cut |
| 2 | Color |
| 3 | Perm |

Additional services can be inserted into the `services` table.

## Technologies Used

- **Bash:** Handles the interactive appointment scheduling process.
- **PostgreSQL:** Stores customer records, salon services, and appointments.
- **SQL:** Performs database queries, customer registration, and appointment insertion.

## Database Structure

The application uses three relational database tables.

### 1. services

Stores the available salon services.

| Column | Description |
|---|---|
| service_id | Unique service identifier |
| name | Name of the salon service |

### 2. customers

Stores customer information.

| Column | Description |
|---|---|
| customer_id | Unique customer identifier |
| phone | Customer phone number |
| name | Customer name |

The phone number has a unique constraint to prevent duplicate customer records.

### 3. appointments

Stores scheduled customer appointments.

| Column | Description |
|---|---|
| appointment_id | Unique appointment identifier |
| time | Preferred appointment time |
| customer_id | References the customer |
| service_id | References the selected service |

The database uses primary keys and foreign keys to establish relationships between customers, services, and appointments.

## Project Structure

```text
Salon-Appointment-Scheduler/
│
├── salon.sh
├── salon.sql
└── README.md
```

| File | Description |
|---|---|
| salon.sh | Bash script responsible for customer interaction and appointment scheduling |
| salon.sql | PostgreSQL database dump containing tables, relationships, constraints, and sample services |
| README.md | Project documentation |

## Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- PostgreSQL
- Bash
- PostgreSQL command-line utility (`psql`)

### 1. Clone the Repository

```bash
git clone https://github.com/clrkrio-dev/Salon-Appointment-Scheduler.git
```

Navigate to the project directory:

```bash
cd Salon-Appointment-Scheduler
```

### 2. Set Up the Database

Import the SQL file:

```bash
psql -U freecodecamp -f salon.sql
```

This creates the `salon` database and initializes the required tables and sample services.

Note: The SQL dump includes a `DROP DATABASE` statement. Back up any existing database with the same name before importing.

### 3. Run the Application

Make the Bash script executable:

```bash
chmod +x salon.sh
```

Start the appointment scheduler:

```bash
./salon.sh
```

The script connects to the `salon` database using the PostgreSQL username `freecodecamp`. Configure your PostgreSQL authentication accordingly.

## How It Works

The application follows a straightforward appointment scheduling process:

1. **Display Services:** Retrieve and display available salon services from the database.
2. **Select Service:** Ask the customer to enter the service ID.
3. **Validate Selection:** Check whether the selected service exists.
4. **Customer Lookup:** Request the customer's phone number and search the existing customer records.
5. **Customer Registration:** If the customer is not registered, request their name and insert a new customer record.
6. **Appointment Details:** Ask the customer to provide their preferred appointment time.
7. **Save Appointment:** Insert the appointment into the database using the corresponding customer and service IDs.
8. **Confirmation:** Display the appointment details to the customer.

## Learning Objectives

This project demonstrates practical experience with:

- Relational database design
- PostgreSQL database management
- SQL INSERT and SELECT statements
- Primary keys and foreign keys
- Unique constraints
- Database relationships
- Customer record management
- Bash functions and conditional statements
- Input validation
- Interactive command-line application development

## Author

**John Clarke Ballega**

Information Technology Student | Aspiring Machine Learning Engineer & Full-Stack Developer

GitHub: [@clrkrio-dev](https://github.com/clrkrio-dev)

## Credits

These projects were completed as part of the **[freeCodeCamp](https://www.freecodecamp.org/)** curriculum.

Special thanks to freeCodeCamp for providing the learning resources, project requirements, and hands-on exercises that helped develop my skills in Bash scripting, PostgreSQL, database management, and SQL.

Visit [freeCodeCamp](https://www.freecodecamp.org/) to explore their free programming courses and certifications.

This project was developed as part of my hands-on learning experience in database management, SQL, PostgreSQL, and Bash scripting.
