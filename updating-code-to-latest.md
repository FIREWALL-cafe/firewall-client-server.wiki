This is a 101 guide for updating the code using Git on macOS.

1. open a terminal
1. is git already installed? type `git` and hit enter

### installing git

1. first, we'll need homebrew. Copy this installation command from the [homebrew website](https://brew.sh/) and run it: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` (you may have to answer yes when it stops and asks if you want to install it)
1. install git with `brew install git`. If this doesn't work, try closing then reopening the terminal. You may also have to do this after it successfully finished installing git

### getting and running the code for the first time

1. check what folder you are cloning the code into. If you're not sure which folder the terminal is in, you can run `pwd` (print working directory) which will print /Users/<your username> if you're in your home directory
1. run `git clone https://github.com/FIREWALL-cafe/firewall-client-server`
1. open chrome and make sure it's in Developer mode (a setting in the extensions menu, you can always access it by going to chrome://extensions/)
1. click Load Unpacked
1. find the folder you just cloned the code into, and select the folder firewall-client-server/client

### updating the code

1. open the terminal and go to the folder with the code in it. If you cloned the code into your home directory, you'll need to go into its folder with `cd firewall-client-server` (cd means change directory)
1. update the code from within its folder with `git pull`
1. if it says more stuff than "Already up to date", then you got changes (unless there was an error)
1. reload the extension in chrome by clicking the reload icon in the extension menu