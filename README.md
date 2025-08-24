# Public Records Management System

A comprehensive blockchain-based public records management system built with Clarity smart contracts for tamper-proof document storage and retrieval.

## System Overview

This system provides secure, transparent, and immutable storage for various types of public records including vital records, property documents, court filings, and freedom of information requests.

## Architecture

The system consists of five main smart contracts:

### 1. Records Registry (`records-registry.clar`)
- Central registry for all document types
- Manages document metadata and access permissions
- Tracks document lifecycle and status changes

### 2. Vital Records (`vital-records.clar`)
- Handles birth, death, and marriage certificates
- Manages certificate issuance and verification
- Maintains genealogical record linkages

### 3. Property Records (`property-records.clar`)
- Manages property deeds and title records
- Tracks ownership transfers and liens
- Handles property tax and assessment records

### 4. Court Documents (`court-documents.clar`)
- Stores court filings and legal documents
- Manages case records and proceedings
- Handles document sealing and unsealing

### 5. FOIA Requests (`foia-requests.clar`)
- Processes Freedom of Information Act requests
- Manages request status and fulfillment
- Tracks response times and compliance

## Key Features

- **Tamper-Proof Storage**: All records are stored immutably on the blockchain
- **Access Control**: Role-based permissions for different user types
- **Audit Trail**: Complete history of all document operations
- **Privacy Protection**: Sensitive information is properly protected
- **Compliance**: Built-in compliance with public records laws

## Data Types

### Document Status
- `pending`: Document submitted but not yet processed
- `approved`: Document verified and officially recorded
- `rejected`: Document rejected due to validation issues
- `sealed`: Document sealed by court order or privacy requirements

### User Roles
- `admin`: System administrators with full access
- `clerk`: Government clerks who can process documents
- `public`: General public with read-only access to public records

## Security Features

- Multi-signature requirements for sensitive operations
- Time-locked operations for critical changes
- Encrypted storage for sensitive personal information
- Comprehensive access logging

## Installation

1. Install Clarinet CLI
2. Clone this repository
3. Run `clarinet check` to validate contracts
4. Run `npm test` to execute test suite

## Usage

Each contract provides specific functions for managing different types of records. See individual contract files for detailed API documentation.

## Testing

The system includes comprehensive tests using Vitest to ensure all functionality works correctly and securely.

## Compliance

This system is designed to comply with:
- Freedom of Information Act (FOIA)
- Privacy Act requirements
- State and local public records laws
- Data retention policies
