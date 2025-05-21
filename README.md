# Introduction
MyShuttle is a sample Java/JEE application that provides a booking system, an admin portal, and a control system for drivers. It allows users to book shuttle services, administrators to manage the system, and drivers to view their assigned fares.
The application is built using open source software, including Java and MySQL.

![](https://vstsdemodata.visualstudio.com/aa2f337f-2dbf-4700-88e5-bf4f57f49cc6/_api/_versioncontrol/itemContent?repositoryId=14c9c1ce-2de9-4198-a252-3caca0305407&path=%2F1.png&version=GBmaster&contentOnly=true&__v=5)
![](https://vstsdemodata.visualstudio.com/aa2f337f-2dbf-4700-88e5-bf4f57f49cc6/_api/_versioncontrol/itemContent?repositoryId=14c9c1ce-2de9-4198-a252-3caca0305407&path=%2F2.png&version=GBmaster&contentOnly=true&__v=5)

# Features
*   User registration and login for employees (drivers).
*   Fare booking with pickup and dropoff locations.
*   Tracking of fare details including charges, start and end times.
*   System for rating passengers and drivers.
*   Administrative portal for system management.
*   Driver control system for viewing and managing fares.

# Technology Stack
*   **Backend:** Java (Version 1.7), Java EE (Servlets, JSP)
*   **Database:** MySQL
*   **Build Tool:** Apache Maven
*   **Application Server:** Apache Tomcat 9
*   **Containerization:** Docker

# Prerequisites
To build and run MyShuttle, you will need the following software installed:
*   Java Development Kit (JDK) 1.7 or higher
*   Apache Maven
*   Docker

# Database Setup
*   The database schema is defined in `src/db/schema.sql`. This script creates the `MyShuttleDb` database and the required tables (`employees`, `fares`).
*   The database is automatically created and initialized with sample data when the application is started using `docker-compose up`. The `src/db/Dockerfile` copies `schema.sql` into the `docker-entrypoint-initdb.d` directory of the MySQL Docker image, which executes the script on startup.
*   The MySQL database service is named `db` in the `docker-compose.yml` file and exposes port 3306 within the Docker network (not mapped to host by default).

# How to Build
1.  Clone the repository to your local machine.
2.  Navigate to the root directory of the project using a terminal.
3.  Execute the following Maven command to clean the project and package the application:
    ```bash
    mvn clean package
    ```
4.  Upon successful completion, a Web Application Archive (WAR) file named `myshuttledev.war` will be generated in the `target/` directory. This WAR file is then used by the `Dockerfile` for the web service.

# How to Run
1.  Ensure Docker is installed and running on your system.
2.  Navigate to the root directory of the project where the `docker-compose.yml` file is located.
3.  Run the following command to build the Docker images and start the application and database containers:
    ```bash
    docker-compose up -d
    ```
    To view the application logs in real-time, you can run `docker-compose up` without the `-d` flag.
4.  The `web` service (application) depends on the `db` service (database), so Docker Compose will start them in the correct order.

# Accessing the Application
*   Once the Docker containers are up and running, the MyShuttle web application can be accessed in your web browser at the following URL:
    `http://localhost:8081/myshuttledev/`
*   The application is deployed to the Tomcat server within the `web` Docker container. Port `8081` on the host machine is mapped to port `8080` of the Tomcat server inside the container, as configured in `docker-compose.yml`. The context path `/myshuttledev/` is derived from the name of the WAR file.

# Testing
*   The project is configured to use JUnit and TestNG for writing and running automated tests.
*   PhantomJSDriver is included as a dependency, suggesting capabilities for headless browser testing or UI-level integration tests.
*   The Jacoco Maven plugin is integrated for generating code coverage reports.
