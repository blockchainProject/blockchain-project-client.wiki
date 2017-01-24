# Installing GrabJob from the source

Since the VPS instructions are installing from source on Linux, below are instructions for installing on Windows and Mac OSX.

## 4.1 Windows
I am going to assume you have installed `git`, `python 2.7` and `pip` into your computer and added them to your `$PATH`.

You will need to add your Python directory to the Environment variables to be able to use the python commands freely, you can follow these instructions to do so: 
http://stackoverflow.com/questions/6318156/adding-python-path-on-windows-7 
### Install Dependencies for the GrabJob Server

*   Install `setuptools`
    *   Download the `ez_setup.py` file from [https://pypi.python.org/pypi/setuptools](https://pypi.python.org/pypi/setuptools)
    *   Doesn't matter where you download it to, but open the terminal and install it: `python ez_setup.py`
*   Install Microsoft C++ compiler for Python 2.7
    *   Download and install from [https://www.microsoft.com/en-au/download/details.aspx?id=44266](https://www.microsoft.com/en-au/download/details.aspx?id=44266)
*   Install `miniupnpc`
    *   Download the file from [https://openbazaar.org/downloads/miniupnpc-1.9-cp27-none-win_amd64.whl](https://openbazaar.org/downloads/miniupnpc-1.9-cp27-none-win_amd64.whl)
    *   Open the terminal and install: `python -m pip install miniupnpc-1.9-cp27-none-win_amd64.whl`
*   Install `pynacl`
    *   Download the file from [https://openbazaar.org/downloads/PyNaCl-0.3.0-cp27-none-win_amd64.whl](https://openbazaar.org/downloads/PyNaCl-0.3.0-cp27-none-win_amd64.whl)
    *   Open the terminal and install: `python -m pip install PyNaCl-0.3.0-cp27-none-win_amd64.whl`
*   Install OpenSSL for Windows
    *   Download and install Win64 OpenSSL v1.0.2j from [https://slproweb.com/products/Win32OpenSSL.html](https://slproweb.com/products/Win32OpenSSL.html)

### Install Dependencies for the GrabJob Client

*   Install NodeJS
    *   Download and install from [https://nodejs.org/en/](https://nodejs.org/en/)

## 4.2 OSX

### Install Dependencies for the GrabJob Server

*   Install Xcode command line tools
    *   Open the terminal and type: `xcode-select --install`
*   Install homebrew
    *   `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
    *   `brew update`
    *   `brew doctor`
*   Install `git`, `libffi`, `openssl`, and `python`
    *   `brew install git`
    *   `brew install openssl`
    *   `brew install libffi`
    *   `brew install python`
*   Install cryptography library (_El Capitan_)
    *   `sudo env LDFLAGS="-L$(brew --prefix openssl)/lib" CFLAGS="-I$(brew --prefix openssl)/include" pip install cryptography`

### Install Dependencies for the GrabJob Client

*   Install Node
    *   `brew install node`
*   Install npm
    *   `brew install npm`

## 4.3 Linux

The instructions for installing GrabJob-Server in Linux are identical to setting a node up on a VPS. However, there are unique installation scripts depending on the version of Ubuntu or Debian that you are running, which you can find [here](https://gist.github.com/drwasho/63d8e4189b3f1ce9ebb433ebce790c8d).

### Install Dependencies for the GrabJob Client

*   Install npm
    *   `sudo apt-get install npm`
*   Install NodeJS
    *   `curl -sL` [`https://deb.nodesource.com/setup_0.12`](https://deb.nodesource.com/setup_0.12) `| sudo bash -`
    *   `sudo apt-get install -y nodejs`
    *   If you have problems install NodeJS in Linux, follow [these instructions](https://github.com/nodejs/node-v0.x-archive/wiki/Installing-Node.js-via-package-manager?utm_source=%5Bdeliciuos%5D&utm_medium=twitter)
*   Install Electron-prebuilt
    *   `npm install electron-prebuilt`
*   Clone the client repository into a directory of your choice
    *   `git clone`[`https://github.com/blockchainProject/blockchain-project-client.git`](https://github.com/blockchainProject/blockchain-project-client.git)
    *   Navigate into the new folder you just created
    *   `cd blockchain-project-client`
*   Install the client
    *   `npm install`
*   Run the client
    *   `npm start`

## 4.4 Install the GrabJob Server (all OS's)

1.  Install GrabJob server repository somewhere on your computer
    1.  **Note:** if you ran the script above, you do not need to do this step.
    2.  `git clone` [`https://github.com/blockchainProject/blockchain-project-server.git`](https://github.com/blockchainProject/blockchain-project-server.git)
    3.  Navigate to the newly created `blockchain-project-server folder`
        1.  `cd blockchain-project-server`
    4.  Install other dependencies
        1.  `pip install -r requirements.txt`
        2.  [create a virtual environment](https://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/) if it doesn't work   
        3.  Lookout for potential errors; if there are, ask team members
            1.  Rerun this command if you had to fix any bugs
2.  Setup authentication
    1.  Open the `ob.cfg` file in the `blockchain-project-server` folder
        1.  If you only have a terminal if you're using Linux, you can open it using `nano` (if you don't have it, `sudo apt-get install nano`)
            1.  `nano ob.cfg`
            2.  If you use Windows, you will need to access the folder manually and open it with a text editor
        2.  Scroll down until you find these lines:
            1.  `#USERNAME = username`
            2.  `#PASSWORD = password`
        3.  Remove the `#` in front of USERNAME and PASSWORD
        4.  Change the username and password to whatever you want, for example:
            1.  `USERNAME = tai`
            2.  `PASSWORD = password`
3.  Run the server
    1.  `python openbazaard.py start` 
*once the server start running, jump to [4.4](https://github.com/blockchainProject/blockchain-project-client/wiki/How-to-Install-GrabJob-Manually#44-install-the-grabjob-server-all-oss)*
    2.  Other flags you may want to use:
        1.  `-d` (daemon) runs the server as a background process
        2.  `-a` allows you to permit a specific IP address to make `REST` and`Websocket` API calls
            1.  If you want to make your server accessible from _anywhere_, set the ip address to `0.0.0.0`
            2.  The server can only be accessed with the proper authentication settings, which you should have set in Step 5!
        3.  Example of how I run my node: `python openbazaard.py start -da 0.0.0.0`
    3.  If you want to stop the server, you need to open a second terminal at the server's location (if the server isn't running in the background) and type: `python openbazaard.py stop`
        1.  This shuts down the server properly and you won't get any weird connectivity issues if you try to start the server again immediately
        2.  You can also restart the server with: `python openbazaard.py restart`

## 4.4 Install the GrabJob Client (all OS's)

1.  Clone the client repository into a directory of your choice
    1.  `git clone`[`https://github.com/blockchainProject/blockchain-project-client.git`](https://github.com/blockchainProject/blockchain-project-client.git)
2.  Navigate into the new folder you just created
    1.  `cd blockchain-project-client`
3.  Install the client
    1.  `npm install`
4.  Run the client
    1.  `npm start`
    2.  The GrabJob server must be running for the Client to work properly. It will start by searching for the server running on`localhost`.
    3.  If it fails to connect, a modal will pop-up allowing you to change the location of the server (if not `localhost`), ports (you shouldn't have to change these), and the username & password.
        1.  Make sure that the username and password match what you entered in `ob.cfg`
    4.  If you are running the server for the first time, it may take a minute or so to connect as the server is generating a GUID (GrabJob address). Be patient!

## 4.5 Updating the Server and Client Components

*   Make sure the server or client are shutdown
*   Open the terminal and type `git pull` in the `blockchain-project-server` or`blockchain-project-client` folders
*   Check for regular updates on a daily basis

## 4.6 Setup SSL

*   Instructions can be found here: [https://slack-files.com/T02FPGBKB-F0XK9ND2Q-fc5e6500a3](https://slack-files.com/T02FPGBKB-F0XK9ND2Q-fc5e6500a3).
*   **Warning:** without an SSL connection to your remote node, you are vulnerable to MITM attacks and your authentication details are unencrypted. Do not run a remote node without SSL enabled!

