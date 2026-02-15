# CareCode Open HMIS: An Open-Source Hospital Management Information System Ready for Real-World Healthcare

## Introduction

Healthcare institutions in developing countries face a common challenge: the need for robust, reliable health information systems that can support complex clinical and administrative workflows, without the prohibitive licensing costs that place many commercial solutions out of reach. CareCode Open HMIS is an open-source Hospital Management Information System that has been addressing this challenge since 2004, now serving over 40 healthcare institutions across diverse settings.

Unlike many open-source healthcare projects that remain in proof-of-concept stages, CareCode Open HMIS has been tested and refined in continuous production use since 2015. It is not a demonstration system or an academic exercise. It is a working system that handles real patients, real billing, real pharmacy stock, and real laboratory results every day.

This article provides an honest overview of what the system offers, where it fits best, and what to expect if you choose to adopt it.

## Who Is CareCode Open HMIS For?

CareCode Open HMIS is designed for healthcare institutions in resource-constrained settings that need a comprehensive, adaptable system without commercial licensing fees. It has proven its value across a wide range of healthcare facilities, including:

- **Private hospitals** with inpatient wards, operating theatres, and multiple departments
- **Outpatient clinics and medical centres** handling daily patient visits and billing
- **Standalone pharmacies** managing retail sales, stock, and supplier relationships
- **Clinical and medical laboratories** processing investigations and generating reports
- **Doctor channelling centres** managing specialist appointment bookings and queues
- **Collecting centres** that act as satellite sample collection points for laboratories
- **Multi-branch healthcare groups** that need centralized reporting across locations

The system is particularly suited to settings where workflows vary significantly from one institution to another, and where a one-size-fits-all approach simply does not work.

## Core Modules

CareCode Open HMIS is not a single-purpose application. It is a modular system that covers the breadth of hospital operations. Institutions can adopt the modules they need and leave others unused.

### Outpatient Department (OPD)

The OPD module handles patient registration, billing, and service management for walk-in and scheduled outpatient visits. It supports multiple billing workflows, token generation for queue management, and integration with laboratory and pharmacy services. Cashiers can process bills with configurable payment methods including cash, card, and credit company arrangements.

### Inpatient (Inward) Management

The inward module manages the full admission-to-discharge cycle. This includes patient admission with bed and ward assignment, interim billing during the stay, professional fee management for visiting consultants, timed service charges (such as room charges calculated by duration), and final bill settlement at discharge. The system supports different admission categories and allows configurable fee structures.

### Pharmacy Management

The pharmacy module is one of the most mature components of the system. It covers:

- **Procurement**: Purchase orders, goods received notes (GRN), and supplier management
- **Stock management**: Real-time stock tracking with batch-level detail, expiry date monitoring, and reorder level alerts
- **Dispensing**: Retail pharmacy sales with prescription handling
- **Internal distribution**: Stock transfers between departments, direct issue to inpatient BHTs (Bed Head Tickets), and ward stock management
- **Wholesale operations**: A separate wholesale pharmacy workflow for institutions that also operate as distributors
- **Pricing**: Configurable pricing strategies including purchase rate, cost rate, and retail rate calculations with margin management

### Laboratory Information System (LIS)

The laboratory module supports the full investigation lifecycle from order entry through to report approval. Key capabilities include:

- Investigation setup with configurable reference ranges, report formats, and investigation categories
- Sample management with barcode-based specimen tracking
- Analyzer interfacing via ASTM protocol for automated result capture from laboratory instruments
- Multi-level result entry and approval workflows
- Automated report delivery via email and SMS upon approval
- Collecting centre management for satellite sample collection with referral fee tracking

### Channelling (Appointment Booking)

The channelling module manages specialist doctor appointments. It supports session scheduling by date and month, booking with automatic queue numbering, SMS notifications at key stages (booking confirmation, doctor arrival, session completion), and integration with billing for channel fees and professional payments.

### Electronic Medical Records (EMR)

The clinical module provides electronic medical record capabilities for capturing patient encounter data. This includes clinical notes, diagnosis recording, prescription management, and clinical data entry forms. The system supports clinical queues that allow doctors to see their patient lists and manage consultations.

### Human Resources and Payroll

The HR module covers staff management, attendance tracking, leave management, shift scheduling, and payroll processing. This allows institutions to manage their workforce within the same system used for clinical and financial operations.

### Theatre (Operating Room) Management

The theatre module supports surgical scheduling and management, including operation booking, theatre allocation, and integration with inpatient billing for surgical fees and consumables.

### Accounting and Financial Management

A comprehensive accounting module ties together the financial operations across all other modules. It includes:

- Cashier shift management with cash reconciliation
- Cashbook and financial transaction tracking
- Credit company billing and settlement
- Professional fee calculation and payment
- Revenue reports by department, institution, and category
- Dealer payment management for supplier accounts

### Store and Inventory Management

Beyond pharmacy stock, the system includes a general store module for managing non-pharmaceutical supplies and consumables, following similar procurement and distribution workflows.

### Membership Management

The system supports patient membership schemes with configurable discount structures, family memberships, and expiry management.

### Optician Services

A dedicated optician module provides support for optical services, including specialized billing for eye care equipment and lenses.

### Reporting and Analytics

CareCode Open HMIS includes extensive reporting across all modules. Reports cover financial summaries, departmental income analysis, laboratory workload reports, pharmacy stock reports, channelling statistics, and more. Reports can be filtered by date range, department, institution, and other relevant criteria. The system supports both legacy and optimized DTO-based reporting methods for performance-sensitive environments.

## Configuration-Driven Customization

One of the most significant strengths of CareCode Open HMIS is its approach to customization. Rather than requiring code changes to accommodate different institutional workflows, the system provides a layered configuration architecture that allows extensive customization through administrative settings.

### Three Levels of Configuration

**Application Options** are system-wide settings that control global behaviour. These include hundreds of configurable parameters covering:

- Whether patient phone numbers or NIC numbers are mandatory during registration
- Which payment methods are available in different billing contexts
- How bill numbers are generated (by department, by institution, or globally)
- Whether cashier shift management is enforced before billing operations
- SMS notification triggers and message templates for channelling
- Print formats and bill paper types for different transaction types
- Laboratory interface preferences (dashboard vs. sample management)
- Report display options (which columns to show, font sizes, legacy vs. optimized methods)

**Department Preferences** allow each department within an institution to customize its own workflows. A pharmacy department can configure its bill footer text, paper type, GRN detail level, and transfer pricing method independently from other departments.

**Institution-Level Settings** allow multi-branch deployments to maintain institution-specific configurations while sharing a single system installation.

### What This Means in Practice

Consider a practical example. Two hospitals using CareCode Open HMIS may have very different pharmacy workflows. Hospital A may require detailed GRN entry with batch-level tracking, enforce cashier shifts, and print POS-style receipts. Hospital B may prefer simplified GRN, no shift enforcement, and template-based A4 bills. Both hospitals can achieve their preferred workflow through configuration alone, without any code modifications.

Similarly, one laboratory may want automated email delivery of approved reports, while another relies on printed reports. One channelling centre may require SMS notifications at every stage, while another only sends booking confirmations. All of these variations are handled through configuration.

### Template System

The system includes a template engine for bill and report customization. Templates support placeholders for patient details, billing information, institutional headers, and other dynamic content. This allows institutions to design their printed outputs to match their branding and regulatory requirements without modifying application code.

### Role-Based Access Control

The privilege system provides granular control over which users can access which features. Privileges can be assigned individually or by role, allowing institutions to define access patterns that match their organizational structure and security requirements. This means a cashier sees only billing functions, a pharmacist sees pharmacy operations, and an administrator sees configuration and reporting tools.

## Data Model and Design Philosophy

CareCode Open HMIS follows Object-Oriented design principles with a data model influenced by established healthcare data standards. The pharmaceutical data model draws from the NHS dm+d (Dictionary of Medicines and Devices) framework, providing a structured classification of medicines from therapeutic moieties through to actual product packs. The system also incorporates the WHO Anatomical Therapeutic Chemical (ATC) classification system.

This is not an academic design choice. It means the system can properly represent complex pharmaceutical relationships, support meaningful drug categorization for reporting, and accommodate real-world scenarios like generic substitution and multi-pack products.

## Technology

CareCode Open HMIS is built on the Java Enterprise Edition (Java EE) platform, a mature and widely supported technology stack:

- **Application framework**: Java EE with JSF (JavaServer Faces) for the web interface and JPA (Java Persistence API) for data access
- **UI components**: PrimeFaces, providing a rich set of interactive web components
- **Database**: MySQL or MariaDB (recommended), though any JPA-compatible database can be used
- **Application server**: Payara or GlassFish (Java EE compatible application servers)
- **Architecture**: Three-tier web application (presentation, business logic, data)
- **API**: RESTful services for integration with external systems and standalone applications
- **Interoperability**: HAPI FHIR library for HL7 FHIR R5 and v2.4 compatibility
- **Lab middleware**: C# based middleware for laboratory analyzer interfacing via ASTM protocol
- **Reporting**: OpenPDF and Apache POI for PDF and Excel report generation
- **License**: Open source (AGPL)

The choice of Java EE provides long-term stability and wide availability of developers familiar with the technology. The system runs on standard infrastructure and does not require specialized or expensive hosting environments. It has been successfully deployed both on-premises and on cloud infrastructure including Google Cloud Platform.

### Installation

The installation process is straightforward for evaluation purposes. Clone the repository, configure a database connection in the application server, and run the project. The system guides you through initial setup, including creating the first institution, department, and administrative user. Detailed deployment documentation covers both development and production environments.

## What CareCode Open HMIS Is Not

An honest assessment should also address limitations:

- **It is not a plug-and-play SaaS product.** Deployment requires technical knowledge of Java EE application servers and database administration. Institutions will need either in-house technical staff or commercial support for installation and ongoing maintenance.
- **It is not a mobile-first application.** The primary interface is designed for desktop web browsers, as is typical for point-of-care workstations. While the system includes some mobile-oriented views, the full functionality is accessed through the desktop interface.
- **It is not a standards-based interoperability platform out of the box.** While the system includes HAPI FHIR libraries and RESTful APIs, full HL7 FHIR interoperability is an evolving capability rather than a mature, production-ready feature.
- **The primary user community is based in Sri Lanka.** While the system is designed to be applicable in any healthcare setting, the majority of production deployments and user feedback have come from Sri Lankan institutions. Institutions in other countries may need to adapt certain workflows to local regulatory requirements.

## History and Track Record

CareCode Open HMIS was initiated in 2004 by Dr. M H B Ariyaratne, a medical doctor who built an Electronic Medical Record system for his own general practice. As other doctors adopted the system, their feedback drove expansion into laboratory, pharmacy, billing, and hospital management modules. The current Java EE based system was launched as an open-source project on GitHub in 2012.

The system has been in continuous production use across over 40 healthcare institutions since 2015, ranging from small pharmacies and medical centres to multi-department private hospitals. This sustained real-world usage has produced a system that has been shaped by the practical needs of healthcare workers, not by theoretical requirements.

The project is actively maintained with regular contributions from a development team and community of healthcare professionals who provide design feedback and quality assurance.

## Getting Started

For institutions considering CareCode Open HMIS:

1. **Evaluate**: Clone the repository and set up a test instance to explore the modules relevant to your needs
2. **Review documentation**: The [project wiki](https://github.com/hmislk/hmis/wiki) contains detailed user guides, configuration references, and deployment instructions
3. **Engage**: Raise questions or feature requests through [GitHub Issues](https://github.com/hmislk/hmis/issues)
4. **Deploy**: For production deployment, consider engaging commercial support for installation, configuration, user training, and ongoing maintenance

## Conclusion

CareCode Open HMIS represents a practical, production-tested option for healthcare institutions seeking a comprehensive management information system without commercial licensing costs. Its configuration-driven approach means that most institutional workflow differences can be accommodated without code changes, making it adaptable to diverse healthcare settings. With over two decades of development shaped by real-world healthcare feedback and more than a decade of continuous production use, it offers a level of maturity that is uncommon in the open-source healthcare software space.

It is not the right fit for every situation. But for healthcare institutions in developing countries that need a working, adaptable, and actively maintained HMIS, it deserves serious consideration.

---

[Back](https://github.com/hmislk/hmis/wiki)
