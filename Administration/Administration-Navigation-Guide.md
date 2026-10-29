# Administration Navigation Guide

## Overview
This guide helps system administrators and authorized staff navigate the HMIS Administration module. All administrative features are accessed through the main **Administration** menu. Many functions require specific administrative privileges.

## User Management

### User Account Management
**How to Access:**
- Administration → Manage Users → Add New User
- Administration → Manage Users → View Staff Users
- Administration → Manage Users → View Non Staff Users
- Administration → Manage Users → View Retired Users

**When to Use:**
- Creating new system user accounts
- Managing existing user accounts
- Reviewing user account status
- Managing retired or inactive accounts

### User Access Control
**How to Access:**
- Administration → Manage Users → User Roles
- Administration → Manage Users → Add Privileges to Users by Role

**When to Use:**
- Defining user role categories
- Assigning system privileges to users based on their roles
- Managing access permissions for different user types

### User Activity Monitoring
**How to Access:**
- Administration → Manage Users → View User Logins
- Administration → Manage Users → To Remove Multiple Users

**When to Use:**
- Monitoring user login activity
- Managing multiple user accounts simultaneously
- Security auditing and user access review

### Communication Features
**How to Access:**
- Administration → Manage Users → Send Bulk SMS to Patients
- Administration → Manage Users → Send SMS for Phone Numbers
- Administration → Manage Users → Bulk Messaging

**When to Use:**
- Sending system notifications to patients
- Broadcasting important messages
- Managing communication campaigns

## Institution and Department Management

### Institution Configuration
**How to Access:**
- Administration → Manage Institutions → Manage Institutions
- Administration → Manage Institutions → List Institutions
- Administration → Manage Institutions → Institution Branch

**When to Use:**
- Setting up hospital branches or affiliated institutions
- Managing institutional hierarchies
- Configuring multi-site operations

### Department Management
**How to Access:**
- Administration → Manage Institutions → Manage Departments (Own)
- Administration → Manage Institutions → Manage Departments (All)
- Administration → Manage Institutions → List Departments

**When to Use:**
- Creating and organizing hospital departments
- Managing department-specific settings
- Coordinating interdepartmental operations

### System Configuration
**How to Access:**
- Administration → Manage Institutions → Preferences → Application Preferences
- Administration → Manage Institutions → Preferences → Department Preferences
- Administration → Manage Institutions → Preferences → Application Options
- Administration → Manage Institutions → Preferences → Institution Options
- Administration → Manage Institutions → Preferences → Department Options
- Administration → Manage Institutions → Preferences → User Options

**When to Use:**
- Configuring system-wide preferences
- Setting department-specific options
- Customizing user experience settings
- Managing institutional policies

### External Partners
**How to Access:**
- Administration → Manage Institutions → Collecting Centres
- Administration → Manage Institutions → Credit Companies
- Administration → Manage Institutions → Manage Areas
- Administration → Manage Institutions → Manage Routes

**When to Use:**
- Managing off-site sample collection centres
- Setting up insurance and credit company relationships
- Organizing geographical service areas
- Planning service delivery routes

### Financial Setup
**How to Access:** Administration → Manage Institutions → Banking tab → Bank Accounts  
**When to Use:** Configuring institutional banking relationships and payment processing

## Staff Management

### Staff Information
**How to Access:**
- Administration → Manage Staff → Add New Staff
- Administration → Manage Staff → Staff List
- Administration → Manage Staff → Staff List (Setup)

**When to Use:**
- Registering new hospital staff members
- Maintaining comprehensive staff directories
- Managing staff information updates

### Medical Staff Categories
**How to Access:**
- Administration → Manage Staff → Doctors (Excluding Consultants)
- Administration → Manage Staff → Doctors (Including Consultants)
- Administration → Manage Staff → Consultant
- Administration → Manage Staff → Other Staff
- Administration → Manage Staff → Doctors & Staff

**When to Use:**
- Organizing medical staff by specialization level
- Managing consultant scheduling and availability
- Coordinating non-medical staff assignments

### Specialization Management
**How to Access:**
- Administration → Manage Staff → Doctor Specialities
- Administration → Manage Staff → All Specialities

**When to Use:**
- Defining medical specialties offered by the institution
- Organizing doctors by their areas of expertise
- Managing referral patterns and expertise matching

### Staff Integration
**How to Access:**
- Administration → Manage Staff → Connect staff to user
- Administration → Manage Staff → Add Channelling Consultants to Institutions

**When to Use:**
- Linking staff records to system user accounts
- Enabling channelling services for consultants
- Managing multi-institutional consultant relationships

### Staff Documentation
**How to Access:**
- Administration → Manage Staff → View Staff Signatures
- Administration → Manage Staff → Add Signature for staff

**When to Use:**
- Managing digital signatures for medical reports
- Setting up electronic approval workflows
- Ensuring document authenticity and traceability

### Bulk Operations
**How to Access:**
- Administration → Manage Staff → Upload Consultants
- Administration → Manage Staff → Upload Doctors
- Administration → Manage Staff → Upload Staff
- Administration → Manage Staff → Bulk Delete Staff

**When to Use:**
- Importing staff data from external systems
- Managing large-scale staff updates
- System migration and data cleanup operations

### Staff Benefits
**How to Access:** Administration → Manage Staff → Adjust Staff Welfare Eligibility  
**When to Use:** Managing staff benefit eligibility and welfare program participation

## Specialized Module Administration

### Laboratory Administration
**How to Access:** Administration → Manage Lab Services  
**When to Use:** Configuring laboratory tests, equipment, and service offerings

### Electronic Medical Records
**How to Access:** Administration → Manage EMR  
**When to Use:** Setting up clinical forms, templates, and electronic documentation systems

### Inventory and Items
**How to Access:** Administration → Manage Items  
**When to Use:** Managing hospital inventory, medical supplies, and consumables

### Patient Demographic Reference Data
**How to Access:** Administration → Manage Items / Services → Metadata tab → (Blood Groups / Civil Statuses / Occupations / Races / Religions)  
**When to Use:** Adding or editing the reference options that appear in the Religion, Blood Group, Civil Status, Occupation, and Race dropdowns on the patient registration and inpatient admission forms. If a staff member reports that a required option is missing from a dropdown, a super user should add it here.  
**Full guide:** [Manage Patient Demographic Reference Data](https://github.com/hmislk/hmis/wiki/Manage-Patient-Demographic-Reference-Data)

### Inpatient Services
**How to Access:** Administration → Manage Inpatient Services  
**When to Use:** Configuring ward management, bed allocation, and inpatient care workflows

### Pharmacy Management
**How to Access:** Administration → Pharmaceutical Management  
**When to Use:** Setting up pharmacy operations, drug formularies, and dispensing protocols

### Store Management
**How to Access:** Administration → Manage Store  
**When to Use:** Configuring central stores, procurement, and supply chain management

### Pricing Configuration
**How to Access:** Administration → Manage Pricing  
**When to Use:** Setting service fees, insurance rates, and payment structures

### Membership Programs
**How to Access:** Administration → Membership Administration  
**When to Use:** Managing patient membership programs, loyalty schemes, and special pricing

### Data Administration
**How to Access:** Administration → Manage Metadata  
**When to Use:** Managing system metadata, data structures, and database configurations

### HR Administration
**How to Access:** Administration → Manage HR  
**When to Use:** Comprehensive human resources management and payroll integration

## Best Practices

### Security Management
- Regularly review user access privileges
- Monitor login activity for security threats
- Implement role-based access controls appropriately
- Keep user accounts updated when staff changes occur

### System Configuration
- Document all system configuration changes
- Test configuration changes in development before production
- Maintain backup configurations for critical settings
- Coordinate configuration changes with system upgrades

### Staff Data Management
- Keep staff information current and accurate
- Ensure proper integration between staff records and user accounts
- Maintain proper documentation of staff qualifications and specializations
- Regular audit staff access and privileges

### Institution Management
- Maintain accurate institutional hierarchies
- Keep department information synchronized across modules
- Regular review of institutional policies and preferences
- Coordinate multi-site configurations carefully

## Important Security Notes

### Access Requirements
All administrative functions require specific user privileges. The system enforces strict access controls to protect sensitive configuration and user data.

### Data Protection
Administrative functions handle sensitive staff and institutional data. Always follow data protection protocols and maintain confidentiality.

### Change Management
Administrative changes can affect entire system operations. Always:
- Document changes before implementation
- Test configurations in non-production environments when possible
- Communicate changes to affected users
- Maintain rollback capabilities for critical configurations

## Getting Help

For administrative issues:
1. Verify you have appropriate administrative privileges
2. Review system documentation for configuration options
3. Test changes in controlled environments when possible
4. Consult with technical support for complex configurations
5. Document all administrative procedures for future reference

Administrative functions are powerful tools that affect all users. Use them responsibly and maintain proper documentation of all changes.