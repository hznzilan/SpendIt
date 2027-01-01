# SpendIt
## Personal Expense Tracking Application

## 1. Group Members

| No. | Name | Matric Number | Assigned Role |
|---|---|---|---|
| 1 | HANI ZAFEERA BINTI NORAZILAN | 2311120 | UI/UX & Transaction Management Developer |
| 2 | TUAN AMNI BINTI TUAN ISMAIL | 2316232 | Dashboard & Financial Analytics Developer |
| 3 | NOOR SHEEREEN IMAN BINTI ZAINAL ABIDIN | 2315342 | Authentication & Database Developer |

### Task Division

| Member | Modules Owned | Responsibilities |
|---|---|---|
| HANI ZAFEERA | Income & Expense Management, Transaction History | App theme and shared widgets; add, edit and delete transactions; form validation; transaction list, search and filters |
| TUAN AMNI BINTI TUAN ISMAIL | Financial Dashboard, Financial Analytics & Reports | Balance and totals; recent transactions; charts and monthly summaries; PDF report export |
| NOOR SHEEREEN IMAN BINTI ZAINAL ABIDIN | User Authentication, Monthly Budget Management | Firebase setup; registration, login and logout; profile screen; Firestore structure and security rules; budget limits and warnings; named routes |

All members will test their own modules, commit their own code regularly and contribute to the documentation.

---

## 2. Project Title

**SpendIt: Development of a Personal Expense Tracking and Budget Management Mobile Application Using Flutter and Firebase**

---

## 3. Introduction

### 3.1 Background

Managing personal finances is an important aspect of everyday life, particularly for university students and young adults who need to manage their limited financial resources. However, many individuals struggle to keep track of their daily spending, monitor their monthly expenses and maintain a proper budget.

Without a systematic method of recording financial activities, users may find it difficult to identify unnecessary spending, control their expenses and understand their overall financial situation.

To address this issue, this project proposes the development of a Personal Expense Tracking Application using Flutter and Firebase. The application will provide users with a convenient platform to record their income and expenses, manage monthly budgets and analyse their spending habits through visual charts and financial summaries.

The application will use Firebase Authentication to manage user accounts and Cloud Firestore to store financial records securely. It will also provide a PDF report export function, allowing users to generate and review their financial summaries.

### 3.2 Problem Statement

Many individuals, especially university students and young adults, face difficulties managing their personal finances due to inconsistent expense recording and a lack of financial monitoring.

Some users rely on manual calculations, written notes or basic spreadsheets to record their spending. These methods can be inconvenient and make it difficult to monitor expenses regularly.

Furthermore, users may not have a clear overview of their spending patterns or how much money remains within their monthly budget. This can lead to overspending and poor financial management.

Therefore, a mobile-based expense tracking application is proposed to simplify financial recording, improve budget monitoring and provide users with a clearer understanding of their spending habits.

### 3.3 Project Motivation

The motivation behind this project is to develop a simple and user-friendly mobile application that encourages better personal financial management.

By combining transaction recording, budget monitoring and financial analytics in one platform, the application aims to help users become more aware of their spending behaviour and make better financial decisions.

The application also provides an opportunity for the development team to apply mobile application development concepts, including Flutter UI development, Firebase integration, database management and state management.

### 3.4 Relevance

SpendIt falls under the Productivity / Utilities domain. It encourages users to spend within their means and avoid waste, in line with Islamic values. All content, images and features will be Shariah-compliant, and the application will not contain advertising.

---

## 4. Objectives

The objectives of this project are:

1. To develop a mobile application using Flutter that allows users to record and manage their daily income and expenses.

2. To implement a monthly budget management system that enables users to set spending limits and monitor their remaining budgets.

3. To provide financial analytics through visual charts and summaries to help users understand their spending patterns.

4. To integrate Firebase Authentication and Cloud Firestore for user account management and financial data storage.

5. To provide a PDF financial report export function that allows users to review and retain their financial records.

### Success Measures

| Objective | How we will measure it |
|---|---|
| 1 | A user can record a transaction in under 30 seconds, and can edit or delete it |
| 2 | A warning appears when spending reaches 80% of a budget limit, and again when it exceeds the limit |
| 3 | Chart and summary totals match the recorded transactions for the selected month |
| 4 | Users can register, log in and log out, and cannot open another user's records |
| 5 | A user can export a monthly PDF report with totals that match the Analytics screen |

---

## 5. Target Users

The proposed application is designed for individuals who want to manage and monitor their personal finances more effectively.

### Primary Target Users

**University and College Students**

Students who receive allowances, scholarships or part-time income and need to monitor their daily spending, manage limited budgets and control unnecessary expenses.

### Secondary Target Users

**Young Adults**

Individuals who are beginning to manage their own financial responsibilities and want to develop better spending habits.

**Working Individuals**

Employees who want to monitor their monthly income, expenses and personal budgets.

**General Individuals**

Anyone interested in recording financial transactions and understanding their personal spending patterns.

---

## 6. Features & Functionalities

The application consists of six main functional modules.

### 6.1 User Authentication

This module allows users to create and access their personal accounts.

Functionalities:
- User registration using name, email and password.
- User login using email and password.
- User logout.
- Authentication validation.
- Access to individual financial records.

Technology: Firebase Authentication.

### 6.2 Financial Dashboard

The dashboard provides an overview of the user's financial situation.

Functionalities:
- Display total income.
- Display total expenses.
- Calculate available balance.
- Display recent transactions.
- Display monthly financial summaries.
- Navigate to other application modules.

The available balance is calculated using:

Available Balance = Total Income − Total Expenses

### 6.3 Income & Expense Management

This module allows users to record and manage their financial transactions.

Functionalities:
- Add new income transactions.
- Add new expense transactions.
- Select transaction categories.
- Enter transaction amount.
- Add transaction descriptions.
- Select transaction dates.
- Edit existing transactions.
- Delete existing transactions.

Example transaction categories:

**Income:**
- Allowance
- Salary
- Scholarship
- Part-time Income
- Other Income

**Expenses:**
- Food & Beverages
- Transportation
- Education
- Shopping
- Bills & Utilities
- Entertainment
- Healthcare
- Others

### 6.4 Transaction History

This module allows users to review their previously recorded transactions.

Functionalities:
- Display all recorded transactions.
- View transaction details.
- Filter transactions by income or expense.
- Filter transactions by category.
- Filter transactions by date or month.
- Search transactions using descriptions.

### 6.5 Monthly Budget Management

This module allows users to establish and monitor their monthly spending limits.

Functionalities:
- Create monthly budgets.
- Set spending limits for individual categories.
- View total budget allocation.
- Monitor spending progress.
- Display remaining budget.
- Show budget warning indicators when spending approaches or exceeds the limit.

Budget calculations:

Remaining Budget = Budget Limit − Total Expenses

Budget Usage (%) = (Total Expenses ÷ Budget Limit) × 100

### 6.6 Financial Analytics & Reports

This module provides visual representations of the user's financial activities.

Functionalities:
- Display expense distribution by category.
- Display monthly expense charts.
- Compare total income and expenses.
- Identify the highest spending categories.
- Generate monthly financial summaries.
- Export financial reports in PDF format.

The analytics module will use charts and graphical representations to make financial information easier to understand.

---

## 7. UI Mock-up

The application will include the following key interface designs to provide a simple and user-friendly experience.

![Mock-ups of the eight SpendIt screens](mockups.png)

### 7.1 Login Screen
Allows existing users to access their accounts using their email and password.

### 7.2 Registration Screen
Allows new users to create an account by entering their personal information.

### 7.3 Dashboard Screen
Displays the user's available balance, total income, total expenses and recent transactions.

### 7.4 Add Transaction Screen
Provides a form for users to record new income or expense transactions.

### 7.5 Transaction History Screen
Displays recorded transactions with search and filtering functions.

### 7.6 Budget Management Screen
Allows users to set monthly spending limits and monitor their budget progress.

### 7.7 Analytics Screen
Displays financial summaries, spending distribution and graphical reports.

### 7.8 Profile & Settings Screen
Allows users to view their account information and log out.

### UI Design References

The application will adopt a clean, modern and minimal interface with consistent typography, colours, icons and navigation elements. The design will follow Material Design 3.

---

## 8. Architecture / Technical Design

### 8.1 Development Technologies

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development framework |
| Dart | Main programming language |
| Firebase Authentication | User authentication and account management |
| Cloud Firestore | Cloud database for storing user transactions and budgets |
| Provider | Application state management |
| fl_chart | Display financial charts and graphical data |
| intl | Date and currency formatting |
| pdf | Generate PDF financial reports |
| printing | Preview, print and share generated PDF reports |
| GitHub | Source code management and team collaboration |

### 8.2 Application Architecture

The application will follow a modular architecture to separate user interface components, data models and application services.

**Presentation Layer**
- Login and registration screens.
- Dashboard screen.
- Transaction screens.
- Budget screen.
- Analytics screen.
- Profile and settings screens.

**Business Logic Layer**
- Authentication logic.
- Transaction management logic.
- Financial calculation logic.
- Budget monitoring logic.
- Analytics processing.
- PDF report generation.

**Data Layer**
- Firebase Authentication.
- Cloud Firestore.
- User data retrieval and storage.
- Transaction and budget records.

### 8.3 State Management

The application will use the Provider package for state management.

Provider will manage shared application data and update relevant user interfaces when financial records are added, edited or deleted.

For example, when a user records a new expense, the transaction list and financial dashboard will update to reflect the latest information.

### 8.4 Navigation Structure

The application will use named routes for navigation between screens.

Proposed navigation flow:

- `/login` – Login screen.
- `/register` – Registration screen.
- `/dashboard` – Main dashboard.
- `/add-transaction` – Add transaction screen.
- `/transaction-history` – Transaction history screen.
- `/budget` – Budget management screen.
- `/analytics` – Financial analytics screen.
- `/profile` – User profile screen.

### 8.5 Widget Structure

The diagram shows the main widgets on each screen.

```mermaid
flowchart LR
    P["MultiProvider"] --> A["MaterialApp (named routes)"]
    A --> B["Login and Registration"]
    A --> C["Dashboard"]
    A --> D["Add Transaction"]
    A --> E["Transaction History"]
    A --> F["Budget"]
    A --> G["Analytics"]
    A --> H["Profile"]
    B --> B1["Form, text fields, buttons"]
    C --> C1["Balance card, ListView of transactions"]
    D --> D1["Form, category GridView, date picker"]
    E --> E1["Search field, filter chips, ListView"]
    F --> F1["Budget cards, progress bars"]
    G --> G1["Charts, summary cards, PDF button"]
    H --> H1["Account details, logout button"]
```

---

## 9. Data Model

The application will use Cloud Firestore as its primary database to store user information, financial transactions and monthly budgets.

### 9.1 Firestore Database Structure

The database will consist of three main collections.

```mermaid
erDiagram
    USERS ||--o{ TRANSACTIONS : records
    USERS ||--o{ BUDGETS : sets
    USERS {
        String userId PK
        String name
        String email
        Timestamp createdAt
    }
    TRANSACTIONS {
        String transactionId PK
        String userId FK
        String type
        Number amount
        String category
        String description
        Timestamp date
        Timestamp createdAt
    }
    BUDGETS {
        String budgetId PK
        String userId FK
        String category
        Number monthlyLimit
        Number month
        Number year
        Timestamp createdAt
    }
```

**Collection 1: users**

Stores registered user information.

| Field | Data Type | Description |
|---|---|---|
| userId | String | Unique user identifier |
| name | String | User's full name |
| email | String | Registered email address |
| createdAt | Timestamp | Account creation date |

**Collection 2: transactions**

Stores the user's income and expense records.

| Field | Data Type | Description |
|---|---|---|
| transactionId | String | Unique transaction identifier |
| userId | String | Owner of the transaction |
| type | String | Income or Expense |
| amount | Number | Transaction amount in RM |
| category | String | Transaction category |
| description | String | Transaction description |
| date | Timestamp | Transaction date |
| createdAt | Timestamp | Record creation date |

**Collection 3: budgets**

Stores the user's monthly budget information.

| Field | Data Type | Description |
|---|---|---|
| budgetId | String | Unique budget identifier |
| userId | String | Owner of the budget |
| category | String | Budget category |
| monthlyLimit | Number | Monthly spending limit in RM |
| month | Number | Budget month |
| year | Number | Budget year |
| createdAt | Timestamp | Budget creation date |

### 9.2 Data Relationships

- One user can have multiple transactions.
- One user can create multiple monthly budgets.
- Each transaction belongs to one user.
- Each budget belongs to one user.
- Transaction and budget records are associated with the authenticated user's unique ID.

### 9.3 Data Security

Firebase Authentication will identify registered users, while Firestore Security Rules will restrict access to financial records.

Users will only be permitted to read, create, update and delete records belonging to their own accounts.

The system will also validate transaction amounts and required form fields before saving records.

---

## 10. Flowchart / Sequence Diagram

### 10.1 Overall Application Flowchart

The following diagram illustrates the main interaction between users and the application.

```mermaid
flowchart TD
    A([Start Application]) --> B[Login / Register]
    B --> C{Authentication Successful?}
    C -->|No| B
    C -->|Yes| D[Main Dashboard]
    D --> E{Select Function}
    E -->|Add Transaction| F[Enter Income / Expense]
    F --> G[Save to Firestore]
    G --> D
    E -->|Transaction History| H[View and Filter Transactions]
    H --> D
    E -->|Budget Management| I[Set Monthly Budget]
    I --> J[Monitor Budget Usage]
    J --> D
    E -->|Financial Analytics| K[View Charts and Summaries]
    K --> L[Export PDF Report]
    L --> D
    E -->|Profile| M[View Profile / Logout]
    M --> N{Logout?}
    N -->|Yes| B
    N -->|No| D
```

### 10.2 Transaction Recording Process

The transaction recording process begins when the user selects the add transaction function.

1. User opens the Add Transaction screen.
2. User selects Income or Expense.
3. User enters the transaction amount, category, description and date.
4. System validates the entered information.
5. Valid transaction data is saved to Cloud Firestore.
6. The application refreshes the transaction history and financial dashboard.
7. The updated financial information is displayed to the user.

### 10.3 Budget Monitoring Process

1. User opens the Budget Management screen.
2. User selects a budget category.
3. User enters the monthly spending limit.
4. System saves the budget information to Firestore.
5. System calculates the total expenses recorded for that category and month.
6. System compares spending against the budget limit.
7. The application displays the remaining budget and usage percentage.

### 10.4 Financial Report Generation Process

1. User opens the Analytics screen.
2. User selects the reporting month.
3. System retrieves the relevant transaction records.
4. System calculates total income and expenses.
5. System generates financial summaries and category breakdowns.
6. User selects Export PDF.
7. The application generates a PDF financial report.
8. User can preview, print or share the report.

---

## 11. References

1. Flutter Documentation. https://docs.flutter.dev

2. Firebase Documentation. https://firebase.google.com/docs

3. Cloud Firestore Documentation. https://firebase.google.com/docs/firestore

4. Firebase Authentication Documentation. https://firebase.google.com/docs/auth

5. Flutter State Management Documentation. https://docs.flutter.dev/data-and-backend/state-mgmt/options

6. Provider Package. https://pub.dev/packages/provider

7. fl_chart Package. https://pub.dev/packages/fl_chart

8. intl Package. https://pub.dev/packages/intl

9. pdf Package. https://pub.dev/packages/pdf

10. printing Package. https://pub.dev/packages/printing

11. Material Design 3. https://m3.material.io

---

**Project Scope Note**

This application focuses on personal income and expense recording, monthly budget management and financial analysis. It is designed as a financial management tool and does not include online banking integration, actual money transfers, payment gateway integration or investment services.
