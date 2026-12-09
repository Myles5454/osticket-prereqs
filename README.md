<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
Today I learned how to install the help desk ticketing system, osTicket. This step-by-step tutorial covers the prerequisites and installation of the open-source help desk ticketing system, osTicket.<br />




<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Computer)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 11 Pro</b> (25H2)

<h2>List of Prerequisites</h2>
- Created a VM with specifications to host the AD system in Microsoft Azure
- Downloaded and extracted files from the osTicket files
- Enabled information services
- Installed both the PHP file and rewrite module
- Installed MySQL & set up both the user credentials and C++redistributable 
- Configured permissions and installed osTicket

<h2>Installation Steps</h2>

<p>
<img width="774" height="913" alt="Screenshot 2026-11-28 014630" src="https://github.com/user-attachments/assets/480699e7-3782-4f96-8f25-87d2456066c6" />
</p>
<p>
To begin, I created the osTicket VM to host the Active Directory system.
</p>
<br />
<p>
<p>
<img width="1122" height="629" alt="os2" src="https://github.com/user-attachments/assets/8c232614-63e5-49bf-bec5-f442c52b2b10" />
</p>
<p>
Next, I downloaded and extracted the necessary dependencies from the provided ticket installation files.
</p>
<br />
</p>
<img width="1119" height="632" alt="os3" src="https://github.com/user-attachments/assets/1a2c4b23-33ef-428e-b7b2-214a8f325562" />
<p>
Within the VM, I enabled the IIS Windows features as well as installed CGI.
</p>
<br />

<p>
<img width="1205" height="628" alt="os5" src="https://github.com/user-attachments/assets/73284578-8160-44fd-b573-c9b7f055480f" />
<img width="1202" height="628" alt="os6" src="https://github.com/user-attachments/assets/1a48fc35-bb62-4046-a1b8-2011f6598c30" />
</p>
<p>
Next, I installed & set up both the PHP directory & the rewrite module.
</p>
<br />
<p>
<img width="1218" height="628" alt="os8" src="https://github.com/user-attachments/assets/13e429ae-453d-4a21-979b-b79aa57f3cca" />
<img width="1211" height="629" alt="os7" src="https://github.com/user-attachments/assets/b36fb35f-5b44-4590-af6c-6853245cf030" />
</p>
<p>
Once the PHP directory & rewrite module were installed, I went ahead & installed MySQL. Then proceeded to set up the user credentials and the C++Redistributable 
</p>
<br />
<p>
<img width="946" height="952" alt="Screenshot 2026-11-28 145736" src="https://github.com/user-attachments/assets/e8f49fea-d447-4fc5-b63b-d7aec5a9516b" />
</p>
<p>
Finally, I installed osTicket within the VM in Azure
</p>
<br />
