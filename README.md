# ticket-lifecycle
<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>


This tutorial outlines a ticket lifecycle from creation to completion on the ticketing system osTicket.<br />




<h2>Environments and Technologies Used</h2>

- Microsoft Azure

   Microsoft Azure is Microsoft's cloud computing platform. It lets businesses, developers, and individuals use Microsoft's internet-based computing services instead of having to buy and maintain their own physical servers and IT infrastructure.

Think of Azure as renting computers, storage, databases, and software over the internet from Microsoft.

- Remote Desktop

  Remote Desktop is a technology that allows you to access and control another computer from a different location using the internet or a network.

Basically, it's like sitting in front of another computer even though you're physically somewhere else.

- osTicket system

  osTicket is a free, open-source help desk and ticketing system used by IT support teams to manage, track, and resolve technical problems reported by employees or customers.

Basically, osTicket is a system where people submit IT problems, and IT support technicians receive, manage, and resolve those problems through tickets.


<h2>Operating Systems Used </h2>

- Windows 11
- Garuda Linux (Linux is a free and open source operating software and there are different distributions of Linux, aka versions. Garuda is a distribution of Linux that I prefer to use)

<h2> Objective</h2>

Create a ticket using the User portal inside osTicket as an End User (I’ll pretend to be an End User with a problem).

After the ticket is created I’ll login as a Help Desk technician (IT person). I’ll observe the ticket, triage it, then work it to completion.

<h2> Login to Microsoft Azure, get Windows 11 virtual machine login information</h2>

<p>
  <img width="1580" height="822" alt="logging-in-to-microsoft-azure" src="https://github.com/user-attachments/assets/9abdecd4-a79e-4413-a540-d309c047d940" />

</p>

<p>
  First, I'm going to login in to Microsoft Azure using this link:  https://portal.azure.com. This is the first screen I see after logging in. From here, near the top of the screen where it says "Azure Services" it says "Virtual Machines". I'll click that to go to the virtual machine that I have already created beforehand. 
</p>

<p>
<img width="1901" height="930" alt="gettingipaddressfrom-osticket-vm" src="https://github.com/user-attachments/assets/756917c3-13d3-4a5f-8eba-423c52387f46" />

</p>
<p>
First thing, I created a Windows 11 virtual machine in Microsoft Azure. I'll need the public IP address, username, and password of the virtual machine so I can remote desktop in to the virtual machine. You can see the public IP address in the photo.
</p>

<h2>Using RDP (Remote Desktop Protocol) to connect to virtual machine</h2>
<br />

<p>
<img width="1912" height="1080" alt="remotedesktop-loginscreen" src="https://github.com/user-attachments/assets/d573cbe3-5416-4bcc-a0e9-7945908bcba9" />

</p>
<p>
The software I'm using on my laptop is Garuda Linux. Here you can see I'm using Remmina, a Remote Desktop Protocol application, one of the main options for using RDP on Linux.
  
  To connect to the virtual machine (osticket-vm), I need to enter a name for the connection profile. I have named the connection name "osticket-vm" to keep things simple. Worth noting, if you're using remote desktop to connect to a Windows computer, the protocol will always be RDP. So, next to "Protocol" there is a drop down menu. I have selected "RDP: Remote Desktop Protocol" since I'm connecting to a Windows 11 virtual machine. From there next to where it says "Server", you type in the public IP address of the machine you want to connect to. Next you type in the username and password in the corresponding fields. From here I'll connect to the Windows 11 virtual machine by pressing the connect button.
</p>
<br />

<h2>Creating a ticket as an End User (Karen)</h2>

<p>
<img width="1826" height="1028" alt="end-user-loginscreen" src="https://github.com/user-attachments/assets/ae10a4af-2901-42a3-acbc-6537d143cf70" />

</p>
<p>
Here you can see the portal screen for an End User to create a ticket. 
   
   This is the link that took me to that screen "http://localhost/osTicket", which only works on this virtual machine because osTicket has already been installed and configured beforehand. For this lab though, the focus will only be an end User creating a ticket and an Agent observing and working the ticket to completion.
   
   From here click "Open New Ticket".
</p>

<p>
  <img width="1861" height="1038" alt="creating-ticket-as-Karen" src="https://github.com/user-attachments/assets/9253eb1b-6468-4f0c-8827-70adb6f2b837" />

</p>

<p>
  As Karen, I'm filling out my info.  I'm also describing the business issue as best as I can, the scenario is an employee at a bank is creating a ticket and someone from the IT department will work on the issue until the issue is resolved, during that process comments and updates will be made to the ticket.
   
   After that I'll click "Create Ticket"
</p>

<p>
  <img width="1867" height="1035" alt="Screenshot_20261119_210021" src="https://github.com/user-attachments/assets/335a0868-cf4a-470c-b248-b2ca91f83181" />

</p>

<p>
  Ticket has been created.
</p>

<h2>
  Login as John (Help Desk Technician)
</h2>

<p>
  <img width="1850" height="1041" alt="login-as-John(Agent)" src="https://github.com/user-attachments/assets/bf930edf-0c2d-4b94-a6ec-9fd302739fb9" />

</p>

<p>
  From here, I'll login as John, a Help Desk technician into the Agent portal. The scenario is I'm just getting to work and logging in to my work computer.
   
   I'll observe the ticket and work it to completion, if however the issue is above my knowledge and understanding or if the issue is meant for a specific department, I'll forward the ticket to a department better equipped to solve the business issue.
</p>

<p>
  <img width="1860" height="1044" alt="osTicket-homescreen-forJohn" src="https://github.com/user-attachments/assets/2cbc72c5-bba0-47e9-8018-6fab68746c13" />

</p>

<p>
  Here, on the home screen as John, I can see the ticket that Karen has created. I'll click it to open it and observe the ticket.
</p>

<p>
  <img width="1868" height="1034" alt="observing-the-ticket-asJohn" src="https://github.com/user-attachments/assets/2e21b81c-f868-412b-bccf-c6ccdf4900a4" />

</p>

<p>
  <img width="1863" height="1044" alt="observing-the-ticket-asJohn2" src="https://github.com/user-attachments/assets/8f1c8d94-a114-4e4c-80ac-b0c5371d3086" />

</p>

<p>
  From here,in this pretend example I contacted Karen either by phone or more likely sent a message through a business messaging system. Usually you want to reach out to the person who made the ticket to get as much information as possible so you have the best chance to understand and resolve the issue. Once I've  verified what's going on and the severity of the issue, first thing I'll do is change the priority of the ticket since I noticed that hasn't been set. There will be times when a ticket pops up that hasn't been fully filled out.
</p>

<p>
  <img width="1870" height="1046" alt="changing-priority-of-problem-on-ticket" src="https://github.com/user-attachments/assets/b4d0041e-6e30-4702-ad41-5a062a9de611" />

</p>

<p>
  Next to "Priority", it says "Normal". I clicked that so I can change the priority level to a more urgent level since the entire business system is down. I'll change it to "Emergency" and expalin why. Then I'll click "Update".
</p>

<p>
  <img width="1859" height="1043" alt="changing-the-SLA-plan" src="https://github.com/user-attachments/assets/2b00adeb-c4a8-42d5-bd6b-ae5232e7a463" />

</p>

<p>
  After that, I noticed the SLA plan hasn't been set. I'll set it to: Sev-A. The reason is because this is a business critical issue and needs to be resolved ASAP. 

  In this pretend example, Sev-A dictates that once the ticket has been created it has 1 hour to be completed until it is considered overdue. Also, if need be, the ticket can be worked on outside of business hours 24/7 until completion. 

  For this, next to "SLA Plan", it says "Default SLA". I'll click that, set the SLA Plan to Sev-A and explain why. Then I'll click "Update".
</p>

<p>
  <img width="1865" height="1042" alt="changed-the-help-topic" src="https://github.com/user-attachments/assets/0866e1c6-3453-4d4d-a4b2-d332734b35a5" />

</p>

<p>
  I'll also change the Help Topic from "General Inquiry" to "Business Critical Outage" which is a more appropriate help topic. For that, next to "Help Topic", click "General Inquiry" then a pop up will appear. In the drop-down menu, I chose "Report a problem/business critical outage" and explained why. Then I clicked "Update".
</p>

<p>
  <img width="1870" height="1041" alt="writing-comment-on-ticket" src="https://github.com/user-attachments/assets/b7b2f6ca-44f1-49f7-a93a-c4d76f01e9de" />

</p>

<p>
  From here, I'll also add a comment saying that I'll pass this ticket along to the SysAdmin Department. The scenario is that I'm an entry level Help Desk technician, therefore would not be able to solve this issue and will forward it along to the correct department.
</p>

<p>
  <img width="1869" height="1037" alt="ticket-comments-updated-after-every-change-made" src="https://github.com/user-attachments/assets/6aa502db-85e0-4251-955f-2bfbe0c18f1e" />

</p>

<p>
  It's worth noting that, for every change that's made to the ticket and every comment that's made, it's all there to see on the ticket and everyone who is tied to this ticket gets notifications as well.
</p>

<p>
  <img width="1870" height="1042" alt="reassign-ticket-to-Jane-SysAdmin" src="https://github.com/user-attachments/assets/c620a8c8-3414-443d-a37c-fccb769cb5f6" />

</p>

<p>
  Now I'll reassign the ticket to Jane,who works in the SysAdmin department. I'll click "John Doe" next to '"Assigned to" change it to "Jane Doe", then click "Assign".
</p>

<p>
  <img width="1857" height="1035" alt="transferring-to-SysAdmin-dept" src="https://github.com/user-attachments/assets/ef73ec1f-832c-488c-8101-68f660d18a4d" />

</p>

<p>
  I'll also transfer the ticket over to the SysAdmin Department. Next to "Department" it says "Support". I'll click that, then change it to "SysAdmin". After that I shouldn't have access to the ticket, as John, due to permissions. 
</p>

<h2>
  Logging in as Jane in the SysAdmin department
</h2>

<p>
  <img width="1855" height="1033" alt="logging-in-as-Jane-SysAdmin" src="https://github.com/user-attachments/assets/a2d23c5f-1114-49d7-8414-ee0511a31a0e" />

</p>

<p>
  Here I'm on the login portal screen for Admin/Agents. I'll login as Jane in the SysAdmin department. The scenario is now Jane is just getting to work and logging in to her work computer.
</p>

<p>
  <img width="1870" height="1041" alt="ticket-on-homepage-as-Jane" src="https://github.com/user-attachments/assets/61220b63-2dc1-4429-967f-7fe7d7e53a48" />

</p>

<p>
  Here I can see the ticket on the homepage. I'll click it to open it and see what's going on.
</p>

<p>
  <img width="1872" height="1038" alt="jane-viewing-ticket" src="https://github.com/user-attachments/assets/6f1fc9bc-4740-4dda-a57c-7e35d5321f21" />

</p>

<p>
  <img width="1885" height="1040" alt="jane-viewing-ticket2" src="https://github.com/user-attachments/assets/457b40ba-2713-4026-aba9-8bc26fe6815b" />

</p>

<p>
  As Jane, I'm able to see who created the ticket, all the changes and comments that have been made.
</p>

<p>
  <img width="1077" height="264" alt="Jane-leaving-comments-then-closing-ticket" src="https://github.com/user-attachments/assets/83227696-6182-4134-9fcb-9cbdf871519b" />

</p>

<p>
  For the sake of this example, the scenario is that something happened with the server. As Jane I checked the settings, then restarted the server.  After confirming that everything was back up and running, I reached out to Karen and confirmed everything was back up to speed. Once issue has been resolved, I will now close the ticket.
</p>

<p>
  <img width="1171" height="385" alt="ticker-being-set-to-resolved2" src="https://github.com/user-attachments/assets/717563a3-f874-4214-b925-385f1c987c4c" />

</p>

<p>
  From here, next to "Status", it says "Open", I'll click that and change it to "Resolved". Then I'll click "Close" and the ticket will become resolved.
</p>

<p>
  <img width="1271" height="437" alt="ticket-officially-resolved" src="https://github.com/user-attachments/assets/f5f69f00-9747-4be0-9f6e-e8d6f53ab093" />

</p>

<p>
  Ticket has been resolved!
</p>
<br />
