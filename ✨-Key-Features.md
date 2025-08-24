
This repository contains the source code for the RESTful backend API of the SLGPS Bus Tracking System. This powerful and secure API is built with Laravel and is designed to serve a decoupled frontend application, such as a React SPA.
The API provides a complete solution for managing a fleet of buses, drivers, routes, and schedules, and includes real-time GPS location tracking with automated alert generation.

1.Secure Authentication: Token-based authentication for users powered by Laravel Sanctum.

2.Role-Based Access Control (RBAC): Utilizes Laravel Gates to ensure that only users with appropriate roles (e.g., 'Admin', 'Manager') can perform sensitive actions.

3.Full CRUD Functionality: Comprehensive, secure endpoints for managing all core resources:
  💣Users
  💣Buses
  💣Drivers
  💣Routes
  💣Schedules

4. Real-Time GPS Tracking:
  * A dedicated endpoint to receive live location pings from GPS devices.
  * Endpoints to provide the latest known location of all buses or a single bus for display on a live map.

5.Automated Alerting: The system automatically generates "Overspeed" alerts when a bus reports a speed exceeding a configurable limit.

6.Device Authentication: A custom middleware provides secure authentication for IoT/GPS devices using a static API key.

7.Dashboard Analytics: A single endpoint to retrieve high-level statistics for the admin dashboard (total buses, online buses, active alerts, etc.).

8.Optimized Responses: Uses Laravel API Resources to transform and format all JSON responses, ensuring a clean and consistent data structure for the frontend.

🛠️ Tech Stack

Backend Framework: Laravel 12
Language: PHP 8.2+
Database: MySQL
Authentication: Laravel Sanctum