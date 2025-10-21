# Automatic-Railway-Gate-Control-System-using-verilog
he Automatic Railway Gate Control System is designed using Verilog Hardware Description Language (HDL), implementing a finite state machine (FSM) that automates gate operations based on real time train detection.
The system utilizes infrared (IR) sensors to detect approaching and departing trains.
These sensor inputs are processed by the Verilog FSM deployed on an FPGA, which controls the gate motor and activates warning indicators such as buzzers. This ensures that
the gate closes before a train arrives and reopens promptly after it departs, minimizing
human intervention and improving safety.
To enhance the system’s responsiveness and scalability, an IoT extension is integrated using an ESP32 microcontroller. This module reads the FSM’s output signals and
transmits real-time status updates to drivers or control centers via mobile notifications
or dashboard displays. The combination of hardware-level automation and cloud-based
alerting provides a robust, intelligent infrastructure for modern railway safety systems.
This project aims to deliver a reliable, real time, and scalable solution for railway gate
automation by merging deterministic Verilog logic with smart connectivity features
