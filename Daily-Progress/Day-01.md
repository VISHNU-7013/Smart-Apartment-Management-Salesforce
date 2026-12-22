# Day 01 – Salesforce Project Development

## 🏢 Project Name
Smart Apartment Management & Resident Service Automation System

## 🎯 Today's Objective
Started developing a real-world Apartment Management System using Salesforce Administration.

## ✅ Work Completed

### 1. Salesforce Lightning Application
- Created a custom Salesforce application named Smart Apartment Management.
- Configured the application with the required navigation tabs.

### 2. Apartment Custom Object
Created the Apartment object to maintain apartment society information.

**Fields Created:**
- Location
- Total Blocks
- Total Flats

**Sample Record:**
- Apartment Name: Marigold Residency
- Location: Hyderabad
- Total Blocks: 3
- Total Flats: 210

### 3. Flat Custom Object
Created the Flat object to maintain individual flat information.

**Fields Created:**
- Flat Number
- Block
- Floor
- Type
- Status

**Relationship:**
- Master-Detail Relationship with Apartment.

**Sample Record:**
- Flat Number: A-101
- Status: Occupied

### 4. Resident Custom Object
Created the Resident object to maintain apartment resident information.

**Fields Created:**
- Phone
- Email
- Move-In Date
- Resident Type

**Relationship:**
- Lookup Relationship with Flat.

**Sample Record:**
- Resident Name: Ramesh Kumar
- Resident Type: Owner
- Flat: A-101

### 5. Maintenance Person Custom Object
Created the Maintenance Person object to maintain maintenance staff information.

**Fields Created:**
- Role
- Phone
- Email
- Availability Status

**Sample Records:**
- Suresh – Plumber
- Anil – Electrician

## 📚 Salesforce Concepts Practiced

- Salesforce Lightning App Creation
- Custom Objects
- Custom Fields
- Auto-generated Record Names
- Master-Detail Relationships
- Lookup Relationships
- Creating and Managing Records

## 🚧 Upcoming Tasks

- Create Complaint Custom Object.
- Configure Complaint Fields and Relationships.
- Create Bill Custom Object.
- Implement Validation Rules and Formula Fields.
- Configure Salesforce Flows.
- Implement Security and Sharing.
- Create Reports and Dashboards.

## 📈 Current Progress

- Salesforce Application: Completed
- Custom Objects: 4 of 6 completed
- Complaint Tracking: Not Started
- Bill Management: Not Started

**Project Status:** In Progress 🚀

**Developer:** Vishnu Vardhan
