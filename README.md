<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
Today I learned how to install the help desk ticketing system, osTicket. This step-by-step tutorial covers the prerequisites and installation of the open-source help desk ticketing system, osTicket.<br />




<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Computer)
- Remote Desktop
- Internet Information Services (IIS)
- Remote Desktop Protocol (RDP)
- PHP
- MySQL
- Common Gateway Interface (CGI)

<h2>Operating Systems Used </h2>

- Windows 11 Pro</b> (25H2)

<h2>List of Prerequisites</h2>
• Created a VM with specifications to host the AD system in Microsoft Azure
• Downloaded and extracted files from the osTicket files
• Enabled information services
- Installed both the PHP file and rewrite module
- Installed MySQL & set up both the user credentials and C++redistributable 
- Configured permissions and installed osTicket

<h2>Installation Steps</h2>

<img width="774" height="913" alt="os1" src="https://github.com/user-attachments/assets/50a4df17-9d97-48d7-8f91-4b5583cb1fcc" />

I created a Virtual Machine within Microsoft Azure to host the osTicket application I will be installing. For this, I created a new resource group called "osTicket" and used Windows 11 Pro (25H2) as the image.

<img width="1122" height="629" alt="os2" src="https://github.com/user-attachments/assets/f5362464-99c2-423b-b856-6614ba658ba9" />

Once the Virtual Machine was deployed, I logged into the VM using the Remote Desktop Protocol. I created a folder named "osTicket Installation folder" and downloaded a zip file named "osTicket-Installation-Files.zip" because it contains all the dependencies osTicket needs to run. Some of these dependencies include a web server to be installed and configured, as well as a database.

<img width="1119" height="632" alt="os3" src="https://github.com/user-attachments/assets/0b4b737e-9c98-4ad8-b91f-b90dfa75ceed" />

After creating the folder and placing the zip file in there, I opened the Control Panel and selected Programs. From there, I selected "Turn Windows features on or off." I checked off the IIS box (IIS/Internet Information Services is Microsoft's web server role in Windows. Service that hosts and delivers web applications on Windows. This is the web server that's serving osTicket) but also expanded it in search of CGI. CGI will allow the web server to pass a request to a program and return the output to a browser. This is a dependency osTicket needs for the web server. To get to CGI, I expanded IIS, expanded World Wide Web Services, expanded Application Development Features & checked off the CGI box. This activated the installation for the web server.

<img width="959" height="1021" alt="os4" src="https://github.com/user-attachments/assets/371d1d6c-9228-4f0e-b198-8d03ad2544db" />

To test the web server, I opened my browser and typed in the loopback address, 127.0.0.1. It then brought me to IIS' default Windows web page.

<img width="1205" height="628" alt="os5" src="https://github.com/user-attachments/assets/b0a2e03e-92ec-4a09-82c7-0235a28170e1" />
<img width="1202" height="628" alt="os6" src="https://github.com/user-attachments/assets/8d0a24e9-b581-4868-9e9c-2595e2a4738b" />

After testing the server, I returned to the osTicket folder I created and installed PHP Manager for IIS. The PHP Manager will help me configure and manage PHP on my Windows web server running IIS. Once PHP was installed, I followed this up by installing the Rewrite Module. This is used to make URL websites work correctly by redirecting and/or rewrite the web address.

<img width="1211" height="629" alt="os7" src="https://github.com/user-attachments/assets/82d21b26-301b-4e00-98b7-c93857a53bab" />

After installing those, I installed the Microsoft Visual C++ Redistributable because it provides shared files that some Windows programs need to run smoothly.

<img width="1545" height="919" alt="os9" src="https://github.com/user-attachments/assets/fed6082c-7df6-4f13-a517-9b1803405deb" />
<img width="1218" height="628" alt="os8" src="https://github.com/user-attachments/assets/b5e2381a-91b0-4e0e-b9c6-affcd94ab00b" />

After installing the Visual C++ Redistributable, I started the installation process for MySQL. I selected the typical installation as this will provide me with the most common features.

<img width="959" height="1028" alt="os10" src="https://github.com/user-attachments/assets/c5ee12b0-51aa-4e42-b8c6-1690dc7a6035" />
<img width="943" height="568" alt="os11" src="https://github.com/user-attachments/assets/4a5dadbe-de44-4f02-aa21-41c5d18959a0" />
<img width="912" height="598" alt="os12" src="https://github.com/user-attachments/assets/0789e4c3-f76d-4a42-883c-1ccf69208bb7" />
<img width="905" height="553" alt="os13" src="https://github.com/user-attachments/assets/a0a0b285-d433-409e-a142-9fd1d441b146" />

After the setup was completed, I began the process of configuring MySQL, as it will store and manage osTicket's information for me. Information such as support tickets and customers' records. To start the configuration process, I selected the standard configuration, as this will give me a general-purpose configuration. I also selected this to be installed as a Windows Service, with the Service Name being "MySQL". I then set the security options by modifying it & setting a new root password. Finally, I pressed "Finish" to launch the MySQL Server instance configuration wizard with the information I put in.

