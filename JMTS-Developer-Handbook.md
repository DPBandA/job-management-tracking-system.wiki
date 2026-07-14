> **Version:** 1.0
>
> **Last Updated:** July 2026
>
> **Maintained by:** D P Bennett & Associates Ltd.

---

# Table of Contents

1. Introduction
2. About JMTS
3. Architecture Overview
4. Technology Stack
5. Repository Structure
6. Development Environment
7. Building JMTS
8. Running JMTS
9. Coding Standards
10. Project Structure
11. Business Entity Library (BEL)
12. System Management Library (SMLib)
13. Modules
14. Database Design
15. Security
16. User Interface Guidelines
17. Error Handling
18. Logging
19. Testing
20. Git Workflow
21. Release Process
22. Performance Guidelines
23. Troubleshooting
24. Future Roadmap
25. References

---

# 1. Introduction

The Job Management Tracking System (JMTS) is an enterprise management platform developed by **D P Bennett & Associates Ltd.**

The objective of this handbook is to provide software developers with the information required to understand, build, maintain, and extend JMTS.

This document should be considered the primary technical reference for JMTS development.

---

# 2. About JMTS

JMTS is a modular enterprise information system supporting multiple business domains.

Major capabilities include:

- Customer Management
- Financial Management
- Human Resource Management
- Job Management
- Records Management
- Logistics
- Supply Chain
- System Administration

JMTS has been deployed in production environments serving hundreds of users.

---

# 3. Architecture Overview

JMTS follows a modular monolithic architecture.

```
+--------------------------+
|     Web Browser          |
+------------+-------------+
             |
      JSF / PrimeFaces
             |
+------------+-------------+
|     Business Services    |
+------------+-------------+
             |
      BEL + SMLib
             |
+------------+-------------+
|      EclipseLink JPA     |
+------------+-------------+
             |
         MySQL Database
```

The system separates:

- Presentation
- Business Logic
- Persistence
- Shared Libraries

This promotes reuse while avoiding unnecessary complexity.

---

# 4. Technology Stack

| Component | Technology |
|-----------|------------|
| Java | Java 17 |
| Jakarta EE | Jakarta EE 10 |
| Application Server | Payara Server 7 |
| Persistence | EclipseLink JPA |
| Database | MySQL |
| UI | JSF + PrimeFaces |
| Layout | PrimeFlex |
| Build | Maven |
| Version Control | Git |
| IDE | NetBeans |

---

# 5. Repository Structure

Example:

```
JMTS
│
├── business-entity-library
├── system-management-lib
├── system-management
├── financial-management
├── customer-management
├── human-resource-management
├── logistics
├── records-management
├── supply-chain
└── documentation
```

---

# 6. Development Environment

Recommended:

- JDK 17+
- NetBeans 26+
- Maven 3.9+
- MySQL 8+
- Payara 7

Clone repositories

```
git clone ...
```

Import Maven projects.

Build BEL before SMLib.

Build SMLib before application modules.

---

# 7. Building JMTS

Typical order:

1. BEL
2. SMLib
3. System Management
4. Other modules

```
mvn clean install
```

---

# 8. Running JMTS

Deploy generated WAR files to Payara.

Verify:

- Datasource
- Persistence Units
- Mail Sessions
- LDAP configuration
- SSL Certificates

---

# 9. Coding Standards

General principles:

- Write readable code.
- Keep methods short.
- Prefer composition over inheritance.
- Avoid duplicated logic.

Naming:

Classes

```
CustomerManager
```

Methods

```
calculateTax()
```

Constants

```
DEFAULT_TIMEOUT
```

Packages

```
jm.com.dpbennett...
```

---

# 10. Project Structure

Typical JSF module

```
src
 ├── entity
 ├── manager
 ├── util
 ├── report
 ├── service
 ├── converter
 ├── validator
 ├── listener
 └── resources
```

---

# 11. Business Entity Library (BEL)

BEL contains reusable entities and utilities.

Responsibilities include:

- Base entities
- Audit support
- Date utilities
- Entity utilities
- Validation
- Common enums

BEL should never depend on application modules.

---

# 12. System Management Library (SMLib)

SMLib provides reusable enterprise services.

Examples:

- Security
- Reporting
- Notifications
- Workflow
- Scheduling
- Mathematical utilities
- Optimization support

Application modules depend upon SMLib.

---

# 13. Modules

Each module should contain:

- Entities
- Managers
- Reports
- Views
- Permissions

Business logic belongs in managers or services—not JSF pages.

---

# 14. Database Design

General principles

- Normalize appropriately
- Use foreign keys
- Use indexes
- Avoid duplicated data

All entities should extend the BEL base entity whenever possible.

---

# 15. Security

Authentication

- LDAP
- Internal accounts

Authorization

Role-based access control.

Never expose administrative functions directly.

Always validate server-side.

---

# 16. User Interface Guidelines

General principles

- Responsive
- Accessible
- Minimal clicks
- Consistent icons

Use:

PrimeFaces components

Avoid:

Large custom JavaScript where PrimeFaces provides equivalent functionality.

---

# 17. Error Handling

Do not suppress exceptions.

Instead:

- Log exception
- Show friendly message
- Preserve stack trace

Example

```java
LOGGER.log(Level.SEVERE, ex.getMessage(), ex);
```

---

# 18. Logging

Use java.util.logging.

Log:

- Login
- Logout
- Major transactions
- Integration failures
- Unexpected exceptions

Avoid logging sensitive information.

---

# 19. Testing

Recommended

Unit Tests

Integration Tests

User Acceptance Testing

Regression Testing

Major releases should undergo UAT before deployment.

---

# 20. Git Workflow

Typical workflow

```
master

↓

release branch

↓

feature branch

↓

Pull Request

↓

Review

↓

Merge
```

Commit messages

Good

```
Add audit support to Job entity
```

Poor

```
updates
```

---

# 21. Release Process

Typical process

Development

↓

Testing

↓

UAT

↓

Client Approval

↓

Production Deployment

↓

Post Deployment Verification

Tag releases using semantic versioning.

Example

```
v6.1.0
```

---

# 22. Performance Guidelines

Avoid:

- N+1 queries
- Large ViewScoped objects
- Unnecessary session data

Prefer:

- Lazy loading
- Pagination
- Database indexes
- Efficient JPQL

---

# 23. Troubleshooting

Common issues

### Maven dependency conflicts

Run

```
mvn dependency:tree
```

---

### Deployment failures

Verify

- Java version
- Jakarta imports
- Datasource
- Persistence.xml

---

### JSF rendering issues

Clear browser cache.

Verify PrimeFaces version.

Check browser developer console.

---

### Database issues

Verify

- Schema version
- Connection pool
- Permissions

---

# 24. Future Roadmap

Planned enhancements

- REST API
- AI Integration
- JMTSGPT
- Workflow Engine
- Mobile Applications
- Business Analytics
- Document Management
- Cloud-native deployment
- Kubernetes support
- Multi-region hosting

---

# 25. References

Jakarta EE Documentation

Payara Documentation

PrimeFaces Documentation

MySQL Documentation

BABOK Guide

Internal DPB&A Standards

---

# Appendix A — Design Philosophy

JMTS is designed around the following principles:

- Simplicity
- Maintainability
- Modularity
- Enterprise reliability
- Long-term stability
- Reuse before duplication
- Performance
- Security by design

---

# Appendix B — Contribution Guidelines

Before submitting code:

- Build successfully.
- Pass tests.
- Follow coding standards.
- Update documentation.
- Keep commits focused.
- Request code review.

---

© D P Bennett & Associates Ltd.