# Create & configure an AWS EC2 Windows instance.
In EC2 instances, create a new instance. Be sure to keep the PEM key.
Set inbound/outbound security rules like so:
Allocate an Elastic IP and associate it with the instance.

# Build your game.
Configure the Network Manager in your project as appropriate:
If using HTTPS secure connection, tick the “Client Uses Wss” and “SSL Enabled” boxes.
Else, leave both boxes unticked.
Build your game using the Windows platform. Be sure to tick the “Server Build” box.
Compress & upload your game to your Google Drive.

# Running your build on the Remote Desktop Client.
Connect to the RDP client (you will need to upload your PEM key to see the password).
Add TCP and UDP rules to the virtual machine
Enable javascript, downloads, etc. in the browser settings.
Go to Google Drive and download the server build. Unzip the build and run the game executable.
