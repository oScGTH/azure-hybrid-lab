## Organizational Unit Structure

### Root
- lab.local

### Servers
- Servers
  - DomainControllers

### Workstations
- Workstations

### Users
- Users
  - StandardUsers
  - PrivilegedUsers

### Groups
- Groups

### Service Accounts
- ServiceAccounts

## Design Rationale

- Organizational Units are designed for Group Policy targeting and delegation
- Servers and workstations are separated to allow different security baselines
- Privileged and standard users are separated to reduce risk
- Service accounts are isolated to support future hardening
