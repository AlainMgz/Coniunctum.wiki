### Welcome to the Coniunctum wiki!

Here I'll do my best to describe how to use and install this Python Blockchain. A few pieces of information before we begin : 
1. This is not intended for commercial use, rather for educational purposes.
2. It works on every system supporting Python 3+ and therefore pip (tested on Linux, Windows, Android with Termux, should also work on Mac).
3. Contributions and suggestions are always welcome.
4. You can check the whitepaper of this project [here](https://mega.nz/file/Dpw02SJI#MSTTIg6L9TAcZq1A4736r-a-bEjTGkf9X99nAW-J6-U) for more details on how it operates.

***

### So let's start with the installation process
##### We provide two build options, choose which one suits you best
- ### Build the client with Nix
  * If you don't have `nix` installed, install it with `curl -L https://nixos.org/nix/install | sh`
  * Verify the installation with `nix --version`, it should output something like `nix (Nix) 2.3.10`
  * If your client is going to be a node or a miner, you need a static IP address. Simple wallets don't need a static IP.
  * Choose a directory to clone the Coniunctum repo, and clone it using `git clone https://github.com/AlainMgz/Coniunctum.git`
  * Enter the cloned directory with `cd Coniunctum`
  * Now there are two possibilities, open the `source_data.json` file and modify according to your situation :
    - You already have at least one Coniunctum client setup (and running) in your local network, in this case modify the opened file by putting in the IP of the running client.
    - It is your first time running Coniunctum on your local network, in this case modify the opened file by putting in the IP of the machine you want to install your first Coniunctum client on (i.e the IP of the machine on which you are currently installing Coniunctum). This will generate a new genesis block and therefore a new blockchain.
  * Run `nix-build` to install the client
  * Run `nix-shell` to enter the nix environment
  * Now the `coniunctum` command should be available, run it to start the client
  * Repeat the last two steps when you want to run the client.
- ### Build the client from source
  * First make sure you have Python 3+ installed and working. You need to be able to run the command `python3 -V` without any error. Notice that we use `python3` and not `python` so carefully make sure that it works correctly.
  * Then, make sure you have a static IP address if you want this client to be a node or a miner (simple wallets don't need a static IP).
  * (Optional) Create a virtual Python environment with your favorite tool.
  * Download the latest install archive from [here](https://github.com/AlainMgz/Coniunctum/releases/)
  * Extract it where you created you virtual environment (if you have one, otherwise extract it where you want it to be installed). Make sure to delete or move the install archive from where all the source code is.
  * [ Running the client for the first time on your local network ] As of release 0.2 Alpha, this blockchain only works on local networks, so if you are installing the first client of your local network, you will have to do some configuration
    1. > Modify the `source_data/ip_file.json` file and there put the IP address of your first client (this first client needs to be either a node or a miner so you have to have a static IP here).
    2. > This will tell the client to initialize a new blockchain when started. After setting up your first client, you will get a custom install archive, suited for your network that you can use to install the client on other machines of your network without having to modify the `source_data/ip_file.json` file.
  * Install the required pip packages with `python3 -m pip install -r requirements.txt`
  * Run the client with `python3 coniunctum.py`. It will setup your client and close the client when the setup is complete
  * You can now run your client normally with `python3 coniunctum.py`
***
### Using the Coniunctum Client
* After setting up, you can run your client normally. You will be greeted with a menu with several entries depending on what role did you choose at setup.
* Important notice : while in the menu, even if some information gets printed to the screen (like block received information) you are still able to interact with the menu by entering the possible inputs.
