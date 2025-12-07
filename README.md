<h1 align="center" style="text-align:center; color:#4CAF50;">🛡️ Born2beroot – System Administration Project 🛡️</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Project-42%20/%201337%20School-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/OS-Debian%20or%20RockyLinux-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Security-Hardening-red?style=for-the-badge">
</p>

<p style="font-size: 17px;">
<strong>Born2beroot</strong> is a system administration project where students create and configure a virtual machine using strict security and configuration rules.  
You will learn how to manage users, secure systems, configure partitions, set up SSH, enforce password rules, and install a firewall.  
This project teaches the essentials of Linux server administration and cybersecurity.  
</p>

<hr>

<h2 align="center" style="text-align:center; color:#FF9800;">🌐 Project Overview</h2>

<ul>
  <li>🚀 Create a virtual machine using <b>VirtualBox</b> or <b>UTM</b></li>
  <li>🐧 Choose between <b>Debian</b> or <b>Rocky Linux</b></li>
  <li>🔒 Configure system security (Sudo, Password policies, Firewall)</li>
  <li>🛠 Install & configure essential services</li>
  <li>📜 Create a signature monitoring script</li>
</ul>

<hr>

<h2 align="center" style="text-align:center; color:#2196F3;">📦 Mandatory Requirements</h2>

<h3 style="color:#3F51B5;">🔐 1. User & Group Management</h3>
<ul>
  <li>Create a user named <b>your_login</b></li>
  <li>Add to <b>sudo</b> and <b>user42</b> groups</li>
  <li>Strict sudo logging + security rules</li>
</ul>

<h3 style="color:#3F51B5;">🔑 2. Password Policy</h3>
<ul>
  <li>Minimum length: <b>10 characters</b></li>
  <li>Must include uppercase, lowercase, digit, special char</li>
  <li>Password validity: <b>30 days</b></li>
  <li>Reuse blocked: <b>2 generations</b></li>
</ul>

<h3 style="color:#3F51B5;">🛡 3. Sudo Configuration</h3>
<ul>
  <li>All sudo commands must be logged → <code>/var/log/sudo/</code></li>
  <li>TTY required</li>
  <li>Limit authentication attempts</li>
</ul>

<h3 style="color:#3F51B5;">🔥 4. Firewall</h3>
<ul>
  <li><b>Debian → UFW</b></li>
  <li><b>Rocky Linux → firewalld</b></li>
  <li>Allow only port <b>4242</b> (SSH)</li>
</ul>

<h3 style="color:#3F51B5;">🔗 5. SSH Server</h3>
<ul>
  <li>SSH must run on port <b>4242</b></li>
  <li><b>Root login must be disabled</b></li>
  <li>Login using SSH client from host machine</li>
</ul>

<h3 style="color:#3F51B5;">🧩 6. Partitioning / LVM</h3>

<pre style="background:#1e1e1e; color:#8bc34a; padding:15px; border-radius:8px;">
/boot
/
/swap
/home
/var
/srv
/tmp
</pre>

<hr>

<h2 align="center" style="text-align:center; color:#9C27B0;">📊 Monitoring Script</h2>

<p>Your system must display a signature script at boot using <b>cron</b>:</p>

<ul>
  <li>CPU load</li>
  <li>RAM usage</li>
  <li>Disk usage</li>
  <li>LVM status</li>
  <li>Active connections</li>
  <li>Current users logged in</li>
  <li>Sudo commands count</li>
</ul>

<hr>

<h2 align="center" style="text-align:center; color:#E91E63;">📚 Learning Outcomes</h2>

<ul>
  <li>Linux system configuration</li>
  <li>Firewall & SSH security</li>
  <li>User/group management</li>
  <li>Sudo hardening and logs</li>
  <li>Password security & PAM configuration</li>
  <li>LVM partitioning</li>
  <li>Shell scripting & automation</li>
</ul>

<hr>

<h2 align="center" style="text-align:center; color:#009688;">🧪 Testing Checklist</h2>

<ul>
  <li>SSH access via <b>port 4242</b></li>
  <li>Password policy validated using <code>chage</code></li>
  <li>Sudo logs in <code>/var/log/sudo/</code></li>
  <li>Firewall rules active</li>
  <li>Partitioning visible via <code>lsblk</code> & <code>df -h</code></li>
  <li>Monitoring script runs every boot (cron)</li>
</ul>

<hr>

<h2 align="center" style="text-align:center; color:#795548;">📜 License</h2>

<p style="font-size:16px;">
This project belongs to the <strong>42 Network / 1337 School</strong>.  
You may study, practice, and improve your Linux administration skills using this project.  
</p>

<hr>

<h1 align="center" style="text-align:center; color:#4CAF50;">🌟 Good Luck & Happy Hardening! 🌟</h1>
