# 🚀 SDN Path Tracing Tool (Ryu + Mininet)

![SDN](https://img.shields.io/badge/Project-SDN%20Path%20Tracing-blue)
![Python](https://img.shields.io/badge/Python-3.x-green)
![Ryu](https://img.shields.io/badge/Controller-Ryu-orange)
![Mininet](https://img.shields.io/badge/Emulator-Mininet-red)

------------------------------------------------------------------------

## 👤 Author

-   **Name:** Vinayaka Jagadish\
-   **SRN:** PES1UG25CS855

------------------------------------------------------------------------

## 📌 Project Objective

-   Track installed flow rules\
-   Identify forwarding path of packets\
-   Display packet route across switches\
-   Validate path using network tests

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   Python\
-   Ryu SDN Controller\
-   Mininet\
-   OpenFlow 1.3\
-   Linux / Docker

------------------------------------------------------------------------

## 🧠 Concept Overview

In SDN:

-   Control plane is centralized (Ryu Controller)\
-   Data plane is handled by switches

### Workflow

1.  Switch sends packet to controller\
2.  Controller learns MAC addresses\
3.  Controller installs flow rules\
4.  Packet is forwarded\
5.  Path is logged and displayed

------------------------------------------------------------------------

## 📂 Project Structure

    .
    ├── vinayak.py  
    ├── README.md  

------------------------------------------------------------------------

## ⚙️ How to Run

### 1️⃣ Run Controller

    cd /app
    PYTHONPATH=. ryu-manager vinayak.py

### 2️⃣ Run Mininet

    sudo mn --topo linear,3 --controller remote

------------------------------------------------------------------------

## 📊 Output Screenshots

### 🔹 Controller Output

![Output1](images/output1.png)

### 🔹 Path Tracing Logs

![Output2](images/output2.png)

### 🔹 Mininet Execution

![Output3](images/output3.png)

------------------------------------------------------------------------

## 📊 Sample Output

    Packet Source : 46:cb:51:41:cd:01
    Packet Dest   : 33:33:ff:41:cd:01
    Current Switch: 2
    Path Taken    : 2 -> 3 -> 1

------------------------------------------------------------------------

## ✅ Testing

### Ping Test

    mininet> pingall

### Bandwidth Test

    mininet> h1 iperf -s &
    mininet> h2 iperf -c h1

------------------------------------------------------------------------

## 🎯 Features

-   Real-time packet path tracing\
-   MAC learning-based forwarding\
-   Centralized SDN control\
-   Works with linear topology\
-   Easy to extend

------------------------------------------------------------------------

## 🚀 Future Improvements

-   GUI visualization of paths\
-   Support for dynamic topologies\
-   Integration with REST APIs\
-   Real-time graph display

------------------------------------------------------------------------

## 🎯 Conclusion

This project demonstrates how SDN enables centralized control, efficient
routing, and real-time path tracking in modern networks.
