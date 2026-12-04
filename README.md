\# e-Lastik – Android Tire \& Vehicle Maintenance Application



An Android mobile application developed in \*\*Java\*\* with \*\*Android Studio\*\* and an offline-capable \*\*SQLite\*\* database to help vehicle owners and fleet/maintenance workflows check tire pressure and dimensions, calculate tire age (DOT code), track maintenance/rotation intervals, locate nearby tire service centers via \*\*Google Maps\*\*, and trigger emergency/roadside assistance.



\## Key Features



\- \*\*Smart Tire Pressure \& Size Calculator (`TireCalculatorActivity`)\*\*: Calculates recommended front/rear tire pressure values (PSI) based on vehicle type, width, aspect ratio, and rim size using local database records.

\- \*\*Vehicle \& Category-Based Tire Lookup (`VehicleQueryActivity`, `TireSearchByVehicleActivity`)\*\*: Supports filtering by vehicle category (passenger car, SUV, commercial, truck, tractor) as well as step-by-step vehicle selection (category, brand, model, year, body type, engine option—including factory reference data such as Toyota Corolla 1.8 Hybrid).

\- \*\*Tire Age / DOT Calculator (`DotCalculatorActivity`)\*\*: Parses the 4-digit DOT production code (week and year) to determine tire age and provide condition warnings across age thresholds (0–5 years, 5–10 years, 10+ years).

\- \*\*Maintenance \& Rotation Assistant (`MaintenanceActivity`, `ReminderReceiver`)\*\*: Tracks odometer mileage since the last tire rotation/service (e.g., rotation alerts) and schedules maintenance reminders/notifications using `NotificationManager` and `BroadcastReceiver`.

\- \*\*Nearby Tire Services Map (`TireShopActivity`)\*\*: Requests location permissions and integrates with \*\*Google Maps\*\* to help users find nearby tire repair and service points.

\- \*\*Emergency \& Roadside Assistance (`EmergencyHelpActivity`)\*\*: Provides quick one-tap access to emergency call (112) and roadside assistance options.

\- \*\*Role-Based User \& Admin Screens (`LoginActivity`, `RegisterActivity`, `UserDashboardActivity`, `AdminDashboardActivity`, `UserManagementActivity`)\*\*: Handles session persistence (`SharedPreferences`), user registration/login validation, and admin user status management.



\## Architecture \& Tech Stack



\- \*\*Language \& IDE\*\*: Java, Android Studio

\- \*\*Database\*\*: SQLite (`DatabaseHelper` extending `SQLiteOpenHelper` for local CRUD operations and offline availability)

\- \*\*UI \& System Components\*\*: Android Jetpack / `AppCompat`, Material Design, `ConstraintLayout`, `CardView`, `RecyclerView`, `NotificationManager`, `BroadcastReceiver`, `SharedPreferences`

\- \*\*Maps \& Location\*\*: Google Maps integration and Android location/connectivity checks



\## Project Structure (Overview)



\- `app/src/main/java/...`: Activities, adapters, model classes (POJOs), `DatabaseHelper`, and reminder/receiver logic

\- `app/src/main/res/layout/...`: XML layouts for dashboards, calculators, maintenance tools, and management screens

\- `Muhammed\_Ali\_Teymur\_242511303\_mobil\_proje\_raporu.pdf`: Course project report (Mobile Application Development, Kırşehir Ahi Evran University)



\## Author



\- \*\*Muhammed Ali Teymur\*\* – B.Sc. Computer Engineering Student, Kırşehir Ahi Evran University

\- GitHub: \[github.com/AliTeymur04](https://github.com/AliTeymur04)

\- LinkedIn: \[linkedin.com/in/muhammed-ali-teymur-973893287](https://www.linkedin.com/in/muhammed-ali-teymur-973893287)

