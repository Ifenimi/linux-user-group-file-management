# Linux User, Group & Company File Management

A practical Ubuntu Linux administration project demonstrating **user management, group management, file ownership, and permission-based access control** for a small business environment.

## Project Overview

The objective was to configure a Linux server for a small business by:

- Creating employees as Linux users
- Creating departmental groups
- Assigning employees to their respective groups
- Creating company documents
- Assigning file ownership to responsible employees
- Assigning departmental group ownership
- Configuring file permissions according to the required access levels
- Verifying the resulting configuration

## Environment

- **OS:** Ubuntu Linux
- **Shell:** Bash
- **User management:** `adduser`
- **Group management:** `addgroup`
- **Group assignment:** `usermod`
- **Ownership:** `chown`
- **Permissions:** `chmod`
- **Verification:** `id`, `getent`, `ls`

---

## 1. User and Group Structure

| Employee | Role | Group |
|---|---|---|
| Andrew | System Administrator | IT |
| Julius | Legal | Legal |
| Chizi | Human Resource Manager | HR |
| Jeniffer | Sales Manager | Sales |
| Adeola | Business Strategist | Sales |
| Bach | CEO | Admin |
| Gozie | IT Intern | Intern |
| Ogochukwu | Finance Manager | Finance |

---

## 2. Create the Groups

Ubuntu's `addgroup` command was used to create the departmental groups.

```bash
sudo addgroup IT
sudo addgroup Legal
sudo addgroup HR
sudo addgroup Sales
sudo addgroup Admin
sudo addgroup Intern
sudo addgroup Finance
```

### Verify the groups

```bash
getent group IT Legal HR Sales Admin Intern Finance
```

---

## 3. Create the Users

Ubuntu's `adduser` command was used to create the employee accounts.

```bash
sudo adduser Andrew
sudo adduser Julius
sudo adduser Chizi
sudo adduser Jeniffer
sudo adduser Adeola
sudo adduser Bach
sudo adduser Gozie
sudo adduser Ogochukwu
```

During account creation, Ubuntu prompts for a password and optional user information.

---

## 4. Assign Users to Groups

Each employee was assigned to the group associated with their role.

```bash
sudo usermod -aG IT Andrew
sudo usermod -aG Legal Julius
sudo usermod -aG HR Chizi
sudo usermod -aG Sales Jeniffer
sudo usermod -aG Sales Adeola
sudo usermod -aG Admin Bach
sudo usermod -aG Intern Gozie
sudo usermod -aG Finance Ogochukwu
```

---

## 5. Create the Company Documents Directory

```bash
sudo mkdir company_documents
```

Verify:

```bash
ls -ld company_documents
```

---

## 6. Create the Company Files

The required documents were:

- Finance Budgets
- Contract Documents
- Business Projections
- Business Models
- Employee Data
- Company Vision and Mission Statement
- Server Configuration Script

```bash
touch \
"Finance Budgets" \
"Contract Documents" \
"Business Projections" \
"Business Models" \
"Employee Data" \
"Company Vision and Mission Statement" \
"Server Configuration Script"
```

Move the files into the company directory:

```bash
mv \
"Finance Budgets" \
"Contract Documents" \
"Business Projections" \
"Business Models" \
"Employee Data" \
"Company Vision and Mission Statement" \
"Server Configuration Script" \
company_documents/
```

Verify:

```bash
ls -lah company_documents
```

---

## 7. Assign File Ownership

| File | Owner | Group |
|---|---|---|
| Business Models | Bach | Admin |
| Business Projections | Adeola | Sales |
| Company Vision and Mission Statement | Bach | Admin |
| Contract Documents | Julius | Legal |
| Employee Data | Chizi | HR |
| Finance Budgets | Ogochukwu | Finance |
| Server Configuration Script | Andrew | IT |

```bash
sudo chown Bach:Admin "company_documents/Business Models"
sudo chown Adeola:Sales "company_documents/Business Projections"
sudo chown Bach:Admin "company_documents/Company Vision and Mission Statement"
sudo chown Julius:Legal "company_documents/Contract Documents"
sudo chown Chizi:HR "company_documents/Employee Data"
sudo chown Ogochukwu:Finance "company_documents/Finance Budgets"
sudo chown Andrew:IT "company_documents/Server Configuration Script"
```

The ownership format is:

```text
USER:GROUP
```

---

## 8. Configure File Permissions

The required permission model is:

- Owner: `rwx`
- Group: `rw`
- Others: either no access or read-only, depending on the file.

### Restricted files — `760`

```bash
sudo chmod 760 "company_documents/Business Models"
sudo chmod 760 "company_documents/Business Projections"
sudo chmod 760 "company_documents/Server Configuration Script"
```

Result:

```text
rwxrw----
```

### Files with read-only access for others — `764`

```bash
sudo chmod 764 "company_documents/Company Vision and Mission Statement"
sudo chmod 764 "company_documents/Contract Documents"
sudo chmod 764 "company_documents/Employee Data"
sudo chmod 764 "company_documents/Finance Budgets"
```



Expected result:

```text
-rwxrw---- 1 Bach      Admin    0 Aug  9 16:45 'Business Models'
-rwxrw---- 1 Adeola    Sales    0 Aug  9 16:45 'Business Projections'
-rwxrw-r-- 1 Bach      Admin    0 Aug  9 16:45 'Company Vision and Mission Statement'
-rwxrw-r-- 1 Julius    Legal    0 Aug  9 16:45 'Contract Documents'
-rwxrw-r-- 1 Chizi     HR       0 Aug  9 16:58 'Employee Data'
-rwxrw-r-- 1 Ogochukwu Finance 0 Aug  9 16:45 'Finance Budgets'
-rwxrw---- 1 Andrew    IT      0 Aug  9 16:45 'Server Configuration Script'
```

## Conclusion

This project demonstrates how Linux users, groups, ownership, and permissions can be used to organize business resources and control access according to employee roles.
