# 🏠 Smart Home Automation System Using C

## 📌 Project Overview
The Smart Home Automation System is a menu-driven C programming project that allows users to control and monitor different home appliances through a console-based interface.

The project simulates a smart home environment where users can switch appliances ON or OFF, check their current status, and estimate electricity consumption.

## 🎯 Objectives
- To understand the practical applications of C programming.
- To simulate smart home appliance control.
- To monitor the status of connected appliances.
- To calculate estimated electricity consumption.
- To promote energy awareness and efficient electricity usage.

## ⚙️ Features

1. **Light Control:** Turn lights ON or OFF.
2. **Fan Control:** Turn the fan ON or OFF.
3. **AC Control:** Turn the air conditioner ON or OFF.
4. **Television Control:** Turn the television ON or OFF.
5. **Device Status:** View the current status of all appliances.
6. **Electricity Consumption:** Calculate estimated hourly energy usage.
7. **Home Energy Report:** Display active and inactive appliances along with estimated hourly and daily energy consumption.
8. **Exit:** Safely exit the application.

## 💻 Technologies Used
- Programming Language: C
- Compiler: GCC
- Interface: Console-Based
- Header File: stdio.h

## 🧠 C Programming Concepts Used
- Variables and Data Types
- While Loop
- Switch-Case Statements
- If-Else Statements
- User Input and Output
- Arithmetic Operations
- Logical Operators
- Conditional (Ternary) Operator

## ⚡ Electricity Consumption Calculation

The system uses assumed power ratings for calculating electricity consumption.

| Appliance | Power Consumption |
|---|---:|
| Light | 0.100 kW |
| Fan | 0.075 kW |
| Air Conditioner | 1.500 kW |
| Television | 0.100 kW |

**Formula:**

Hourly Energy Consumption (kWh) = Sum of power ratings of all active appliances.

Daily Energy Consumption = Hourly Consumption × 24

*Note: These values are estimates based on assumed appliance ratings, not actual sensor measurements.*

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open the project in a C compiler or IDE.
3. Save the source code as `SmartHome.c`.
4. Compile the program using GCC:

```bash
gcc SmartHome.c -o SmartHome
```

5. Run the executable:

```bash
./SmartHome
```

For Windows:

```bash
SmartHome.exe
```

## 📷 Project Output

The program provides a console-based menu to control appliances and view energy reports.

Add your project output screenshots in this section.

Example screenshots:
- Main Menu
- Device Status
- Electricity Consumption
- Home Energy Report

## 🔮 Future Improvements
- Add password-based authentication.
- Introduce fan speed control.
- Add AC temperature adjustment.
- Calculate estimated monthly electricity bills.
- Add daily and monthly energy reports.
- Integrate IoT devices for real-time appliance control.

## 👩‍💻 Developed By
**Priyanshi Khandelwal**

BTech – Computer Science and Engineering (AI & ML)

## 📄 Project Type
Academic / Personal Learning Project

---

⭐ If you find this project useful, consider giving this repository a star!
