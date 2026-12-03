<h1>Overview:  Lab 3 Creating a Account in Active Directory and installing VB Guest Addition</h1>

In section of the home lab we will creat a dedicated **User account** in **Active Directory**. we will also Install **VirtualBox Guest Addition** to create a shared folder between the physical machine (our PC) and the VM (Windows Server 2022).  

<h2>Objectives</h2>

this project focuses on the administrative tasks that a Help Desk account might handle, such as password resets and user account modifications.

<h2>Documentation</h2>

<h3>Shared Folder creation</h3>

First lets install **VirtualBox Guest Addition**.

Open your server 2022 virtual machine and click on "**Device**" and then click on "**Insert Guest Addition CD image**"

1.
<p align="center">
<img src="media-lab3/1.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Open **File Explorer**, select **CD Drive (D:)VirtualBox Guest Additions** and double click **VboxWindowsAdditions-amd64**

2.
<p align="center">
<img src="media-lab3/2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

3.
<p align="center">
<img src="media-lab3/3.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Click on **Next** and keep clicking next untill you click on **install**, after the the installation ends select **Reboot now** and click **finish** the VM will restart

4.
<p align="center">
<img src="media-lab3/4.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

5.
<p align="center">
<img src="media-lab3/5.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


Now lets map a folder from our physical machin to the virtual machine 

First click on **Devices** -> **Shared Folders** ->  **Shared folder setting**

6.
<p align="center">
<img src="media-lab3/6.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Click on the Add folder Icone

7.
<p align="center">
<img src="media-lab3/7.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Click on the dropdown icone and select **Other**

8.
<p align="center">
<img src="media-lab3/8.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


Select a Folder from your physical machine

9.
<p align="center">
<img src="media-lab3/9.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Check **Auto-mount** and **Make Machine-permanent** and click **OK**

10.
<p align="center">
<img src="media-lab3/10.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


Now lets check the shared Folder
Open the **server 2022** Vm, open **File Explorer**, Click on **This PC**, you will find the shared folder under **Network Locations**.
Double click on the Share folder

11.
<p align="center">
<img src="media-lab3/11.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

You will find all the content of the folder that is in your physical machine present in the VM


<h3>Active Directory Account creation</h3>


Now Lets create our first AD user.
With Server Manager open, on the top right, select “Tools” then “Active Directory Users and Computers”. Lets also pin Server Manager and Active Directory Users and Computers to our task bar by right clicking the icons on the bottom and select “Pin to task bar”.

12.
<p align="center">
<img src="media-lab3/12.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

13.
<p align="center">
<img src="media-lab3/13.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Click on our domaine **Harrache.com** in the left bar, Right click on **Users**, Hover over **New** and click on **User**.

14.
<p align="center">
<img src="media-lab3/14.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


Fill the informations of your user, i will put my informations, then click on **Next**.

15.
<p align="center">
<img src="media-lab3/15.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Create a password, Uncheck **User must change passwword at next logon**, check **Password never expire**, click **Next**. Then select **Finish**

16.
<p align="center">
<img src="media-lab3/16.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

17.
<p align="center">
<img src="media-lab3/17.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Now you can see the new user we created, double click on it to change all its informations

18.
<p align="center">
<img src="media-lab3/18.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
  
19.
<p align="center">
<img src="media-lab3/19.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Now lets check the account using **CMD**

open CMD and type "**net user ilies /domain**"

20.
<p align="center">
<img src="media-lab3/20.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

I will create another User using the same methode above

21.
<p align="center">
<img src="media-lab3/21.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


Congratulations! We have successfully created a AD user account using Active Directory Users and Computers and created a shared folder. Great work!
