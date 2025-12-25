# Dmoney Transaction API Chaining Using JMeter
**Simulating agent deposits, customer transfers, and merchant payments with CSV-driven API tests and assertions**

## Project Description
This project implements **API chaining tests for the Dmoney system** using Apache JMeter. Transactions are validated with **assertions**, and results are captured via **HTML reports**. Tests were executed via CMD.

---

## What Has Been Done
- Created a JMeter test plan (`dmoney.jmx`) for Dmoney API  
- Implemented API chaining for:
  - Agent deposits
  - Customer transfers
  - Customer payments  
- Used **CSV-driven test data** for dynamic inputs  
- Randomized transaction amounts using JMeter controllers  
- Added assertions to ensure all transactions are successful  
- Generated **HTML reports** and captured request summaries

---

## Prerequisites
- Apache JMeter 5.6+  
- Java JDK 8+  

---

## How to Run the Tests
1. Open CMD and navigate to the project folder containing `dmoney.jmx`  
2. Run the test using:
   ```bash
   jmeter -n -t dmoney.jmx -l result.jtl -e -o Reports


## Screenshots
**Requests Summary** 
<img width="1550" height="774" alt="Dmoney requests summary" src="https://github.com/user-attachments/assets/80aace6e-8163-49e4-8606-74d785b00cca" />

**HTML Statistics**  
<img width="1552" height="579" alt="Dmoney statistics" src="https://github.com/user-attachments/assets/0b6e9775-fe78-41a2-b0c4-720891c279cf" />

---

## Author

**Syed Shahanur Mahmud Pranto**  
📧 [Prantosm33@gmail.com](mailto:Prantosm33@gmail.com)

