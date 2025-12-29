# Patient Deposit Department-Level Management
## Administrator Guide for HMIS Patient Deposit System

---

## 📋 Overview

This document provides hospital administrators with a complete overview of patient deposit management in the HMIS system, specifically focusing on department-level isolation and compliance. The patient deposit system ensures that deposits are managed at the department level, providing proper financial controls and audit trails.

---

## ⚙️ System Configuration

### **Configuration Setting**
- **Configuration Name**: `"Patient Deposits are Department Specific"`
- **Current Status**: ✅ **ENABLED** (Automatically activated)
- **Effect**: When enabled, all patient deposits are isolated by department
- **Access**: System automatically enables this configuration when accessing patient deposit functions

### **Department-Level Isolation Benefits**
- ✅ Each department manages only their own patient deposits
- ✅ Cross-department deposit access is prevented
- ✅ Financial reporting is department-specific
- ✅ Audit trails maintain department accountability
- ✅ Better financial controls and reconciliation

---

## 🏥 Patient Deposit Management Pages

### **1. Patient Deposit Management Dashboard**
**Page URL**: `patient_deposit/index.xhtml`
**Access**: http://localhost:8080/coop/faces/patient_deposit/index.xhtml

**Function**: Main navigation hub for all patient deposit operations
**Department Compliance**: ✅ **COMPLIANT** - Navigation only, no data filtering required
**Details**: Provides centralized access to all patient deposit functions with appropriate privilege controls

---

### **2. Accept Patient Deposits**
**Page URL**: `patient_deposit/receive.xhtml`
**Access**: http://localhost:8080/coop/faces/patient_deposit/receive.xhtml

**Function**: Staff can accept and process new patient deposits
**Department Compliance**: ✅ **FULLY COMPLIANT**
**Implementation Details**:
- New deposits are automatically associated with the logged-in user's department
- Deposit receipts show department information
- Bill department is set from `sessionController.getLoggedUser().getDepartment()`
- Each department has separate deposit accounts per patient

---

### **3. Search Patient Deposits**
**Page URL**: `patient_deposit/patient_deposit_search.xhtml`
**Access**: http://localhost:8080/coop/faces/patient_deposit/patient_deposit_search.xhtml

**Function**: Search and view existing patient deposits
**Department Compliance**: ✅ **FULLY COMPLIANT** (Recently Updated)
**Implementation Details**:
- Search results are filtered to show only deposits from the logged-in user's department
- Cross-department deposit visibility is prevented
- Department filtering is automatically applied in search queries
- Users cannot view deposits from other departments

---

### **4. Return Patient Deposits**
**Page URL**: `patient_deposit/pay.xhtml`
**Access**: http://localhost:8080/coop/faces/patient_deposit/pay.xhtml

**Function**: Process patient deposit returns/refunds
**Department Compliance**: ✅ **FULLY COMPLIANT**
**Implementation Details**:
- Only deposits from the current department can be returned
- Return transactions are recorded with department information
- Refund bills maintain department association

---

### **5. Cancel Patient Deposits**
**Page URL**: `patient_deposit/view/bill_cancel.xhtml`
**Access**: http://localhost:8080/coop/faces/patient_deposit/view/bill_cancel.xhtml

**Function**: Cancel patient deposit transactions
**Department Compliance**: ✅ **FULLY COMPLIANT**
**Implementation Details**:
- Only deposits created by the current department can be cancelled
- Cancellation maintains audit trail with department information
- Department restrictions prevent unauthorized cancellations

---

## 💊 Patient Deposit Utilization in Billing

### **6. Pharmacy Retail Sale**
**Page URL**: `pharmacy/pharmacy_bill_retail_sale.xhtml`
**Access**: http://localhost:8080/coop/faces/pharmacy/pharmacy_bill_retail_sale.xhtml

**Function**: Use patient deposits to pay for pharmacy retail sales
**Department Compliance**: ✅ **FULLY COMPLIANT**
**Implementation Details**:
- Only patient deposits from the current department are available for utilization
- Deposit balance shown is department-specific
- Payment utilization is restricted to logged-in user's department
- Method: `getDepositOfThePatient(patient, sessionController.getDepartment())`

---

### **7. Pharmacy Pre-Settlement**
**Page URL**: `pharmacy/pharmacy_bill_pre_settle.xhtml`
**Access**: http://localhost:8080/coop/faces/pharmacy/pharmacy_bill_pre_settle.xhtml

**Function**: Use patient deposits for pharmacy bill pre-settlement
**Department Compliance**: ✅ **FULLY COMPLIANT**
**Implementation Details**:
- Same department-level restrictions as pharmacy retail sale
- Pre-settlement bills respect department boundaries
- Deposit utilization is department-specific

---

### **8. OPD Billing**
**Page URL**: `opd/opd_bill_ac.xhtml`
**Access**: http://localhost:8080/coop/faces/opd/opd_bill_ac.xhtml

**Function**: Use patient deposits to pay for OPD services
**Department Compliance**: ✅ **FULLY COMPLIANT**
**Implementation Details**:
- OPD bills can only utilize deposits from the same department
- Patient account balance displays department-specific amounts
- Method: `checkDepositOfThePatient(patient, sessionController.getDepartment())`

---

## 📊 Financial Reporting

### **9. Daily Return Financial Report**
**Page URL**: `reports/financialReports/daily_return.xhtml`
**Access**: http://localhost:8080/coop/faces/reports/financialReports/daily_return.xhtml

**Function**: Generate comprehensive daily financial reports including patient deposit data
**Department Compliance**: ✅ **FULLY COMPLIANT**
**Implementation Details**:
- **Patient Deposit Receipts**: Shows only deposits received by the selected department
- **Patient Deposit Utilization**: Shows only deposit usage by the selected department
- Department filter controls all patient deposit financial calculations
- Report totals reflect department-specific amounts

---

## 🔐 Security & Access Control

### **Department Isolation**
- ✅ **Physical Separation**: Each department has separate patient deposit accounts
- ✅ **Access Control**: Users can only access deposits from their logged-in department
- ✅ **Data Integrity**: Cross-department deposit modifications are prevented
- ✅ **Audit Compliance**: All transactions maintain department attribution

### **User Role Requirements**
- Users must have appropriate privileges (`Payment` privilege for deposit management)
- Users must be assigned to a specific department
- Department assignment determines accessible deposit accounts

---

## 🎯 Administrator Verification Checklist

To verify proper department-level isolation, administrators should:

### **✅ Deposit Creation Testing**
1. Login as User from Department A
2. Create a patient deposit
3. Verify deposit is associated with Department A
4. Login as User from Department B
5. Confirm Department A's deposit is not visible

### **✅ Deposit Utilization Testing**
1. Login as User from Department A with patient deposits
2. Attempt to use deposits in pharmacy/OPD billing
3. Verify only Department A deposits are available
4. Login as User from Department B
5. Confirm Department A's deposits cannot be accessed

### **✅ Search Functionality Testing**
1. Create deposits from different departments
2. Login as each department user
3. Verify search results show only respective department deposits
4. Confirm cross-department visibility is prevented

### **✅ Reporting Testing**
1. Access Daily Return report
2. Select specific department filter
3. Verify patient deposit sections show only that department's data
4. Confirm totals reflect department-specific amounts

---

## ⚠️ Important Notes for Administrators

### **Configuration Maintenance**
- The system automatically enables department-specific deposits when needed
- No manual configuration changes are typically required
- Configuration changes should be tested in a development environment first

### **Data Migration**
- Existing patient deposits without department assignment will be automatically associated with the user's current department when first accessed
- No manual data migration is required
- Historical deposits integrate seamlessly with the new department restrictions

### **Backup & Recovery**
- Patient deposit department associations are stored in the database
- Standard backup procedures protect department-level data integrity
- Recovery procedures maintain department isolation

### **Training Requirements**
- Staff should understand that patient deposits are now department-specific
- Cross-department deposit transfers require proper procedures if needed
- Financial reporting reflects department-level isolation

---

## 📞 Support & Troubleshooting

### **Common Issues**
1. **Cannot see patient deposits**: Verify user is assigned to the correct department
2. **Deposit not available for utilization**: Confirm deposit was created by the same department
3. **Report shows zero deposits**: Ensure correct department filter is selected

### **For Technical Support**
- Patient deposit department management is fully automated
- System configuration is handled automatically
- Contact system administrators for privilege or department assignment issues

---

**Document Version**: 1.0
**Last Updated**: December 2025
**System**: HMIS Patient Deposit Management
**Compliance Status**: ✅ Fully Department-Level Compliant