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

## Implementation
- Custom Organizational Units were created under the domain root
- Domain controller and client computers were moved to dedicated OUs
- Administrative users were separated into privileged user OUs
-Running "gpupdate /force" to check that policy refresh works normally.