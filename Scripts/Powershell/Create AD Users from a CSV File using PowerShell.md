# Create Active Directory Users from a CSV File using PowerShell

## Objective

This guide explains how to create multiple Active Directory (AD) user accounts in bulk using a CSV file and a PowerShell script.

---

# Prerequisites

Before starting, ensure that:

- Active Directory Domain Services (AD DS) is available.
- RSAT (Remote Server Administration Tools) is installed on your computer.
- The Active Directory PowerShell module is available.
- You have permissions to create users in Active Directory.
- PowerShell is run as **Administrator**.

---

# Step 1: Create the CSV File

1. Open **Microsoft Excel**.
2. Create the following columns exactly as shown:

|Username|Password|FullName|
|---|---|---|
|ArunC|123#$ede$|Arun China|
|VigneshP|1234#$ede$|Vignesh Perul|
|SivaB|125#$ede$|Siva Bol|
|PrabuC|1563#$ede$|Prabu Cin|

### Save the file

1. Click **File** → **Save As**
2. Choose

```
CSV UTF-8 (Comma delimited) (*.csv)
```

3. Save the file as

```
C:\Temp\Users.csv
```

---

# Step 2: Verify the CSV File

Open **Users.csv** using Notepad.

It should look like this:

```
Username,Password,FullName
ArunC,123#$ede$,Arun China
VigneshP,1234#$ede$,Vignesh Perul
SivaB,125#$ede$,Siva Bol
PrabuC,1563#$ede$,Prabu Cin
```

> **Note:** Ensure there are no extra spaces before or after the commas.

---

# Step 3: Create the PowerShell Script

1. Open **Notepad**.
2. Copy and paste the following PowerShell script.

```
Import-Module ActiveDirectory

# CSV file location
$Users = Import-Csv "C:\Temp\Users.csv"

# Active Directory OU
$OU = "OU=Users,DC=company,DC=local"

foreach ($User in $Users)
{
    # Convert password to Secure String
    $SecurePassword = ConvertTo-SecureString $User.Password -AsPlainText -Force

    # Split Full Name into First Name and Last Name
    $FirstName = $User.FullName.Split(" ")[0]
    $LastName = $User.FullName.Split(" ")[1]

    # Create Active Directory User
    New-ADUser `
        -Name $User.FullName `
        -GivenName $FirstName `
        -Surname $LastName `
        -SamAccountName $User.Username `
        -UserPrincipalName "$($User.Username)@company.local" `
        -DisplayName $User.FullName `
        -AccountPassword $SecurePassword `
        -Enabled $true `
        -Path $OU `
        -ChangePasswordAtLogon $true

    Write-Host "Created user: $($User.Username)" -ForegroundColor Green
}
```

---

# Step 4: Save the Script

Save the script as

```
C:\Temp\CreateUsers.ps1
```

---

# Step 5: Modify the Script

## Update the OU

Replace

```
$OU = "OU=Users,DC=company,DC=local"
```

with your organization's OU.

Example:

```
$OU = "OU=Employees,DC=contoso,DC=local"
```

---

## Update the Domain Name

Replace

```
"$($User.Username)@company.local"
```

with your domain.

Example:

```
"$($User.Username)@contoso.local"
```

---

# Step 6: Run the Script

Open **Windows PowerShell** as **Administrator**.

Import the Active Directory module (if not already loaded):

```
Import-Module ActiveDirectory
```

Navigate to the script folder:

```
cd C:\Temp
```

Run the script:

```
.\CreateUsers.ps1
```

---

# Expected Output

If successful, PowerShell displays:

```
Created user: ArunC
Created user: VigneshP
Created user: SivaB
Created user: PrabuC
```

All users will be created in the specified Organizational Unit (OU).

---

# Folder Structure

```
C:\
└── Temp
    ├── Users.csv
    └── CreateUsers.ps1
```

---

# Common Errors and Solutions

### Error: ActiveDirectory module not found

**Error:**

```
Import-Module : The specified module 'ActiveDirectory' was not loaded...
```

**Solution:**

Install the **Remote Server Administration Tools (RSAT)** or run the script on a Domain Controller.

---

### Error: Access is denied

**Cause:**

Your account does not have permission to create AD users.

**Solution:**

- Run PowerShell as Administrator.
- Use an account with delegated permissions or Domain Admin privileges.

---

### Error: User already exists

**Error:**

```
The specified account already exists.
```

**Solution:**

- Check if the username already exists in Active Directory.
- Use a unique `Username` value in the CSV file.

---

### Error: Password does not meet complexity requirements

**Cause:**

The password does not satisfy the domain password policy.

**Solution:**

Use a password that meets your organization's complexity requirements, for example:

```
Welcome@123
P@ssword2025
Admin#12345
```

---

# Best Practices

- Always test the script with 2–3 users before importing a large number of users.
- Verify that the OU path is correct.
- Ensure usernames are unique.
- Store CSV files securely because they contain plain-text passwords.
- Delete or securely archive the CSV file after the accounts have been created.

---

# Summary

|Item|Value|
|---|---|
|CSV File|`C:\Temp\Users.csv`|
|Script|`C:\Temp\CreateUsers.ps1`|
|PowerShell Module|ActiveDirectory|
|Input Method|CSV|
|Output|Active Directory User Accounts|
|Recommended Test|2–3 users before importing all users|

This document can serve as a reusable reference whenever you need to create users in bulk from a CSV file.