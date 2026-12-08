## 8. Core Database Tables (Phase 1)

The initial database design consists of 25 core tables organized into six major modules.

### Module 1: Core Users & Location
1. `districts` – Administrative districts and divisions.
2. `upazilas` – Upazilas mapped under each district.
3. `users` – User credentials and roles.
4. `audit_logs` – Security and activity logs.

### Module 2: Patient Registration & Medical History
5. `patients` – Patient information and emergency contacts.
6. `patient_allergies` – Patient drug and food allergies.
7. `chronic_conditions` – Long-term health conditions.
8. `encounters` – Patient clinical visit records.
9. `vital_signs` – Patient vital signs and measurements.

### Module 3: Hospitals, Clinics & Doctors
10. `facilities` – Hospitals, clinics, pharmacies and diagnostic centers.
11. `hospital_beds` – Hospital bed information and availability.
12. `doctors` – Doctor information and specializations.
13. `doctor_schedules` – Doctor schedules and time slots.
14. `appointments` – Patient appointment bookings.

### Module 4: Prescriptions & Diagnostic Reports
15. `prescriptions` – Digital prescription records.
16. `prescription_items` – Medicines included in prescriptions.
17. `diagnostic_orders` – Laboratory and imaging test orders.
18. `diagnostic_reports` – Diagnostic test results.

### Module 5: Medicine Inventory & Supply Chain
19. `medicines` – Medicine master catalog.
20. `pharmacy_inventory` – Medicine stock, batches and expiry dates.
21. `dispensing_records` – Medicine distribution records.

### Module 6: Insurance, Billing & Analytics
22. `insurance_policies` – Insurance plans and government schemes.
23. `patient_enrollments` – Patient insurance enrollment records.
24. `invoices` – Medical billing information.
25. `medicine_availability_snapshots` – Area-wise medicine availability summaries.

### Database Design Progress

- Planned Core Tables: 25
- Created Tables: 0
- Completed Relationships: Pending
- ER Diagram: Pending
- SQL Implementation: Pending

**Current Status:** Database Planning & Design
