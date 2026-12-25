# PROG101_ASSIGNMENT1_MARIAMA_WURIE_905007009_DIT02F
## Description
In many clinics in Freetown, nurses run out of essential medicines like Paracetamol, Amoxicillin, ORS and Malaria drugs because nobody checks stock on time. Sometimes medicines also expire on the shelf because nobody checks expiry dates. Patients go home without medicine and clinics waste money.

This project is a Clinic Essential Medicine Stock and Reorder Check System. It helps the nurse to check essential medicines every day before she gives medicine to patients. The system checks if medicine is safe to use, if it is running low, or if it is about to expire.

The nurse enters three things for each medicine:
- Medicine Name
- Units in Stock
- Days to Expiry

The system then gives one clear message for each medicine. It also gives a Session Audit Summary at the end, so the nurse and the clinic manager can see how many medicines are OK, how many are low-stock, and how many are near-expiry.

## Proposed Solution

This system helps the nurse to check essential medicines every day. The nurse enters:
- Medicine Name
- Units in Stock
- Days to Expiry

The system then tells her:
- NEAR-EXPIRY - if expiry is 14 days or less - DANGER, do not give this medicine
- LOW-STOCK - if stock is 20 units or less - REORDER NOW
- OK - if stock and expiry are both safe
- INVALID INPUT - if name is empty or numbers are negative

At the end, it shows a Session Audit Summary: how many medicines were valid, how many are low-stock, how many are near-expiry.

Why expiry is checked FIRST: Expired medicine is dangerous even if you have many. Safety comes before stock.

## Beneficiaries

- Patients in Sierra Leone will always get medicine - no more stock-outs
- Nurses will not give expired medicine to patients - safer health care
- Doctors will know which medicines need ordering
- Clinic managers can see at a glance which medicines need ordering
- PHUs, community clinics and pharmacies in Freetown and rural areas can use it for free
- Students can learn programming logic, flowchart, pseudocode and GitHub from this project

## Technologies Used

- Flowgorithm - to design flowchart and test logic
- GitHub - to store code, report and documentation
- Markdown (.md) - to write README and Report

## NPM Packages Used

- None - This Assignment 1 is Logic Design only (Flowgorithm). No JavaScript / NPM needed yet.

## Pseudocode
## Flowchart

![Main Flowchart](main-flowchart.png)

Flow: START -> Initialise Counters -> Input count -> FOR Loop -> Input Medicine -> Validate? -> Check Expiry -> Check Stock -> Display Status -> Update Counters -> Audit Summary -> STOP

Symbols: Oval = Start/Stop, Parallelogram = Input/Output, Rectangle = Process, Diamond = Decision

## Website / Application Interface

When the program runs in Flowgorithm, the user sees:
- Enter how many medicines to check?
- Enter medicineName:
- Enter units:
- Enter daysToExpiry:
- The system displays OK / LOW-STOCK / NEAR-EXPIRY / INVALID INPUT
- At the end it displays Audit Complete, OK Count, Low Count, Near Expiry Count

## Test Results

- Paracetamol, 100, 30 = OK
- Paracetamol, 10, 30 = LOW-STOCK
- Paracetamol, 100, 10 = NEAR-EXPIRY
- Paracetamol, -5, 30 = INVALID INPUT
- Amoxicillin, 10, 30 = LOW-STOCK
- Paracetamol, 100, 60 = OK
- Audit Example: OK Count = 1, Low Count = 1, Near Expiry Count = 0

## SDG Alignment

### SDG 3: Good Health and Well-being

This system ensures essential medicines are available and safe for patients. This is a Digital Public Good idea because any clinic can reuse it for free.

## License

This project is licensed under the MIT License - see LICENSE file. It is Open Source and Free. Everybody can use it, copy it and improve it. You do not pay for it. Everybody can collaborate with it.

## How To Run

- Download and install Flowgorithm
- Download ClinicMedicineStockCheck.fprg from this repo
- Double-click the .fprg file to open it in Flowgorithm
- Click the Green Play Button (Run)
- Enter how many medicines you want to check, e.g. 2
- For each medicine, enter Name, Units, Days to Expiry
- See the Status and Audit Summary
