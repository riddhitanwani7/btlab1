# Spring Boot Fintech Application

A complete Spring Boot application with authentication, authorization, and route protection using Spring Security and BCrypt password hashing.

## Features

- **Authentication**: User registration and login with BCrypt password hashing
- **Authorization**: Role-based access control (USER, ADMIN)
- **Route Protection**: Different access levels for different routes
- **Session Management**: Spring Security session-based authentication
- **Database**: H2 in-memory database with JPA
- **Templates**: Thymeleaf templates with modern UI

## Project Structure

```
src/main/java/com/fintech/
├── config/
│   ├── SecurityConfig.java
│   └── WebMvcConfig.java
├── controller/
│   ├── AuthController.java
│   ├── CalculatorController.java
│   └── TestController.java
├── dto/
│   ├── LoginRequest.java
│   └── SignupRequest.java
├── entity/
│   └── User.java
├── exception/
│   └── GlobalExceptionHandler.java
├── repository/
│   └── UserRepository.java
├── service/
│   ├── AuthService.java
│   └── UserDetailsServiceImpl.java
└── FintechApplication.java
```

## Route Protection

### Public Routes (No Authentication Required)
- `/login` - Login page
- `/signup` - Registration page
- `/fd-calculator` - FD Calculator (accessible to everyone)

### Protected Routes (Authentication Required)
- `/test` - Protected test page
- `/logout` - Logout functionality

### Role-Based Access for FD Calculator
- **Unauthenticated users**: Basic calculator view
- **Authenticated users**: Enhanced features
- **Admin users**: Full administrative access

## How to Run

### Prerequisites
- Java 11 or higher
- Maven 3.6 or higher

### Steps to Run

1. **Clone or download the project**

2. **Navigate to the project directory**
   ```bash
   cd fintech-app
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

4. **Access the application**
   - Main application: http://localhost:8080
   - H2 Database Console: http://localhost:8080/h2-console
     - JDBC URL: `jdbc:h2:mem:testdb`
     - Username: `sa`
     - Password: `password`

## Usage

### 1. Registration
1. Go to http://localhost:8080/signup
2. Create a new account with username and password
3. You'll be redirected to the login page

### 2. Login
1. Go to http://localhost:8080/login
2. Enter your credentials
3. Upon successful login, you'll be redirected to `/test`

### 3. Testing Different Access Levels

#### FD Calculator Access
- **Without login**: Visit http://localhost:8080/fd-calculator
  - Shows basic calculator for everyone
- **With user login**: Visit http://localhost:8080/fd-calculator
  - Shows enhanced features for registered users
- **With admin login**: Visit http://localhost:8080/fd-calculator
  - Shows administrative features

#### Protected Pages
- **Without login**: Trying to access `/test` will redirect to login
- **With login**: Can access `/test` and see personalized content

### 4. Logout
- Use the logout button on any authenticated page
- Or visit http://localhost:8080/logout

## Default Admin Account

The application includes a default admin account:
- **Username**: `admin`
- **Password**: `admin`
- **Role**: `ADMIN`

## Database

The application uses H2 in-memory database:
- **Type**: In-memory H2 database
- **Auto-creation**: Tables are created automatically on startup
- **Data persistence**: Data is lost when the application stops

## Security Features

- **Password Hashing**: BCrypt password encoder
- **Session Management**: Spring Security session-based authentication
- **CSRF Protection**: Disabled for simplicity (can be enabled in production)
- **Role-based Authorization**: Different views based on user roles

## Customization

### Adding New Routes
1. Create a new controller method
2. Configure security in `SecurityConfig.java`
3. Create corresponding Thymeleaf template

### Adding New Roles
1. Update the `User` entity
2. Modify `AuthService` to assign roles
3. Update security configuration
4. Create role-specific templates

### Database Changes
1. Modify the `User` entity
2. Update `UserRepository` if needed
3. The database schema will be automatically updated

## Troubleshooting

### Common Issues

1. **Port already in use**
   - Change the port in `application.properties`
   - Or kill the process using the port

2. **Database connection issues**
   - Check H2 console at http://localhost:8080/h2-console
   - Verify database configuration in `application.properties`

3. **Template not found**
   - Ensure templates are in `src/main/resources/templates/`
   - Check template names match controller return values

## Production Considerations

For production deployment:

1. **Database**: Replace H2 with a production database (MySQL, PostgreSQL)
2. **Security**: Enable CSRF protection
3. **HTTPS**: Configure SSL/TLS
4. **Logging**: Configure proper logging
5. **Monitoring**: Add health checks and monitoring
6. **Environment**: Use environment-specific properties files

## Technologies Used

- **Spring Boot 2.7.0**
- **Spring Security**
- **Spring Data JPA**
- **H2 Database**
- **Thymeleaf**
- **BCrypt**
- **Maven**

## License

This project is for educational purposes. 