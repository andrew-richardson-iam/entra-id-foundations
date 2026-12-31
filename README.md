# Foundations of Identity in Microsoft Entra ID

In my Microsoft Entra ID lab, I built a small identity and access management environment.

## Users and groups

I created test users, including Alex HR and Jamie Manager, along with a security group named HR-Team.

![Test users](images/01-test-users.png)

## Role-based access control

I assigned the HR-Team group Reader permissions at the subscription level to apply role based access control. I verified that when Alex HR attempted to create a resource group, Azure denied access, confirming that the Reader role enforced least privilege correctly.

![Alex denied when creating a resource group](images/02-reader-role-denied.png)

## Multifactor authentication

To strengthen authentication, I enabled Microsoft Security Defaults in Entra ID, which enforces multifactor authentication and disables legacy sign ins without requiring a paid license. I confirmed that when Alex signed in, MFA registration was needed.

![MFA prompt for Alex](images/03-mfa-prompt.png)

## Delegated administration

I simulated delegated administration by creating Jamie Manager and assigning the User Administrator role. Jamie was able to manage users, such as resetting Alex's password, while lacking subscription level permissions, demonstrating a clear separation of duties.

![User Administrator role assigned to Jamie](images/04-user-administrator-role.png)
