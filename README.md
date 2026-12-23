# Clinic Essential Medicine Stock and Reorder Check System

## Developer
- Name: Mariama Wurie
- Student ID: 905007009
- Class: DIT1102
- Lecturer: Mr Elijah Fullah
- University: Limkokwing University, Freetown, Sierra Leone

## Description
In many clinics in Freetown, nurses run out of essential medicines like Paracetamol, Amoxicillin, ORS and Malaria drugs because nobody checks stock on time. Sometimes medicines also expire on the shelf. Patients go home without medicine.

## Proposed Solution
This system helps the nurse to check essential medicines every day. The nurse enters:
- Medicine Name
- Units in Stock
- Days to Expiry

The system then tells her:
- NEAR-EXPIRY - if expiry is 14 days or less
- LOW-STOCK - if stock is 20 units or less
- OK - if stock and expiry are both safe
- INVALID INPUT - if name is empty or numbers are negative

## Technologies Used
- Flowgorithm - to design flowchart and test logic - Free, Open Source
- GitHub - to store code and documentation
- Markdown (.md) - to write README and Report
- Pseudocode - to plan logic before coding

## NPM Packages Used
- None - This Assignment 1 is Logic Design only (Flowgorithm). No JavaScript / NPM needed yet.

## Beneficiaries
- Doctors - they will always have medicine to give patients
- Nurses - they will know on time which medicine to reorder
- Patients - they will not go home without medicine
- Clinic Managers - they can see which medicines need ordering

## SDG Alignment
- SDG 3: Good Health and Well-being
- This project is Open Source under MIT License. It is free for any clinic to use. Everybody can use it, nobody pays for it.

## Screenshots
[Paste your flowchart screenshot picture here]

## Pseudocode
START
INPUT medicineName, units, daysToExpiry
IF medicineName = "" OR units < 0 OR daysToExpiry < 0 THEN
    DISPLAY "INVALID INPUT"
ELSE IF daysToExpiry <= 14 THEN
    DISPLAY "NEAR-EXPIRY"
ELSE IF units <= 20 THEN
    DISPLAY "LOW-STOCK"
ELSE
    DISPLAY "OK"
END IF
STOP
