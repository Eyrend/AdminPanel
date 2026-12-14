# 1. Introduction

## 1.1 Purpose

The document defines preliminary requirements for AdminPanel. Its aim is to describe functional and non-functional requirements, purpose of the system and define its scope.

## 1.2 Scope

AdminPanel provides:

- mass email distribution
- user permission management
- administrator assignment
- authentication and authorization
- brute-force protection

## 1.3 Definitions and Abbreviations

-

## 1.4 References

-

# 2. Product Overview

## 2.1 Product Perspective

AdminPanel is a web application. The system will interact with a database created using PostgreSQL.

## 2.2 Product functions

### Mass Email Distribution

Allows administrators to send messages to selected users simultaneously.

### User Permission Management

Allows managing user roles and permissions. The system uses different administrator levels with different access privileges.

### Administrator Assignment

Only the Owner can assign Administrator Level 2. Administrators cannot assign other administrators of the same level. Admins Level 2 can assign Admins Level 1

### Authentication and Authorization

Users authenticate using their email addresses and passwords. The system checks user permissions based on their assigned roles.

### Brut-force

The system temporarily blocks login attempts for a specific account and IP address combination after repeated failed authentication attempts. The lockout duration increases with subsequent failed attempts.

## 2.3 User Classes and Characteristics

- **Owner** - The highest role of the system. Can do anything. Cannot be demoted or deleted by other users.

- **Administrator level 2** - Has the second-highest level of privileges. Can assign administrators level 1 and demote them. Can use the Mass Email Distribution feature

- **Administrator level 1** - Can use the Mass Email Distribution feature

- **User** - Users have access to the list of users and admins, including their emails

## 2.4 Operating Environment

- **Client side:** Web browser.
- **Database:** PostgreSQL.


# 3. Requirements

## 3.1 Authentication

The system shall allow users to authenticate using an email address and password.
The system shall reject login attempts with invalid credentials and display an error message. The error message shall not specify whether the email address or password is incorrect. System provides for users an opportunity to create an account by themselves. After creating an account users get the role User by default.
User can logout. If user logged out, the system shall finish a current session, request credentials before let the user use his account

## 3.2 Authorization and Role Management

Higher-level roles inherit the permissions of lower-level roles unless explicitly restricted.

### Owner
The system shall allow the Owner to:
- Access all system functions
- Assign and demote administrators of any level
- Prevent other users from deleting or demoting the Owner

### Administrator Level 2
The system shall allow Administrator Level 2 to:
- Use Mass Email Distribution
- Assign and demote Administrator Level 1

### Administrator Level 1
The system shall allow Administrator Level 1 to:
- Use Mass Email Distribution

### User
The system shall allow regular users to:
- View the list of users and administrators, including their email addresses

## 3.3 Mass Email Distribution

The system shall allow selecting specific users from the list
The system shall provide an option "Select all" for selecting all users

The system shall allow administrators to compose an email containing:
- Subject
- Message Body

The Message Body shall support plain text only
The system shall automatically set the sender address for outgoing emails.
The system shall send the composed email to all selected recipients.

## 3.4 Brute-force Protection

The system shall track failed login attempts for each account and IP address combination
The system shall temporarily block login attempts for a specific account and IP address combination after more than five consecutive failed login attempts
The initial lockout duration shall be 5 seconds
The lockout duration shall increase with each subsequent failed login attempt
The failed login attempts counter shall reset after a successful authentication

# 4. External Interface Requirements

## 4.1 User Interface

The system shall provide a web-based user interface accessible through a web browser

## 4.2 Database Interface

The system shall use a PostgreSQL database to store and retrieve application data

## 4.3 Email Service Interface

The system shall use an external email service to send emails to selected recipients

# 5. Non-Functional Requirements

## 5.1 Security

The system shall store user passwords in a securely hashed form
The system shall restrict access to system functions based on user roles
The system shall protect communication between the client and server using HTTPS

## 5.2 Performance

The system should process user requests without noticeable delays under normal operating conditions

## 5.3 Reliability

The system shall prevent unauthorized access to protected resources
The system shall preserve application data during normal operation

## 5.4 Usability

The system shall provide a clear and understandable user interface

# 6. Constraints

- The application shall be accessible through a web browser
- The system shall use PostgreSQL as its database
- Email distribution shall be available only to administrators and the Owner
- Email messages shall support plain text only in the first version
- Email verification and HTML formatting are outside the scope of the first version
