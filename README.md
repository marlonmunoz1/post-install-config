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

<p>A - After logging into Windows Virtual Machine, navigate to <a href="http://localhost/osTicket/scp/login.php">osTicket Admin Login Page.</a></p><br>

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

<h3>Step 6: Configure new Agents by going to Admin Panel -> Agents -> Add New.</h3><br>
<img width="857" height="256" alt="create agent" src="https://github.com/user-attachments/assets/d23ee94d-f07d-45f1-9508-ee38683d8b28" /><br><br>

<p>A - Create 2 New Agents who can operate within osTicket with their own credentials and log their passwords into a password manager.</p><br>
<img width="655" height="331" alt="create 2 agents" src="https://github.com/user-attachments/assets/e2007ac4-b8d6-42dd-a352-cf06a192fb46" /><br><br>

<h3>Step 7: Configure a User (Agent Panel -> Users -> Add New) with their email.</h3><br>
<img width="562" height="341" alt="karen user created" src="https://github.com/user-attachments/assets/8e036de5-df82-451b-8f37-35acd2a305cd" /><br><br>

<h3>Step 8: Configure 3 SLAs (Admin Panel -> Manage -> SLA). </h3><br>

<p>A - Create Sev-A (Highest Priority) with 1 hour response time on a 24/7 schedule. </p><br>
<img width="718" height="279" alt="Sev-A" src="https://github.com/user-attachments/assets/a1b06a07-58b8-475b-b962-903c7d06aa49" /><br><br>

<p>B - Create Sev-B (Second Highest Priority) with 4 hour response time on a 24/7 schedule.</p><br>
<img width="753" height="299" alt="Sev-B" src="https://github.com/user-attachments/assets/5eea1d33-afde-45e5-92c0-1896bb59ed35" /><br><br>

<p>C - Create Sev-C (Least Priority) with 8 hour response time on a regular business schedule.</p><br>
<img width="717" height="287" alt="Sev-C" src="https://github.com/user-attachments/assets/b351c48a-6d1c-4701-93a2-91deff1ce727" /><br><br>

<h3>Step 9: Configure 5 Help Topics by going to Admin Panel -> Manage -> Help Topics.</h3><br>
<p>A - Create each Help Topic under Parent Topic - Report a Problem: Business Critical Outage, Personal Computer Issues, and Password Reset.</p><br>
<p>B - Create each help Topic under Parent Topic - General Inquiries: Equipment Request and Other.</p><br>
<img width="669" height="514" alt="Help Topics Summary" src="https://github.com/user-attachments/assets/9117e1e9-6bc5-4527-8804-ab940e15c679" /><br><br>


<h2>This concludes osTicket Post Install Configurations.</h2>









