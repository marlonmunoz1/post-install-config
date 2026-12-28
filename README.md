<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Post-Install Configuration</h1>
This tutorial outlines the post-install configuration of the open-source help desk ticketing system osTicket.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 11</b> (25H2)

<h2>Post-Install Configuration Objectives</h2>

- Configure Roles
- Configure Departments
- Configure Teams
- Allow Anyone to Create Tickets
- Configure Users (Customers)
- Configure SLA
- Configure Help Topics

<h2>Configuration Steps</h2>

<h3>Step 1: Connect to Windows Virtual Machine on Azure using Remote Desktop Connection.</h3><br>

<p>A - Navigate to <a href="http://localhost/osTicket/scp/login.php">osTicket Admin Login Page.</a></p><br>

<h3>Step 2: For Configuring roles, create a new role by going to Admin Panel -> Agents -> Roles -> Create a new role.</h3><br>

<p>A - Create a new role that will have all permissions.</p><br>
<img width="758" height="425" alt="supreme admin 2" src="https://github.com/user-attachments/assets/1ef0f6fa-2274-48ce-98be-38aa3b0f3118" />
<br><br>

<h3>Step 3: Create a Department (Admin Panel -> Agents -> Departments -> Add New Department).</h3>
<img width="908" height="275" alt="add new departmrent" src="https://github.com/user-attachments/assets/d8269a29-b069-4949-8e74-0340c8efd7a3" /><br><br>

<p>A - Name new Department "SysAdmins" and create.</p><br>
<img width="781" height="233" alt="Sysadmins created" src="https://github.com/user-attachments/assets/6cab71db-ef67-4379-b142-dac9ad4f45b7" /><br><br>

<h3>Step 4: Configure a new Team (Admin Panel -> Settings -> Teams)</h3><br>
<p>A - Name new Team "Online Banking".</p><br>
<img width="606" height="187" alt="team created!" src="https://github.com/user-attachments/assets/86254bc0-50a8-41fa-831e-6c3e0198f1b6" /><br><br>

<h3>Step 5: Allow anyone to make a ticket regardless if they have account or not by going to Admin Panel -> Settings -> User Settings and unchecking Registration Required.</h3><br>
<img width="568" height="59" alt="uncheck reg for users" src="https://github.com/user-attachments/assets/7b48c7c7-5a19-4fea-9279-5bcee9b1820a" />



