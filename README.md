## 8. Core Database Tables (Phase 1)

The Bangladesh Digital Healthcare Access & Medicine Availability System consists of **32 core database tables** organized into six major modules. These tables are designed to manage patient information, healthcare facilities, medical records, medicine inventory, insurance, and billing.

### Module 1: Core Users & Location Management

| No. | Table Name | Attributes |
|---|---|---|
| 1 | `districts` | `district_id` (PK), `division_name`, `district_name` |
| 2 | `upazilas` | `upazila_id` (PK), `district_id` (FK), `upazila_name` |
| 3 | `unions_wards` | `union_id` (PK), `name`, `type` |
| 4 | `users` | `user_id` (PK), `email`, `role` |
| 5 | `audit_logs` | `log_id` (PK), `action`, `timestamp` |
| 6 | `notifications` | `notif_id` (PK), `channel`, `message` |

### Module 2: Patient Registration & Medical History

| No. | Table Name | Attributes |
|---|---|---|
| 7 | `patients` | `patient_id` (PK), `name`, `nid`, `blood_group` |
| 8 | `patient_allergies` | `allergy_id` (PK), `allergen`, `severity` |
| 9 | `chronic_conditions` | `condition_id` (PK), `condition_name` |
| 10 | `encounters` | `encounter_id` (PK), `visit_date`, `diagnosis` |
| 11 | `vital_signs` | `vital_id` (PK), `bp`, `temp`, `pulse` |

### Module 3: Hospitals, Clinics & Doctors Management

| No. | Table Name | Attributes |
|---|---|---|
| 12 | `facilities` | `facility_id` (PK), `name`, `facility_type` |
| 13 | `hospital_beds` | `bed_id` (PK), `ward`, `status` |
| 14 | `doctors` | `doctor_id` (PK), `name`, `bmdc_no`, `specialty` |
| 15 | `doctor_schedules` | `schedule_id` (PK), `day`, `start_time` |
| 16 | `appointments` | `appointment_id` (PK), `date`, `status` |
| 17 | `telemedicine_sessions` | `session_id` (PK), `meeting_link` |

### Module 4: Prescriptions & Diagnostic Reports

| No. | Table Name | Attributes |
|---|---|---|
| 18 | `prescriptions` | `prescription_id` (PK), `issued_date` |
| 19 | `prescription_items` | `item_id` (PK), `dosage`, `duration` |
| 20 | `lab_tests` | `test_id` (PK), `test_name`, `price` |
| 21 | `diagnostic_orders` | `order_id` (PK), `status` |
| 22 | `diagnostic_reports` | `report_id` (PK), `result`, `report_date` |

### Module 5: Medicine Inventory & Supply Chain

| No. | Table Name | Attributes |
|---|---|---|
| 23 | `suppliers` | `supplier_id` (PK), `company_name` |
| 24 | `medicines` | `medicine_id` (PK), `generic_name`, `brand_name` |
| 25 | `pharmacy_inventory` | `inventory_id` (PK), `batch_no`, `qty`, `expiry` |
| 26 | `stock_transfers` | `transfer_id` (PK), `qty`, `status` |
| 27 | `dispensing_records` | `dispense_id` (PK), `qty_dispensed` |

### Module 6: Insurance, Billing & Analytics

| No. | Table Name | Attributes |
|---|---|---|
| 28 | `insurance_policies` | `policy_id` (PK), `provider`, `coverage` |
| 29 | `patient_enrollments` | `enrollment_id` (PK), `policy_no` |
| 30 | `invoices` | `invoice_id` (PK), `total_amount`, `status` |
| 31 | `payments` | `payment_id` (PK), `amount`, `gateway_ref` |
| 32 | `medicine_availability_snapshots` | `snapshot_id` (PK), `available_qty` |

---

### Database Design Progress

- **Planned Core Tables:** 32
- **Created Tables:** 2
- **Completed Relationships:** In Progress
- **ER Diagram:** In Progress
- **SQL Implementation:** In Progress

**Current Status:** Database Design and Initial SQL Implementation.

**Note:** PK = Primary Key and FK = Foreign Key. Foreign key relationships will be implemented during database schema development.

---

### Technologies Used

- **Frontend:** HTML, CSS, Bootstrap
- **Backend:** PHP
- **Database:** MySQL / MariaDB
- **Development Environment:** XAMPP
- **Version Control:** Git & GitHub

### Project Development Approach

This project follows an incremental development approach. Database tables, relationships, SQL queries, backend functionality, and frontend interfaces will be developed and uploaded to GitHub progressively to maintain a clear development history.
