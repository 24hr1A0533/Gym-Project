# FitTrack - Gym Management System

## Run with the included H2 database

```powershell
cd backend
mvn spring-boot:run
```

Open http://localhost:8080

Demo login: `admin` / `admin123`

## Run with MySQL

1. Create the database with `database/schema.sql`, or let Hibernate create/update tables.
2. Update `backend/src/main/resources/application-mysql.properties` with your MySQL username and password.
3. Run:

```powershell
cd backend
mvn spring-boot:run -Dspring-boot.run.profiles=mysql
```

## Main REST endpoints

- `POST /api/members`, `GET /api/members`, `PUT /api/members/{id}`, `DELETE /api/members/{id}`
- `POST /api/trainers`, `GET /api/trainers`
- `GET|POST /api/membership-plans`, `POST /api/memberships`
- `POST /api/attendance/check-in`, `PUT /api/attendance/{id}/check-out`
- `POST /api/payments`, `GET /api/payments/member/{id}`
- `POST /api/workouts`, `GET /api/workouts/member/{id}`
- `GET /api/dashboard`



<img width="1917" height="1062" alt="image" src="https://github.com/user-attachments/assets/9e18c116-2a40-4c8a-9327-3bd241578ab9" />
<img width="1911" height="1031" alt="image" src="https://github.com/user-attachments/assets/973ac36c-9fe4-40c8-a770-4b49609392f9" />
<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/1ba10ce6-cf9e-4b2a-a63b-d95e59631bdf" />


