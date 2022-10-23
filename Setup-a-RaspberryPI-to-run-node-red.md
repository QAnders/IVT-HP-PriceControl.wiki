I have gotten a few questions on how to get the RaspberryPI up and running so I figured to collect the information here.

## Requirements
* A RaspberryPI, BananaPI or other compatible version (must have GPIO)
* An micro-SD card, at least 16 GB (but I recommend 32 GB) and Speed Class 10 (UHS Speed Class 3) and an adapter so that you can run it in a computer
* A monitor with HDMI (and a micro-HDMI adapter if you are using RaspberryPI 4)
* A wired mouse and keyboard, or a wireless with USB "dongle"
* A relay board for RaspberryPI
* Optional: Temperature sensors


## Start it

Before we start it we have to get the Raspian OS over to the SD card:
Step 1: Download and Install Raspberry Pi Imager: https://www.raspberrypi.org/software/
Step 2: Run Raspberry Pi Imager and Format the SD Card
Step 3: Burn the Raspberry Pi OS Image to the SD Card
Easy as that, but else read the instructions here: https://youtu.be/ntaXWS8Lk34 and check the video https://youtu.be/ntaXWS8Lk34

Insert the SD card into the SD card slot (on the underside, normally, of the RaspberryPI).

Connect the monitor using HDMI to the RaspberryPI and the mouse and keyboard (or through the USB dongle) and then plugin the USB charger/Power and wait for it to boot up.

## Installing

Start by updating your OS, so open a terminal and execute the two update commands:

`sudo apt-get update`

`sudo apt-get upgrade`

![image](https://user-images.githubusercontent.com/12028885/197392204-c0912309-dcfb-48c3-ac2c-74106d7a5995.png)

Next thing I do is to enable SSH, VNC and 1-Wire.
![image](https://user-images.githubusercontent.com/12028885/197391790-154541a6-bb43-45c8-8adb-2cfccac93332.png)

You need to setup VNC with a password, and I recommend to go and register an account with RealVNC Connect (or use the free TightVNC) so you can connect to your RaspberryPI from anywhere.

After a restart to enable the services I'd recommend to install FireFox as it runs much lighter on the PI compared to Chrome...

- Open the main menu, and go into Preferences
- Start the "Add / Remove software" tool
- In the search engine, type "firefox-esr"

![image](https://user-images.githubusercontent.com/12028885/197391728-a796fd27-9dfc-4136-b049-7bfe5a4645c9.png)

Give the `sudo` password and you'll have Firefox in the "Internet" menu to start.

## Installing/setup node-red

node-red comes preinstalled in Raspian but we want to upgrade it a bit and set it to auto-start at startup, and enable a password!

Start by checking your `node` version, in the terminal: `node -v`

Anything above `12` is fine, but `16` is preferred!

Execute the following in the terminal to update node-red and install node v16 (if you already have v16 or above you can skip the `--node16` flag at teh end):
```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered) --node16
```
Answer "yes" to the questions...
![image](https://user-images.githubusercontent.com/12028885/197392688-e17d8062-24be-408f-af9a-feb2b5b5316d.png)

### Setup as Service

Node-red installs as a Service by default but we want node-red to run when the Pi is turned on, or re-booted, and we can enable the service to autostart by running the command:

`sudo systemctl enable nodered.service`

To disable the service (if you want to remove it), run the command:

`sudo systemctl disable nodered.service`

### Security/Password

I strongly recommend to follow the guide here, https://nodered.org/docs/user-guide/runtime/securing-node-red, to setup HTTPS and securing the HTTP nodes. However, if you are only going to use the Pi in your own home network it's not really that important... If you setup HTTPS, also enable it to run `Let’s Encrypt` which automatically (and securely) keeps your certificates up to date (Guide: https://pimylifeup.com/raspberry-pi-ssl-lets-encrypt/).

You should setup a password for node-red though!

Before we can edit the password we must start node-red first so that it creates the `settings`file for us, execute: 

`node-red-start`

![image](https://user-images.githubusercontent.com/12028885/197393092-0bce09fb-3530-45b5-9ddc-2efdb046a4a8.png)

Once it has started hit [CTRL+C] to stop it and then execute `vi ~/.node-red/settings.js`
(If you haven't used `vi` before, you are in for a treat... It works in mysterious ways, first you are in "read-only" mode and only a few keys works as "actions" but you can always hit [Esc] key to get back to "read-only" if you get out of it and typing `:q` (or `:q!`) exits `vi`)

Use the arrow keys to find this section:
![image](https://user-images.githubusercontent.com/12028885/197393272-bae7d20c-7725-48d6-a77c-81e34b49c8fa.png)

Use the arrow keys to "step" to the first `/` as shown in the picture and then hit the `x` key (delete in `vi`) twice. Move down one row and remove the rest all the way down:
![image](https://user-images.githubusercontent.com/12028885/197393386-300f836c-88da-4035-8f18-c6367b52c049.png)

Now to ensure you are in "read mode" hit [Esc] and then hit `:wq` (where colon `:` sets you in "command mode" and `w` is "write/save" and `q` is "quit")

Back in the terminal execute: `node-red admin hash-pw`

It'll ask you for the password and show you the hash for it. Copy the hash to the clipboard (including the dollar sign).

Open `vi` again (you can hit the up-arrow in the terminal to step through the history of commands).
Go down to the same section an `x` aways the whole old password so only `""` remains. Set the cursor on the first `"`, hit `i` (for "insert") and then paste ([Shift]+[Insert]) the hash in between the quotation marks. Hit [Esc] and then `:wq` again.
(If you mess up, hit [Esc] followed by `:q!` to exit out and try again...)

Now execute `node-red-restart` and you can open Firefox and paste the URL `http://localhost:1880/` which will open the Node-red GUI, and it should ask you for a password.

Now is a good time to restart your Pi to make sure the node-red starts a new after the reboot!


## Importing the flow


