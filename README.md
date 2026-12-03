# Active-Directory-Toolkit
PowerShell-based Active Directory administration toolkit designed to streamline user management, directory searches, group membership analysis, and administrative reporting in multi-domain environments.

**A PowerShell-based desktop administration toolkit for multi-domain Active Directory environments.**

## Overview

Active Directory Toolkit is a locally running Windows desktop application designed to simplify and streamline everyday Active Directory administration tasks.

The project focuses on providing a centralized interface for directory searches, user information retrieval, group membership analysis, advanced filtering, and administrative reporting across multiple Active Directory domains.

The application was designed to reduce repetitive administrative work, improve information accessibility, and provide IT support and infrastructure teams with a more efficient way to interact with Active Directory.

## Key Features

### Multi-Domain Support
- Connect to multiple Active Directory domains.
- Select the target domain directly from the application.
- Perform directory searches across supported environments.

### User Explorer
- Search for users using their account information.
- Retrieve detailed user attributes.
- View organizational and account information.
- Inspect account status and directory properties.

### Advanced Filtering
Filter directory results using multiple attributes:

- Username
- Group membership
- Recursive group membership
- Description
- Office
- City
- Job Title
- Account Enabled Status

### Group Membership Analysis
- Search for Active Directory groups.
- Inspect group membership.
- Analyze recursive group membership.
- Retrieve relevant directory information for administrative purposes.

### Reporting & Export
- Export search results for further analysis.
- Retrieve user and group information in structured formats.
- Support administrative reporting workflows.

### User Details
- Dedicated user details view.
- Access to additional Active Directory attributes.
- More convenient inspection of individual directory objects.

## Technology Stack

| Technology | Purpose |
|---|---|
| PowerShell | Core application logic |
| Windows Forms | Desktop graphical interface |
| Active Directory PowerShell Module | Directory operations |
| .NET Framework | Windows application components |
| CSV / Data Export | Reporting and data processing |

## Application Design

The toolkit follows a desktop-first approach.

Rather than relying on browser-based administration interfaces, it provides a dedicated local application window that can be used alongside other IT administration tools.

The application is designed around:
- Fast access to directory information.
- Centralized search functionality.
- Reusable administrative workflows.
- A modular foundation for future development.

## Development Roadmap

Potential areas of further development include:

- Additional Microsoft 365 integration.
- Microsoft Entra ID administration.
- Exchange Online integration.
- Expanded reporting capabilities.
- Additional administrative modules.
- Further UI and usability improvements.

## Project Status

**Version:** 0.12 
**Platform:** Windows Desktop  
**Language:** PowerShell  
**Interface:** Windows Forms

This project has been developed as an internal enterprise administration solution.

The source code, internal implementation details, infrastructure configuration, and proprietary components are not publicly available.

This repository serves as a technical project overview and portfolio documentation.

---

*Developed as part of ongoing work in enterprise IT operations, Active Directory administration, and infrastructure automation.*
