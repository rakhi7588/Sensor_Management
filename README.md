Sensor Management System (C Project)
Overview

This is a simple C program that lets you create and manage different types of sensors.
You can add sensors, store their data, and display all the information at the end.

The program supports three types of sensors:

Temperature
Humidity
Pressure

Each sensor stores different data depending on its type.

Features
Add up to 10 sensors
Store sensor details like ID, name, and type
Store different readings based on sensor type
Display all sensor data in a structured way

Sensor Types and Data

Temperature Sensor

Minimum value
Maximum value
Current reading

Humidity Sensor

Calibration value
Current reading

Pressure Sensor

Altitude
Current reading

How It Works

The program asks if you want to add a sensor.
If you choose yes:
Enter ID
Enter name
Select type (t = temperature, h = humidity, p = pressure)
Based on the type, you enter specific data.
Repeat until you stop or reach 10 sensors.
At the end, all sensor data is printed.

How to Compile and Run

Compile
gcc Embedded_sensor_management.c
Run
./a.out

Example Input
Want to add a sensor? enter 1. to add, 0 to skip: 1
ID: 23
Name: humidity
Type(t,h,p): h
calibration: 20
reading: 30
Example Output
Printing sensor data for Sensor 0
--ID: 23
--Name: humidity
--Type: 1
--calibration: 20.000000
--reading: 30.000000

Notes
The program uses structures, unions, and enums.
Only one type of sensor data is stored at a time using a union.
The maximum number of sensors is 10.
