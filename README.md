# IAM Enterprise Architecture

This project simulates an enterprise Identity and Access Management (IAM) environment with a focus on Identity Governance and Administration (IGA). I built this environment to develop practical IAM analyst skills through identity lifecycle management, access certifications, entitlement reviews, compliance auditing and access troubleshooting.

## Table of Contents

1. [Weekend 1: Enterprise IAM Architecture Setup](#weekend-1-enterprise-iam-architecture-setup)
   - [Friday: IGA and HR System Deployment](#friday-iga-and-hr-system-deployment)

---

## **Weekend 1: Enterprise IAM Architecture Setup**

### **Friday: IGA and HR System Deployment**

**Date: January 1, 2027**

I began building my enterprise IAM architecture by deploying an Identity Governance and Administration platform and an HR management system within my existing CFG Mock Bank environment.

### **1. midPoint Deployment**

- Installed and configured Evolveum midPoint on my Windows Server 2022 virtual machine.
- Configured PostgreSQL as the supporting database.
- Verified successful access to the midPoint administrative dashboard.
- Established the foundation for future identity governance, access certification and entitlement management projects.

![midPoint Administrative Dashboard](VirtualBox_CFG-Bank-DC01_01_01_2027_21_37_49(1).webp)

### **2. OrangeHRM Deployment**

- Installed and configured OrangeHRM using XAMPP.
- Verified successful access to the HR administrative dashboard.
- Established OrangeHRM as the intended authoritative source for employee identity data and lifecycle events.

![OrangeHRM Administrative Dashboard](VirtualBox_CFG-Bank-DC01_01_01_2027_23_29_35.webp)

### **Outcome**

Successfully deployed both platforms within my existing virtual environment, establishing the foundation for integrating HR data, identity governance and directory services into a centralized enterprise IAM architecture.
