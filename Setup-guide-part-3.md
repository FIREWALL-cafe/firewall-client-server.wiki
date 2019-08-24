Setup proxy server
- - -
1. SSH back into the server: ssh fwc
2. Type the following:
sudo nano /etc/ssh/sshd_config
3. Add the following line to the top of the file:
AllowTcpForwarding yes
4. Type ctrl-X, then Y, then enter to accept the name sshd_config
5. Type the following:
sudo service ssh restart
cat firewall-cafe/server/service-key.json
6. Look at the contents of the file and copy the value for “private_key_id” to your clipboard
7. Logout by typing exit

Setup client config
- - -
1. Type the following:
nano ~/Documents/firewall-cafe/client/config.js
2. Edit the file to look like this:
var config = {

   // This is where the client will send translation requests and broadcast its
   // images.
   serverURL: 'https://translate.firewallcafe.com/',

   // Set this to the 'private_key_id' value from service-key.json
   sharedSecret: '[private key ID you copied above]',

   libraryURL: 'https://firewallcafe.com/wp-admin/admin-ajax.php?action=fwc_submit_images',

   // This will send all non-Baidu traffic through a SOCKS proxy on port 8888
   enableProxy: true

};
3. Exit by typing ctrl-X, type Y to save, accept the filename by pressing enter
4. Type ‘exit’ to logout from the SSH connection

Setup proxy client
- - -
1. Type the following (on your Mac, not on the server):
nano ~/.ssh/config
2. Edit your SSH config and add the last 3 lines:
Host fwc
 User ubuntu
 IdentityFile ~/.ssh/fwc.pem
 Hostname (server IP)
 DynamicForward 8888
 ServerAliveInterval 5
 ServerAliveCountMax 3
3. Exit with ctrl-X, Y to save, enter
4. Start proxy connection by typing the following:
4. Type the following to open a proxy connection:
ssh -f -N fwc

If Google stops working because of a connection issue, try doing that command above again.

Test it all out in Chrome
- - -
1. Open Chrome
2. Go to chrome://extensions/
3. Press the “reload” link under Firewall Cafe 1.0.1
4. Click the “Load unpacked extension” button
5. Navigate to Documents/firewall-cafe/supersleeper and click the “Select” button
6. Open one tab with https://www.google.com/img
7. Open the other tab with https://image.baidu.com/

If things don’t work, look in the JavaScript Console (cmd-opt-J) and then reload the page