# Trainova

### Your Personal Fitness Tracking Platform

<p align="center">
  <strong>Plan your workouts. Track your progress. Understand your fitness.</strong>
</p>

<p align="center">
  <a href="https://trainova.infinityfreeapp.com/">
    <strong>Visit Trainova →</strong>
  </a>
</p>

---

## 1. Overview

**Trainova** is a web-based fitness tracking application designed to help users organize their training activities, monitor their progress, and manage important fitness information in one place.

The platform provides tools for creating and managing workout plans, recording exercise performance, visualizing progress, and estimating daily nutritional energy requirements.

Trainova aims to make personal fitness management more accessible through a simple, organized, and responsive web interface.

## 2. The 5Ws

| Question | Description |
|---|---|
| **Who?** | People who want to organize their workouts and monitor their fitness progress. |
| **What?** | A web application for workout management, progress tracking, personal profiles, and nutritional calculations. |
| **When?** | Whenever users want to plan a training session, record their performance, or review their progress. |
| **Where?** | Through a web browser, using the online Trainova platform. |
| **Why?** | To provide a centralized tool for managing fitness activities and making progress easier to monitor. |

## 3. Application Features

Trainova brings together several features designed to support personal fitness management.

### User Authentication

- User registration and login.
- Individual user accounts.
- Password hashing.
- Password recovery functionality.
- Session-based authentication.

### Personal Profile

Users can manage personal information used by the application, including fitness-related data.

The profile provides a central place for information needed by other application features.

### Workout Management

- Create and manage workout plans.
- Organize exercises into training sessions.
- Configure sets, repetitions, and rest periods.
- Record completed exercises.

### Progress Tracking

Users can record fitness progress and visualize their recorded data through graphical representations.

### Nutrition and Diet

Trainova includes nutritional calculations designed to help users estimate their daily energy requirements based on personal information and activity level.

---

## 4. User Interface

Trainova is designed with a clean and organized interface, making its main features accessible through a straightforward navigation experience.

The interface focuses on usability, consistency, and readability.

### Main Application Areas

| Area | Purpose |
|---|---|
| Login and Registration | Access the platform and create an account. |
| Home | Access the main application features. |
| Personal Profile | View and manage personal information. |
| Workout Plans | Organize exercises and training sessions. |
| Progress | Review recorded fitness data. |
| Nutrition | View nutritional and energy-related calculations. |

---

## 5. Workout Management Details

The workout management system allows users to organize their training sessions and keep track of the exercises included in their plans.

Each workout can contain multiple exercises, with configurable training parameters.

### Exercise Configuration

Users can manage information such as:

- Exercise name.
- Number of sets.
- Number of repetitions.
- Rest time between sets.
- Exercise completion status.

### Workout Organization

The application allows users to organize their workouts into different training days.

This makes it easier to maintain a structured routine and review the exercises associated with each session.

### Workout Management Flow

```mermaid
flowchart TD
    A["Open Workout Section"] --> B["Select Training Day"]
    B --> C["Add or Edit Exercises"]
    C --> D["Configure Sets and Repetitions"]
    D --> E["Set Rest Time"]
    E --> F["Save Workout"]
    F --> G["Review Training Session"]
```

---

## 6. Progress Tracking System

The progress tracking system helps users monitor changes over time by recording fitness-related information.

Instead of relying only on memory, users can store their progress and review previously recorded data.

### Main Capabilities

- Record progress information.
- Associate recorded data with the user's account.
- Review previous records.
- Visualize progress through charts.

### Data Visualization

Trainova uses **Chart.js** to display graphical representations of recorded information.

Charts make it easier to identify changes and understand progress over time.

### Progress Tracking Flow

```mermaid
flowchart TD
    A["Open Progress Section"] --> B["Enter Progress Data"]
    B --> C["Save Record"]
    C --> D["Retrieve Stored Data"]
    D --> E["Generate Charts"]
    E --> F["Review Progress Over Time"]
```

---

## 7. Nutrition Calculation System

Trainova includes a nutrition-related calculation system designed to help users understand their estimated daily energy requirements.

The calculations use personal profile information and activity levels to provide an estimate of daily energy expenditure.

### Daily Energy Requirements

The application uses a Total Daily Energy Expenditure (TDEE) approach.

TDEE represents the estimated amount of energy a person uses throughout the day, considering both basic bodily functions and physical activity.

### Activity Levels

The calculation takes the user's activity level into account through activity multipliers.

The activity categories include:

| Activity Level | Multiplier |
|---|---:|
| Sedentary | 1.2 |
| Lightly Active | 1.375 |
| Moderately Active | 1.55 |
| Very Active | 1.725 |
| Extremely Active | 1.9 |

### Calculation Overview

```mermaid
flowchart TD
    A["Personal Profile Information"] --> B["Calculate Basal Metabolic Rate"]
    B --> C["Select Activity Level"]
    C --> D["Apply Activity Multiplier"]
    D --> E["Estimate Daily Energy Expenditure"]
    E --> F["Display Result"]
```

The resulting value is an estimate intended for general informational purposes. It is not a medical assessment or a personalized dietary prescription.

---

## 8. Application Architecture

Trainova follows a server-based web application architecture.

The browser provides the user interface, while PHP handles server-side application logic and communicates with the MySQL database.

### Architecture Diagram

```mermaid
flowchart TD
    A["User"] --> B["Web Browser"]
    B --> C["HTML / CSS / JavaScript"]
    C --> D["PHP Application"]
    D --> E["MySQL Database"]
    E --> D
    D --> B
```

### Architecture Components

**Frontend**

Responsible for displaying application pages and providing the interface through which users interact with Trainova.

**Backend**

PHP manages application logic, authentication, data processing, and communication with the database.

**Database**

MySQL stores the information required by the application, including user-related data and fitness records.

---

## 9. Technology Stack

Trainova was developed using a combination of frontend and backend technologies.

### Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Server-side logic and application functionality. |
| MySQL | Database management and data persistence. |
| HTML5 | Application structure. |
| CSS3 | Styling and responsive layouts. |
| JavaScript | Client-side interactions. |
| Bootstrap 4 | UI components and layout system. |
| Chart.js | Data visualization and progress charts. |

### Technology Overview

```mermaid
flowchart TD
    A["Trainova"] --> B["Frontend"]
    A --> C["Backend"]
    A --> D["Database"]
    A --> E["Visualization"]

    B --> F["HTML5 / CSS3 / JavaScript"]
    B --> G["Bootstrap 4"]

    C --> H["PHP"]

    D --> I["MySQL"]

    E --> J["Chart.js"]
```

---

## 10. Database Structure

Trainova uses a relational MySQL database to store and organize application data.

The database supports the main functionalities of the platform, including:

- User account information.
- Personal profile information.
- Workout and exercise-related data.
- Fitness progress records.
- Authentication and security-related information.
- Password recovery data.

The database is accessed by the PHP backend, which handles application queries and data operations.

---

## 11. Security Implementation

Security is an important part of Trainova's development.

The application implements multiple measures to protect user accounts, manage sessions, and reduce common web application vulnerabilities.

### Security Measures

| Security Measure | Description |
|---|---|
| Password Hashing | Passwords are stored using secure password hashing functions. |
| Prepared Statements | Database queries use prepared statements to reduce SQL injection risks. |
| CSRF Protection | CSRF tokens help protect forms against cross-site request forgery. |
| Session Management | Centralized session handling and session ID regeneration are implemented. |
| Session Cookie Protection | Cookie settings include protections such as HttpOnly and SameSite. |
| Login Rate Limiting | Login attempts are limited to reduce brute-force attacks. |
| Registration Protection | Registration forms include additional anti-abuse protections. |
| Security Headers | HTTP security headers and Content Security Policy help mitigate common browser-based attacks. |
| Password Recovery Tokens | Password recovery uses securely generated tokens stored as hashes. |

These protections contribute to a more secure application, although no web application can be considered completely immune to vulnerabilities.

---

## 12. Password Recovery System

Trainova includes a password recovery process that allows users to regain access to their accounts if they forget their passwords.

The system uses a recovery token-based workflow.

### Recovery Process

1. The user requests a password reset.
2. The application generates a secure recovery token.
3. A recovery link is sent to the user's email address.
4. The user opens the link.
5. The application validates the recovery token.
6. The user sets a new password.
7. The recovery token is invalidated.

### Recovery Workflow Diagram

```mermaid
sequenceDiagram
    actor User
    participant App as Trainova
    participant DB as MySQL
    participant Email as Email Service

    User->>App: Request password recovery
    App->>DB: Store hashed recovery token
    App->>Email: Send recovery link
    Email-->>User: Deliver recovery link
    User->>App: Open recovery link
    App->>DB: Validate token
    DB-->>App: Token validation result
    App-->>User: Display password reset form
    User->>App: Submit new password
    App->>DB: Update password and invalidate token
    App-->>User: Confirm password reset
```

---

## 13. User Workflow

The main application workflow is designed to guide users through the different stages of personal fitness management.

```mermaid
flowchart TD
    A["Access Trainova"] --> B{"Have an Account?"}
    B -->|Yes| C["Login"]
    B -->|No| D["Register"]
    D --> C
    C --> E["Access Dashboard"]
    E --> F["Manage Personal Profile"]
    E --> G["Manage Workout Plans"]
    E --> H["Record Progress"]
    E --> I["View Nutrition Calculations"]
    F --> J["Personal Fitness Management"]
    G --> J
    H --> J
    I --> J
```

---

## 14. Development Process

Trainova was developed as a practical software development project, combining backend programming, frontend development, database management, and web application security.

The development process involved building the application's core functionalities and progressively improving its structure and usability.

### Development Stages

**1. Planning**

Definition of the application's purpose, main features, and general structure.

**2. Database Design**

Organization of the data required to support user accounts, profiles, workouts, and progress tracking.

**3. Backend Development**

Implementation of server-side functionality using PHP, including authentication, database operations, and application logic.

**4. Frontend Development**

Creation of the user interface using HTML, CSS, JavaScript, and Bootstrap.

**5. Feature Implementation**

Development of workout management, progress tracking, and nutritional calculations.

**6. Security Improvements**

Implementation of security measures such as password hashing, CSRF protection, session hardening, and login rate limiting.

**7. Testing and Deployment**

Testing application functionality and deploying the website to an online hosting environment.

### Development Overview

```mermaid
flowchart TD
    A["Planning"] --> B["Database Design"]
    B --> C["Backend Development"]
    C --> D["Frontend Development"]
    D --> E["Feature Implementation"]
    E --> F["Security Improvements"]
    F --> G["Testing"]
    G --> H["Deployment"]
```

---

## 15. Deployment

Trainova is deployed online using **InfinityFree** hosting.

The application can be accessed through the following address:

<p align="center">
  <a href="https://trainova.infinityfreeapp.com/">
    <strong>https://trainova.infinityfreeapp.com/</strong>
  </a>
</p>

The online version allows users to access the application through a web browser without installing the project locally.

---

## 16. Author

**Lorenzo Errighi**

Computer Science & Cybersecurity Student

Trainova is a project developed to apply and improve practical skills in:

- Web development.
- PHP backend programming.
- Relational database management.
- Frontend development.
- Web application security.
- Software design and implementation.

---

<p align="center">
  <strong>Trainova — Organize your training. Track your progress.</strong>
  <br>
  <a href="https://trainova.infinityfreeapp.com/">Visit the Website</a>
</p>
