# ☕ Smart Café Billing System  

A simple **JavaScript-based billing application** for a café that allows placing orders, generating bills, applying discounts, managing passwords, and viewing café reports.  
The project is beginner-friendly and demonstrates **basic JavaScript concepts** like variables, `prompt()`, `console.log()`, `document.write()`, `if-else` conditions, and `do…while` loops.  

---

## 📝 Project Description  
The system is a menu-driven program that keeps running until the user exits.  
It works both on:  
- **Console (`console.log`)**  
- **Webpage (`document.write`)**  

---

## 🛠 Features  

### 1️⃣ Place Order  
- Displays menu:  
  - Coffee (₹50)  
  - Tea (₹30)  
  - Sandwich (₹80)  
  - Pastry (₹100)  
- User can order multiple items until they choose exit.  
- Tracks:  
  - Total bill amount  
  - Total items sold  
  - Highest and lowest priced items  

---

### 2️⃣ View Bill  
- Shows:  
  - Subtotal  
  - GST (5%)  
  - Grand Total  

---

### 3️⃣ Apply Discount  
- If subtotal > ₹1000 → **20% discount**  
- If subtotal > ₹500 → **10% discount**  
- Else → No discount applied  
- Displays original bill, discount, and final bill.  

---

### 4️⃣ Change Password  
- Default password = `1234`  
- User can change password by entering the old password correctly.  
- Prevents reusing the old password.  

---

### 5️⃣ View Café Report  
- Displays:  
  - Total items sold  
  - Highest priced item  
  - Lowest priced item  
  - Average item price  

---

## 📸 Program Output 

![Program Output Screenshot](screenshots/output.png)  



## 📚 Concepts Covered  
- Variables and Data Types  
- `prompt()` input  
- `console.log()` and `document.write()` output  
- Conditional Statements (`if`, `else if`, `else`)  
- `do…while` loops for menu-driven system  
- Comparison & Logical Operators  
- String comparison for password system  

---

## 🚀 How to Run  
1. Save the project as `index.html`.  
2. Open in any modern browser (Chrome, Edge, Firefox).  
3. Follow on-screen prompts to interact with the system.  