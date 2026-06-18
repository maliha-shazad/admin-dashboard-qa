Cosmetic Chemical Factory ERP - Admin Dashboard QA Testing
Overview
Quality Assurance testing documentation for the Super Admin Dashboard module of the Cosmetic Chemical Factory ERP system.

Repository Contents
Folder	Description
test-cases/	66 test cases with steps and results
bug-reports/	12 defect reports with severity classification
defect-images/	Screenshot evidence for all bugs
RTM/	Requirements Traceability Matrix (100% coverage)
test-summary/	Executive summary with metrics and recommendations
Testing Scope
Authentication, Dashboard, Stock Overview, Suppliers, Supplier Ledger, Purchases, Products (Chemical/Packing/Finished Good), Gate Pass, Reports, Audit, Users, Settings, and UI Responsiveness.

Key Metrics
Metric	Count
Total Test Cases	66
Passed	54
Failed	12
Defects Identified	12
High Severity	7
Medium Severity	2
Low Severity	3
Critical Issues
Permission Errors: Super Admin blocked from Suppliers, Purchases, Products, and Supplier Ledger modules

Dashboard Charts: Top Customers and Top Product Sales charts showing no data

Testing Environment
Item	Details
Stack	PHP 8+ / MySQL / Bootstrap 5.3 / Chart.js
Browsers	Chrome, Firefox, Edge
Testing Period	17-18 June 2026
Tester	Maliha Shahzad
Recommendations
Fix Super Admin permission logic across all modules

Investigate chart data sources

Fix KPI card navigation, "All Time" button, and Change Password Back button

Standardize UI inconsistencies and fix responsiveness issues

Status
✅ QA Testing Complete - June 2026
