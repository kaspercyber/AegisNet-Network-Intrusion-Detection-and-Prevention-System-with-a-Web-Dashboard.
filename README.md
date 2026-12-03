AegisNet
A network intrusion detection and prevention system (IDS/IPS) built in Python, with a Flask web dashboard.
What it does
AegisNet watches network traffic and flags suspicious activity such as port scans, ICMP floods and repeated login attempts. Alerts appear on a web dashboard with the source address, protocol and the rule that triggered, so you can see what is happening without reading raw packet logs. The prevention side can block an offending source.
Why I built it
Small networks and student labs often have no affordable way to spot attacks as they happen. I wanted a simple tool that shows what an intrusion looks like and how to respond to it.
Features
Detection of common attacks such as scans and floods
Live alerts on a web dashboard
Source blocking for prevention
Tested in a safe, isolated virtual lab
Requirements
Python 3.10 or newer
Flask and Scapy
Admin or root rights for packet capture
Installation
git clone https://github.com/YOUR-USERNAME/aegisnet.git
cd aegisnet
python3 -m pip install -r requirements.txt
Usage
sudo python3 aegisnet_web.py
Then open http://127.0.0.1:5000 in your browser. Use the port your app actually prints on startup.
Testing
I tested AegisNet in VirtualBox with a Kali Linux attacker and a target machine on the same virtual network. I generated pings, scans and SSH attempts from Kali and checked the alerts against Wireshark and Suricata.
Screenshots
Add a screenshot of the dashboard with an alert here.
Legal note
Use AegisNet only on networks you own or have written permission to test.
Author
Godswill Chukwuemeka Madu,
