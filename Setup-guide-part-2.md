Set up the DNS
- - -
1. Go to https://bluehost.com/ and login
2. Click on “DNS Zone Editor” under domain management
3. Select “firewallcafe.com”
4. Click the “Edit” button on the “translate” row
5. Enter the server's IP address from before and click “Save”
6. Wait 4 hours for the DNS to propagate

Set up the Google services
- - -
1. Go to https://console.cloud.google.com/
2. Sign in with your Google login
3. Choose email preference (“no" is fine), “yes” to terms of service, click “Agree and continue”
4. Click “Select a project” at the top left of the page
5. Click the “+” button
6. Enter the name “Firewall Cafe”
7. Click “Create”
8. Click the “Select a project” dropdown again
9. Click on “Firewall Cafe”
10. Click “Billing”
11. Click “Link a billing account”
12. Click “Create billing account”
13. Again, agree to terms, click “Agree and continue”
14. Account type: individual
15. Enter your contact info
16. Enter your credit card info
17. Click “Start my free trial”
18. Click the “hamburger menu” link in the top left corner
19. Click “APIs and Services”
20. Click “Enable APIs and Services”
21. Search for “translate”
22. Click on “Google Cloud Translation API”
23. Click “Enable”
24. Click “Credentials” on the left sidebar
25. Click “Create credentials” button
26. Click “Service account key”
27. Choose “New service account”
28. Service account name: “fwc" Role: Project > Owner
29. Leave “JSON” selected and click “Create”
30. Save the file
31. Click “Close”
32. Click “Create credentials” button again
33. Choose “API Key”
34. Copy the key to your clipboard and click “Close”

Configuring the server
- - -
1. Find the file you just downloaded, rename it: service-key.json
2. Open Terminal.app
3. Enter the following commands:
scp ~/Downloads/service-key.json fwc:~/firewall-cafe/server/
ssh fwc
4. You should be logged onto the server again
5. Type the following:
sudo add-apt-repository ppa:certbot/certbot
6. Press enter to continue
7. Type the following: (the third line is kind of long and may wrap, but it’s just one command)
sudo apt-get update
sudo apt-get install certbot -y
sudo certbot certonly -d translate.firewallcafe.com
8. Choose “1” to spin up a temporary webserver
9. Type your email address and press enter
10. Type “a” to agree and press enter
11. Type “n” to not receive email and press enter
12. Type the following commands:
sudo cp /etc/letsencrypt/live/translate.firewallcafe.com/cert.pem ~/firewall-cafe/server/
sudo cp /etc/letsencrypt/live/translate.firewallcafe.com/privkey.pem ~/firewall-cafe/server/
sudo cp /etc/letsencrypt/live/translate.firewallcafe.com/fullchain.pem ~/firewall-cafe/server/
cd firewall-cafe/server/
sudo chown ubuntu *.pem
cp config-example.js config.js
nano config.js
6. Edit the file to look like this: (don’t leave any spaces before/after the apiKey, the spreadsheetID comes from the Google Doc URL)
module.exports = {

       // Set to whatever port number you want
       port: 443,

       // Used for Google Translate API. Copy from:
       // https://console.cloud.google.com/apis/credentials
       apiKey: '[key you just copied above]',

       // The long string of letters & numbers in the Google Doc URL
       spreadsheetId: '1OqsfzBT_GtGaorbVXFv1oU9u7eUrXl_isC_Iw8etw1Q',

       // For SSL
       sslKey: './privkey.pem',
       sslCert: './cert.pem',
       sslChain: './fullchain.pem',
};
7. Type ctrl-X to exit, type ‘Y’ to save changes, write to config.js
8. Type the following commands:
npm install
sudo nodejs index.js
9. You should see "Starting translation server on port 443” and then some numbers of records from the Google sheet
10. Press ctrl-C to stop the server
11. Type the following commands:
screen -S fwc
sudo nodejs index.js
12. Press ctrl-A then D to disconnect from the screen session
13. Type exit to logout

Almost done! One more part coming soon...