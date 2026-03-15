<p align="center">
  <a href="https://www.medusajs.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/59018053/229103275-b5e482bb-4601-46e6-8142-244f531cebdb.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/59018053/229103726-e5b529a3-9b3f-4970-8a1f-c6af37f087bf.svg">
      <img alt="Medusa logo" src="https://user-images.githubusercontent.com/59018053/229103726-e5b529a3-9b3f-4970-8a1f-c6af37f087bf.svg" width=100>
    </picture>
  </a>
  <a href="https://railway.app/template/gkU-27?referralCode=-Yg50p">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://railway.app/brand/logo-light.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://railway.app/brand/logo-dark.svg">
      <img alt="Railway logo" src="https://railway.app/brand/logo-light.svg" width=100>
    </picture>
  </a>
</p>

<h4 align="center">
  Backend + Storefront + postgres + redis + MinIO
</h4>


# Academy Point – MedusaJS Extension

Custom extension for **MedusaJS** developed for **szkolaorlow.pl** to streamline the enrollment and payment management process for educational courses.

---

# Overview

Academy Point is a backend system built on top of **MedusaJS** designed to automate and simplify the process of managing course enrollments for students.

Previously, the client handled registrations via **email and phone**, and stored enrollment data in **Excel spreadsheets**. Processing these records required significant manual work and made it difficult to track customer history, manage recurring services, and collect payments efficiently.

The goal of this project was to create a system that:

- centralizes customer and order data
- automates payment collection
- simplifies order management
- enables tracking of student enrollments and services

The system allows staff to create and manage orders for families enrolling children in courses or tutoring sessions, while customers receive email notifications and can **pay for their orders online**.

---

# Business Context

The client runs an educational institution offering:

- group courses
- tutoring sessions
- recurring educational services

Each family may enroll multiple children into different courses. The system must support managing **families, students, and course enrollments** while maintaining full visibility into **orders, payments, and service fulfillment**.

---

# Key Features

## 1. Automated Payment Collection

The platform includes a **payment automation system** integrated with:

- Stripe
- BLIK payments

Customers receive an email containing their order and a payment link. They can complete the payment independently without staff intervention.

Key capabilities:

- automated payment requests
- payment status tracking
- integration with Medusa order lifecycle
- support for online payment methods commonly used in Poland

---

## 2. Family Management

A custom **family management module** was implemented to reflect the real-world structure of the client’s customers.

Features include:

- grouping multiple students under a single family
- tracking order history for each family
- creating new orders for existing families
- scheduling future orders
- automatic renewal of recurring services

This module simplifies the administrative workflow and ensures that customer relationships are maintained across multiple enrollments.

---

## 3. Course and Student Management

The system introduces domain logic for managing:

- students
- course groups
- enrollments

Each student can be assigned to specific course groups, allowing administrators to track whether the services delivered match the **ordered and paid services**.

This enables:

- verification of enrollment vs purchased services
- monitoring group capacity
- managing student-course assignments
- ensuring operational consistency between orders and course participation

---

# System Architecture

The solution is implemented as a **custom extension to MedusaJS**, leveraging its modular architecture to introduce domain-specific functionality.

Core components include:

- custom modules extending Medusa services
- payment integrations
- order lifecycle automation
- domain entities for families, students, and course groups

The backend acts as the operational hub for managing educational services and customer payments.

---

# Benefits

The system delivers several operational improvements:

- reduced manual work previously required for Excel-based workflows
- centralized management of families, students, and orders
- automated payment collection
- improved visibility into customer history
- reduced administrative overhead

---

# Future Improvements

Potential future development areas include:

- customer self-service portal
- automated reminders for unpaid orders
- attendance tracking for course sessions
- reporting and analytics for enrollment trends

---

# Client

Developed for:

**szkolaorlow.pl**

Educational services provider specializing in courses and tutoring for students.
