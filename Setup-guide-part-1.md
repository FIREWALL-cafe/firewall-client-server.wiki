Taking over the Dreamhost account
- - -
1. Go to https://panel.dreamhost.com/index.cgi?tree=billing.payment
2. Login with:
Username: info@firewallcafe.com
Password: eCSP43lj7m
3. Press “Credit Card AutoPay” Add card, etc.

Launching the server
- - -
1. Go to https://console.aws.amazon.com/
2. Click “create a new AWS account”
3. Enter your account details
4. Choose “Personal Account” then enter your details there
5. Enter a credit card
6. Do the identity verification
7. Choose a support plan: Basic
8. Launch management console
9. Sign in with the email address/password you just entered
10. Click on “All services” and then “EC2” under Compute
11. Click "Launch Instance"
12. Scroll to Ubuntu Server 16.04 LTS and click "Select"
13. Leave the default t2.micro ("Free tier eligible”) option checked, click "Review and Launch"
14. Click “Edit security groups”
15. Click “Add rule” and then from the drop-down choose “HTTPS”
16. Click “Review and Launch"
17. Click “Launch”
18. Choose “Create a new key pair” and enter the name “fwc” (careful not to close this window too fast…)
19. Press "Download Key Pair,” this will let you login to the server, you should now have a file downloaded called “fwc.pem"
20. Click “Launch Instance”
21. Click “View Instances”
22. Click “Elastic IPs” from the sidebar
23. Click “Allocate new address”
24. Click “Allocate” button
25. Click “Actions” then “Associate address”
26. Click the dropdown arrow in the “Instance” text box and choose the first item, in yellow text
27. Click the dropdown arrow in the “Private IP” text box and choose the first item, also in yellow text
28. Click the “Associate” button
29. Click “Close”
30. Copy the first column value “Elastic IP,” that is your new server’s public IP address

Setting up the server
- - -
1. Open “Terminal.app” (in Applications/Utilities)
2. Commands: (it’s ok to copy/paste, but do them one line at a time, look out for error messages)
cd ~/.ssh
mv ~/Downloads/fwc.pem .
chmod 600 fwc.pem
nano config
3. The nano text editor should open, enter the following:
Host fwc
 User ubuntu
 IdentityFile ~/.ssh/fwc.pem
 Hostname [ip address you copied above]
4. Type ctrl-O to write the file, hit enter to accept the filename (not cmd, ctrl, like to the left of opt)
5. Type ctrl-X to exit
6. In the Terminal type: ssh fwc
7. Type “yes” and press enter to accept the SSH key
8. You should see some intro text and “ubuntu@[ip address]:~$”
9. Type the following commands:
sudo apt-get update
sudo apt-get upgrade -y
10. You will get a confirmation screen about grub menu.lst, press enter to accept the default
11. Press enter again to accept the default again
12. Type the following commands:
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
git clone https://github.com/dphiffer/firewall-cafe.git
exit

There is more to do after this, but maybe you can get started while I write up the rest.