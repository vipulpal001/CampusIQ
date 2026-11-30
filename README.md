# CampusIQ

CampusIQ is a Spring Boot student-management application.

## Run locally

Requirements: Java 17 or newer. The default configuration uses an in-memory H2
database, so no database server is needed.

```sh
./mvnw spring-boot:run
```

Open [http://localhost:8080](http://localhost:8080). To run the test suite:

```sh
./mvnw test
```

The application seeds demo accounts on startup (`admin` / `admin123`,
`faculty` / `faculty123`, and `student` / `student123`). Do not use these
credentials in a deployed environment.

## Optional services

To use MySQL instead of the default in-memory database, set `DB_URL`,
`DB_USERNAME`, and `DB_PASSWORD` for a configured database. The MySQL driver is
included.

Email-based features require `MAIL_USERNAME` and `MAIL_PASSWORD` to be set to
valid SMTP credentials. These settings are intentionally not populated with
credentials by default.

