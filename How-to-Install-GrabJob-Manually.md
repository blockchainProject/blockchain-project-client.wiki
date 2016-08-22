I am also going to assume you have installed git, python 2.7 and pip into your computer and added them to your $PATH.

## OSX
### INSTALL DEPENDENCIES FOR THE GRABJOB SERVER
- Install Xcode command line tools
-- Open the terminal and type: xcode-select --install
- Install homebrew
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew update
brew doctor
- Install git, libffi, openssl, and python
brew install git
brew install openssl
brew install libffi
brew install python
- Install cryptography library (El Capitan)
sudo env LDFLAGS="-L$(brew --prefix openssl)/lib" CFLAGS="-I$(brew --prefix openssl)/include" pip install cryptography
### INSTALL DEPENDENCIES FOR THE OPENBAZAAR CLIENT
- Install Node
brew install node
- Install npm
brew install npm

## Windows
### INSTALL DEPENDENCIES FOR THE OPENBAZAAR SERVER
- Install setuptools
Download the ez_setup.py file from https://pypi.python.org/pypi/setuptools
Doesn't matter where you download it to, but open the terminal and install it: python ez_setup.py
- Install Microsoft C++ compiler for Python 2.7
Download and install from https://www.microsoft.com/en-au/download/details.aspx?id=44266
- Install miniupnpc
Download the file from https://openbazaar.org/downloads/miniupnpc-1.9-cp27-none-win_amd64.whl
Open the terminal and install: pip install miniupnpc-1.9-cp27-none-win_amd64.whl
- Install pynacl
Download the file from https://openbazaar.org/downloads/PyNaCl-0.3.0-cp27-none-win_amd64.whl
Open the terminal and install: pip install PyNaCl-0.3.0-cp27-none-win_amd64.whl
- Install OpenSSL for Windows
Download and install from https://slproweb.com/download/Win64OpenSSL-1_0_2g.exe
### INSTALL DEPENDENCIES FOR THE OPENBAZAAR CLIENT
- Install NodeJS
Download and install from https://nodejs.org/en/


## Install the OpenBazaar Server (all OS's)
Install OpenBazaar server repository somewhere on your computer
Note: if you ran the script above, you do not need to do this step.
git clone https://github.com/OpenBazaar/OpenBazaar-Server.git
Navigate to the newly created OpenBazaar-Server folder
cd OpenBazaar-Server
Install other dependencies
pip install -r requirements.txt
Lookout for potential errors; if there are, go to our #installation-issues channel on the OpenBazaar Slack so we can help you
Rerun this command if you had to fix any bugs
Setup authentication
Open the ob.cfg file in the OpenBazaar-Server folder
If you only have a terminal if you're using Linux, you can open it using nano (if you don't have it, sudo apt-get install nano)
nano ob.cfg
Scroll down until you find these lines:
#USERNAME = username
#PASSWORD = password
Remove the # in front of USERNAME and PASSWORD
Change the username and password to whatever you want, for example:
USERNAME = drwasho
PASSWORD = password
Run the server
python openbazaard.py start
Other flags you may want to use:
-d (daemon) runs the server as a background process
-a allows you to permit a specific IP address to make REST andWebsocket API calls
If you want to make your server accessible from anywhere, set the ip address to 0.0.0.0
The server can only be accessed with the proper authentication settings, which you should have set in Step 5!
Example of how I run my node: python openbazaard.py start -da 0.0.0.0
If you want to stop the server, you need to open a second terminal at the server's location (if the server isn't running in the background) and type: python openbazaard.py stop
This shuts down the server properly and you won't get any weird connectivity issues if you try to start the server again immediately
You can also restart the server with: python openbazaard.py restart


## Install the OpenBazaar Client (all OS's)
Clone the client repository into a directory of your choice
git clonehttps://github.com/OpenBazaar/OpenBazaar-Client.git
Navigate into the new folder you just created
cd OpenBazaar-Client
Install the client
npm install
Run the client
npm start
The OpenBazaar server must be running for the Client to work properly. It will start by searching for the server running onlocalhost.
If it fails to connect, a modal will pop-up allowing you to change the location of the server (if not localhost), ports (you shouldn't have to change these), and the username & password.
Make sure that the username and password match what you entered in ob.cfg
If you are running the server for the first time, it may take a minute or so to connect as the server is generating a GUID (OpenBazaar address). Be patient!

