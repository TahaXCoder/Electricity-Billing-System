# Project Setup

The project has been converted to Maven in preparation for
refactoring and migration from Swing to JavaFX.
The original application logic remains unchanged.

## Project Structure

```text
Electricity-Billing-System-Refactored/
├── lib/
│   └── rs2xml.jar
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── electricity/billing/system/
│   │   └── resources/
│   │       ├── icon/
│   │       ├── views/
│   │       └── css/
│   └── test/
│       └── java/
├── pom.xml
├── .gitignore
├── README.md
└── TempSetUp.md
```


## Setup Instructions

1. Clone the repository and open it in IntelliJ as a Maven project.

2. Install the legacy rs2xml dependency from the project root:

```powershell
mvn install:install-file "-Dfile=lib/rs2xml.jar" "-DgroupId=net.proteanit.sql" "-DartifactId=rs2xml" "-Dversion=1.0" "-Dpackaging=jar"
```

The JAR is provided in `lib/`. All other dependencies
are downloaded automatically by Maven.

3. Reload the Maven project in IntelliJ.

4. Compile the project:

```bash
mvn clean compile
```

5. Run tests:

```bash
mvn test
```

## Running the Application

- Start your local MySQL server.
- Set up the database required by the original application.
- Configure your local database credentials in `database.java`.
- Run `Splash.java`.

Do not commit your personal database credentials.

The application still uses Swing. JavaFX dependencies have
already been configured for the upcoming migration.