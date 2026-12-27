
# Microsoft Azure Cloud Security & Secure Application Deployment

**Author:** Thomas R. Taylor Jr.  
**Institution:** University of Maryland Global Campus (UMGC)  
**Course:** CYOP 615 — Networking and Communication Technologies  
**Completed:** September 2026  
**Environment:** Authorized academic Microsoft Azure and Ubuntu laboratory

## Project Overview

This project demonstrates practical cloud computing, application deployment, database security, vulnerability management, and cloud security architecture.

The primary laboratory involved migrating, configuring, modifying, testing, and assessing a Node.js web application hosted on an Ubuntu virtual machine within Microsoft Azure.

Supporting research examined cloud shared responsibility models, identity and access management, and security responsibilities across major cloud providers.

## Cybersecurity Skills Demonstrated

- Microsoft Azure cloud infrastructure
- Ubuntu virtual machine administration
- Web application migration and deployment
- Node.js and Express application development
- MySQL database administration
- Database access control
- Least-privilege principles
- Software dependency vulnerability assessment
- Vulnerability remediation
- Application security testing
- Cloud security architecture
- Security monitoring and maintenance planning

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Azure | Cloud-hosted virtual machine |
| Ubuntu 24.04 | Application server |
| Windows VLE | Client-side application testing |
| Node.js | Application runtime |
| Express | Web application framework |
| MySQL | Database management |
| mysql2 | Application database connectivity |
| npm | Dependency management |
| npm audit | Dependency vulnerability assessment |
| JavaScript | Application functionality |
| Pug | Application presentation layer |
| Bash | Server administration and testing |

## Phase 1 — Cloud Application Architecture

The application used a logical three-tier architecture.

| Tier | Technology | Responsibility |
|---|---|---|
| Presentation | Windows web browser | User interaction |
| Application | Azure-hosted Ubuntu, Node.js and Express | Application processing and business logic |
| Data | MySQL | Persistent data storage |

The application and database services were hosted on the Ubuntu virtual machine. The Windows environment was used as a separate client to verify application accessibility and functionality.

## Phase 2 — Application Environment Preparation

Verified the required programming components within the Ubuntu environment.

| Component | Documented Version |
|---|---|
| Ubuntu | 24.04 |
| Node.js | 18.19.1 |
| npm | 9.2.0 |

Installed the required application dependencies and prepared the web application for execution.

## Phase 3 — MySQL Database Configuration

Configured a MySQL database and created an application table containing the following fields:

- Unique record ID
- Name
- Age
- Mood

The record ID was configured as an automatically incrementing primary key.

Created a dedicated application database account with database-scoped permissions.

The assigned permissions included:

- CREATE
- SELECT
- INSERT
- UPDATE
- DELETE

The account was tested to verify database connectivity and access.

This demonstrated restricted database access rather than unrestricted administrative access. Production runtime permissions should be further minimized where possible.

## Phase 4 — Application Deployment and Testing

Installed the application's dependencies using:

    npm install

Started the Node.js application using:

    npm start

Accessed the application from the separate Windows virtual laboratory environment.

Application functionality was tested by creating a sample record through the web interface and verifying that the record was stored in MySQL.

## Phase 5 — Application Functionality Improvement

Implemented additional record-deletion functionality using the Model-View-Controller architecture.

The implementation included:

- Updating the application model
- Modifying the controller
- Creating a POST route
- Updating the Pug presentation layer
- Adding a Delete button
- Testing the resulting functionality

The database operation used a parameterized SQL statement:

    DELETE FROM dolphins WHERE id = ?

Parameterized queries reduce exposure to SQL injection associated with directly concatenating user input into SQL statements.

## Phase 6 — Functional Verification

The modified application was tested through the web browser.

Verification included:

- Successful creation of a sample database record
- Display of the record through the application
- Successful deletion through the new application functionality
- Confirmation of the deletion in the application output
- Direct verification through MySQL

The final database query returned an empty result set, confirming that the test record had been removed from the database.

## Phase 7 — Vulnerability Assessment

Evaluated third-party application dependencies using npm audit.

The initial assessment identified 17 vulnerabilities.

| Severity | Initial Findings |
|---|---:|
| Critical | 1 |
| High | 10 |
| Moderate | 3 |
| Low | 3 |
| Total | 17 |

The findings demonstrated the importance of assessing application dependencies as part of software supply-chain security.

## Phase 8 — Vulnerability Remediation

Performed compatible dependency remediation using:

    npm audit fix

A subsequent assessment identified four remaining vulnerabilities.

| Severity | Before | After |
|---|---:|---:|
| Critical | 1 | 1 |
| High | 10 | 3 |
| Moderate | 3 | 0 |
| Low | 3 | 0 |
| Total | 17 | 4 |

### Documented Vulnerability Reduction

- Initial findings: 17
- Remaining findings: 4
- Reduction in reported findings: 13
- Percentage reduction: 76.5%

The remaining high and critical vulnerabilities required further dependency changes and compatibility testing.

Forced upgrades were not performed because they could introduce breaking changes.

## Cloud Shared Responsibility Research

Conducted a comparative analysis of cloud security responsibilities across:

- Microsoft Azure
- Amazon Web Services
- Google Cloud
- IBM Cloud
- Oracle Cloud Infrastructure

Examined security responsibilities under:

- Infrastructure as a Service (IaaS)
- Platform as a Service (PaaS)
- Software as a Service (SaaS)

The analysis emphasized customer accountability for application security, access management, data protection, secure configuration, and cloud governance.

## Security Control Recommendations

The following additional controls were recommended for a production cloud environment:

- Multifactor authentication
- Role-based access control
- Secure secrets management
- Network segmentation
- Restricted inbound network access
- Encryption in transit and at rest
- Centralized security logging
- Continuous vulnerability assessment
- Endpoint and infrastructure monitoring
- Database backup and restoration testing
- Documented patch management

These represent proposed production improvements rather than controls independently verified in the laboratory.

## Findings and Limitations

- Successfully deployed and tested a cloud-hosted web application.
- Configured a dedicated, database-scoped application account.
- Implemented and verified record-deletion functionality.
- Reduced reported dependency vulnerabilities from 17 to 4.
- Three high and one critical vulnerability remained unresolved.
- Additional regression testing and dependency upgrades would be necessary prior to production deployment.
- Successful application functionality does not independently establish comprehensive application security.
- Sensitive credentials and laboratory network identifiers are excluded from this repository.

## Professional Applications

This project demonstrates technical skills relevant to:

- Cloud Security Analyst
- Cybersecurity Analyst
- Cloud Security Engineer
- Application Security Analyst
- Vulnerability Management Analyst
- DevSecOps Analyst
- Information Assurance Analyst

## Conclusion

This project demonstrated my ability to deploy and administer a cloud-hosted application, configure database access, improve application functionality, perform vulnerability assessments, and document security remediation results.

The supporting cloud security research strengthened my understanding of shared responsibility, secure cloud architecture, risk management, and continuous monitoring.

## References

- [Microsoft Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
- [Microsoft Azure Security Design Review Checklist](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist)
- [npm Audit Documentation](https://docs.npmjs.com/cli/commands/npm-audit)
- [NIST SP 800-53 — Security and Privacy Controls](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)

## Professional Portfolio

[View my cybersecurity portfolio website](https://thomascyber3.github.io)

---

All laboratory activities were conducted within authorized academic environments for educational and defensive cybersecurity purposes.

## Supporting Lab Evidence

### 1. Node.js Environment Configuration

Verified the installed Node.js and npm versions
within the Azure-hosted Ubuntu environment.

![Node.js Configuration](azure-node-npm-versions.png)

### 2. MySQL Database Configuration

Verified the database table structure and configured
the required fields and primary key.

![Database Schema](mysql-database-schema.png)

### 3. Least-Privilege Database Access

Assigned database-specific permissions to a
dedicated application account.

![Database Permissions](mysql-scoped-permissions.png)

### 4. Application Deployment

Initiated the Node.js application within the
Linux cloud environment.

![Application Startup](node-application-startup.png)

### 5. Database Record Verification

Verified that application-generated data was
successfully stored in the MySQL database.

![Record Verification](mysql-record-verification.png)

### 6. Database Record Deletion

Verified the database contents following the
application's record deletion operation.

![Record Deletion](mysql-record-deletion.png)

### 7. Initial Vulnerability Assessment

Identified 17 dependency vulnerabilities during
the initial npm package installation.

![Initial Vulnerability Assessment](npm-initial-audit.png)

### 8. Vulnerability Remediation Results

Reduced dependency vulnerabilities from 17 to 4,
representing a 76.5% reduction.

Three high-severity and one critical vulnerability
remained and required further remediation.

![Remediation Results](npm-remediation-results.png)
