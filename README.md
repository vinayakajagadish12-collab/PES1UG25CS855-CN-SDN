# 🚀 SDN Path Tracing Tool (Ryu + Mininet)

A Software Defined Networking (SDN) based project developed using **Ryu
Controller** and **Mininet** to identify, trace, and display the
forwarding path taken by packets across switches in a virtual network.

------------------------------------------------------------------------

## 👤 Author

-   Name: Vinayaka Jagadish\
-   SRN: PES1UG25CS855

------------------------------------------------------------------------

## 📌 Project Objective

The objective of this project is to:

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

Workflow: 1. Switch sends packet to controller\
2. Controller learns MAC addresses\
3. Controller installs flow rules\
4. Packet is forwarded\
5. Path is logged and displayed

------------------------------------------------------------------------

## 📂 Project Structure

. ├── vinayak.py\
├── README.md

------------------------------------------------------------------------

## ⚙️ How to Run

### Run Controller

cd /app\
PYTHONPATH=. ryu-manager vinayak.py

### Run Mininet

sudo mn --topo linear,3 --controller remote

------------------------------------------------------------------------

## 📊 Sample Output

Packet Source : XX\
Packet Dest : XX\
Current Switch: X\
Path Taken : 2 -\> 3 -\> 1

------------------------------------------------------------------------

## ✅ Testing

Ping: mininet\> pingall

Bandwidth: mininet\> h1 iperf -s &\
mininet\> h2 iperf -c h1

------------------------------------------------------------------------

## 🎯 Conclusion

This project demonstrates how SDN enables centralized control, efficient
routing, and real-time path tracking in modern networks.
