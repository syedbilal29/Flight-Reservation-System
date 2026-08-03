# Flight Reservation System ✈️

A terminal-based Flight Reservation System written in modern C++ — no external frameworks or libraries. Includes complete user authentication, real-time seat tracking, flight search, booking workflows, and ticket cancellations with persistent file storage.

## Features

- **User authentication** — secure login and sign-up workflows with credentials saved locally. Keeps track of active user sessions via CNIC identification.
- **Persistent data storage** — all user records, flight schedules, active bookings, and seat numbers are saved in flat files (`users.txt`, `bookings.txt`, `booked.txt`) and loaded dynamically on launch.
- **Real-time flight search** — view available flights across major domestic and international routes, complete with departure/arrival times, airports, seat capacity, and pricing.
- **Ticket booking engine** — select flights and enter traveler details. Built-in validation prevents duplicate bookings for the same traveler on a single flight while dynamically updating total seat availability.
- **Reservation cancellation** — lookup active bookings by CNIC and flight number to cancel tickets, automatically freeing up seats for future travelers.
- **Personal booking manager** — view all active flight reservations and printed ticket receipts linked directly to your logged-in account.

## Tech stack

- **C++ (Standard Library)** — core application logic, control flow, and data management.
- **File I/O (`fstream`, `sstream`)** — parsing CSV-formatted records and persisting dataset state across execution cycles.
- **Parallel Arrays** — managing dynamic traveler datasets, route mappings, and seat allocations in memory.
- **Windows API (`windows.h`)** — console environment controls and screen management.

## Project structure

```text
Flight-Reservation-System/
├── src/
│   └── FRS.cpp             # Main source code (auth, menus, booking logic, file I/O)
├── docs/
│   └── Presentation.pdf    # Project presentation deck & architecture breakdown
├── data/
│   ├── users.txt           # Registered user account credentials
│   ├── bookings.txt        # Active reservation records
│   └── booked.txt         # Current booked seat count per flight
├── .gitignore              # Ignores compiled binaries (*.exe) and build artifacts
└── README.md               # Project documentation
```

## Running it locally

Compile and run the program using any standard C++ compiler on Windows (such as MinGW/GCC):

1. **Compile the source code:**
   ```bash
   g++ -o FRS src/FRS.cpp
   ```

2. **Run the executable:**
   ```bash
   ./FRS.exe
   ```

## About

A console-based project built to practice core C++ programming fundamentals, memory management, complex logic flows, and persistent file-handling mechanics.

Built by Syed Bilal Sherazi.
