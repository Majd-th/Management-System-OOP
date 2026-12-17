# Smart House Power Management System (Java OOP)

A Java console application modeling a household room-and-device management system with separate Admin and User command-line menus, built around a `Device` inheritance hierarchy (`Light` and `Appliance`), `Room` collections, and a `ManagementSystem` controller.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Installation and Setup](#installation-and-setup)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)

## Overview

The Smart House Power Management System organizes household rooms and electronic devices through object-oriented design in Java. It provides a menu-driven command-line interface where an administrator can configure credentials, day/night mode, device power statuses, rooms, and devices, while a user/control mode can inspect rooms, devices, and power consumption or switch devices and rooms on and off.

It is intended as an object-oriented programming project and portfolio reference demonstrating inheritance, method overriding/overloading, encapsulation, and collection-based state coordination in Java.

## Key Features

### Device Hierarchy (`Device`, `Light`, `Appliance`)
- `Device` models electronic devices with `id`, `name`, `status` (`0` = Off, `1` = On, `2` = Standby), `maxPowerConsumption` (default `50`), `critical`, and a static `uniqueid` tracker for IDs in `100..999`, along with `turnOn()`, `turnOff()`, `getCurrentConsumption()`, and `toString()`.
- `Light` extends `Device` with `adjustable`, brightness `level` (`0..100`, default `100`), a static `nbOfLights` counter, overloaded `turnOn()` and `turnOn(int level)`, brightness-proportional `getCurrentConsumption()`, and `toString()`.
- `Appliance` extends `Device` with `powerLevels`, `currentLevel`, `noisy`, a static `nbOfAppliances` counter, overloaded `turnOn()` and `turnOn(int level)`, `getCurrentConsumption()`, and `toString()`.

### Room and System Management (`Room`, `ManagementSystem`)
- `Room` stores `code`, `description`, and `ArrayList<Device> devicesList`, supporting adding/removing devices, searching by device ID, counting `Light` and `Appliance` instances (`getNbLights()`, `getNbAppliances()`), summing device power (`getCurrentConsumption()`), and formatting full or brief output (`toString()`, `toBreifString()`).
- `ManagementSystem` coordinates `ArrayList<Room> rooms`, `adminPassword`, `userPassword`, `maxAllowedPower` (`10000`), day/night state (`day`, `setDayTime()`, `setNightTime()`), and `waitingListDay` / `waitingListPower` lists.
- Enforces password complexity (`passwordValid`: at least 8 characters with uppercase, lowercase, and digit characters) when updating admin or user passwords, and provides room/device lookup and power-off operations (`turnOnDevice`, `turnOffDevice`, `shutDownOneRoom`, `shutDownAllDevices`).

### Interactive CLI (`Main`)
- Initializes a sample `ManagementSystem("admin", "user")` and sample entities (`Room`, `Device`, `Appliance`, `Light`) and runs a continuous menu loop.
- Separates Admin mode (options `1`–`6`) and User/control mode (options `1`–`13`) with role password checks.
- Note: `ManagementSystem` defines `maxAllowedPower`, `waitingListDay`, and `waitingListPower` (and `Main` exposes menu options to view them), while automatic waiting-list queueing and power-cap enforcement during device switching are not yet wired into `ManagementSystem`.

## Technology Stack

- **Frontend:** N/A (command-line interface)
- **Backend:** N/A
- **Database:** N/A
- **APIs and integrations:** N/A
- **Infrastructure and tools:** Java, Java Standard Library (`java.util.Scanner`, `java.util.ArrayList`)

## Architecture

The system follows a layered object-oriented structure across six classes:

- `Main`: Reads CLI input and routes actions between Admin and User/control menus.
- `ManagementSystem`: Central controller holding rooms, role passwords, day/night mode flag, power threshold field, and waiting-list collections.
- `Room`: Encapsulates room metadata (`code`, `description`) and a list of `Device` instances.
- `Device`, `Light`, `Appliance`: Superclass and subclasses implementing power state, consumption calculation, and string formatting.

```mermaid
flowchart TD
    Main["Main (CLI Menus)"] --> MS["ManagementSystem (Controller)"]
    MS --> Room["Room (ArrayList&lt;Device&gt;)"]
    Room --> Device["Device"]
    Device --> Light["Light"]
    Device --> Appliance["Appliance"]
```

## Installation and Setup

### Prerequisites
- Java Development Kit (JDK) providing `javac` and `java`.

### Setup and Run
No external libraries, build files, or environment variables are required.

1. Place the source files in a working directory as `Device.java`, `Light.java`, `Appliance.java`, `Room.java`, `ManagementSystem.java`, and `Main.java` (matching the public class names).
2. Compile the classes:
   ```bash
   javac *.java
   ```
3. Run the application:
   ```bash
   java Main
   ```

## Testing

This project does not include an automated unit-test suite, and the code was not executed in this environment. Manual verification is performed interactively through the `Main` CLI menus by testing Admin mode (options `1`–`6`) and User/control mode (options `1`–`13`), including password validation, adding/searching/removing rooms and devices, toggling day/night mode, and turning devices or rooms on and off.

## Project Structure

```text
.
├── Device.java           # Base electronic device class and ID uniqueness tracking
├── Light.java            # Adjustable/non-adjustable light subclass
├── Appliance.java        # Power-level and noise-flag appliance subclass
├── Room.java             # Room container and device aggregation/queries
├── ManagementSystem.java # Central controller for rooms, passwords, and modes
└── Main.java             # Console entry point and Admin/User menus
```

## Future Improvements

- Add automated unit tests (such as JUnit tests) covering password validation, room/device CRUD and lookup operations, brightness/consumption calculations, and menu flows.
- Implement waiting-list queueing (`waitingListDay`, `waitingListPower`) and `maxAllowedPower` checks in `ManagementSystem` if automatic load/time scheduling is desired.
- Add null checks on room/device lookups in `Main` before calling methods on returned objects, and verify room/device assignment paths in Admin device creation and deletion.
- Add a `build.gradle` or `pom.xml` file if standardizing builds or dependencies in the future.
