<b>My Networking Journey</b>

<p>This is my projects page to show the experience I gain through my learning journey.
I could use AI to provide a perfect professional display of my work but I don't think that
would be very authentic to what I am trying to display on this page. So I will have 
my own simple outline for each of my projects that is more focused on my steps and what I 
learned through the process of each project.</p>

Each outline will follow a 5 Step outline policy.<br>

Project Title:<br>
Project Objective/Task/Goal:<br>
Project Tools/Equipment/Software:<br>
Project Detailed Steps:<br>
Project Lesson Learned:<br>
<br>

* These projects will be guided by Google Gemini chat to help me through my projects and to understand the core principles that I need to take away from the project. I am new to the IT/Network industry so these projects are not meant as a flex of my skill level but more of experience gained to enhance my knowledge and foundational skills I need to start a successful career. (I understand AI is not always 100% accurate)
<hr>
#1
Project Title:Hardware Level Security Key<br>
Project Objective/Task/Goal: Setup USB-C Security Key for Windows 11 Local Login<br>
Project Tools/Equipment/Software:Swissbit Ishield Key 2<br>
<br>
Project Detailed Steps: I downloaded OpenSC 64bit and OpenSSL lite. Installed them both. I ran the command prompt in administrator and Gemini provided command lines for me to generate a certificate. I ran CertMgr and exported my certificate to the desktop as a saved file. I imported that saved certificate file to my slot 9A on my Swissbit device. Finally I ran command lines provided by Gemini to backup and then map my certificate to windows.I then restarted my computer to attempt to login with the Swissbit. ( Failed ) So I decided to apply my windows login password to the Swissbit and use the touch function to enter my password at the login screen.<br>
<br>
Project Lesson Learned: This was a great opportunity to learn the steps it takes to create and map a certificate key for network login like through active directory. The standard local windows login does not have the functionality to seek out a key certificate registered to a hardware device and use it as authentication. <br>
<br>
<hr>
#2
Project Title: PFsense Router Presetup for Starlink<br>
Project Objective/Task/Goal:Setup my Lenovo M920q mini with an installed Nic 2 port card as a PFsense Router for Starlink<br>
Project Tools/Equipment/Software: Lenovo M920q mini with installed 2 port NIC card/ PFsense Img on a usb drive.<br>
<br>
Project Detailed Steps: I powered on the Lenovo PC and entered the BIOS to ensure it would seek the USB drive as the initial start up. I encountered an error with the start up because BEOS was detecting the wireless Lan and I needed to disable it in the Bios. ( done ) During the install I learned that routing outgoing traffic through my intergraded Ethernet port wont slow down my internet speed because I asked Gemini why don't we use the other port on the NIC card I installed and it was explained to me.  ( Project paused... AI lies 😂 I need an internet connection to complete the setup process. Good thing i have my starlink kit..) Resuming now that I have setup starlink and got it going. I confirmed the partition and it is finally downloading and installing PFsense. Installation complete/restarted and we are all good.<br>
<br>
Project Lesson Learned: I learned that my internet strength wont bottleneck from passing it through my integrated network card. I also was reminded to not trust Ai for the 50th time. 😂  
<br>
<br>
<hr>
#3
Project Title: Moving my internet over to my PFsense router from my starlink router.<br>
Project Objective/Task/Goal: To have my PFsense router control my internet connection<br>
Project Tools/Equipment/Software: Lenovo M90q ( PFsense router ) <br>
Project Detailed Steps: Put starlink router in bypass mode, Add DNS and DHCP settings to PFsense <br>
<br>
Project Lesson Learned: I learned where to find the settings im looking for. The PFsense router has a lot of settings and vast menu system so Gemini helped me find what I was looking for. On the other hand gemini wasnt very helpful because the starlink router I have can not be put into bypass mode. So I fought with that for a good 30 mins trying to get my starlink router to accept bypass mode when I switched the button in the app. After restarting the router a few times and not making any changes I asked Grok on the starlink app and thats where I found out that I just needed to remove the starlink router all together in order to do what I was wanting to do. After that everything else was smooth. 
<br>
<br>
<hr>
#4
Project Title: Setting up Static IPs for all of my devices.<br>
Project Objective/Task/Goal: Everything has it's own static IP.<br>
Project Tools/Equipment/Software: Pfsense router, Unifi Switch, Network End Points<br>
Project Detailed Steps: I have done this before years ago. It was pretty simple and straight forward through the DHPC Leases menu. I just matched the mac address to the device, then applied the static IP on the router. Once all of them were saved, I just went one by one changing the settings in the network setting of each device to match the static IP I set. For the switch and AP I had to go into the devices menu to change those settings to match the static IP for those devices.
<br>
Project Lesson Learned: I guess you can say it was a good refresher and I learned where to find the IP configurations in the menu systems of the PFsense router and the Unifi switch.
<br>
<br>
<br>
<hr>
#5
Project Title: Setting up VLANS for all my devices<br>
Project Objective/Task/Goal: Setting up VLANS 10,20,30,40 and assigning devices to those VLANS.<br>
Project Tools/Equipment/Software: Pfsense router, Unifi Switch, Network End Points<br>
Project Detailed Steps: Create VLANS in the router, assign firewall rules, Assign VLANS in the switch, change network end point settings to match VLANS.
<br>
Project Lesson Learned: AI has the right steps. Just not in the right order. I spent a whole night frustrated because I locked myself out of my switch and my admin PC lost internet connection. So I learned through my own trial and error with using AI that there is an order to this operation. Always configure from top to bottom instead of bottom to top. Router, switch, End point. I lost contact with my switch and had to roll back my settings because the switch network app lived on the old settings and I should of changed those after the router and then brought my Admin pc online last. I learned a lot by doing this project even though Ai was involved it also caused a lot of trouble that made me think for myself and take the information it provided and use it to troubleshoot the mistakes it had me make.
<br>
<!--
**ByronChambers/ByronChambers** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
