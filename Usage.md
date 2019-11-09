
# Usage
- [Prepare (1) on Steam](#prepare-1-on-steam)
- [Prepare (2) on Savannah Manager](#prepare-2-on-savannah-manager)
- [Start a server](#start-a-server)
- [Connect to an other server](#connect-to-an-other-server)
  - [Connect Local PC Server](#connect-local-pc-server)
  - [Connect Remote PC Server](#connect-remote-pc-server)
- [Stop a server](#stop-a-server)
- [Force stop a server](#force-stop-a-server)
- [Send a command](#send-a-command)
- [Send and show chat](#send-and-show-chat)
- [Check users and send admin command for user](#check-users-and-send-admin-command-for-user)
- [Backup and restore](#backup-and-restore)

## Prepare (1) on Steam
This application is developed on the assumption that 7Days To Die Dedicated Server or 7Days To Die is installed.  

First, open the tool from the Stream library.  

![pre1-1](Images/SavannahManager2/pre1-1.png)  

Install “7Days To Die Dedicated Server”.
The installation method is the same as other titles on Steam so I will omit it.

![pre1-2](Images/SavannahManager2/pre1-2.png)  

After this preparation (1), we will explain based on "7Days To Die Dedicated Server" but this is only supported on 64-bit OS and cannot be used on 32-bit OS.  
For 32-bit OS, install "7Days To Die game version".  

![pre1-3](Images/SavannahManager2/pre1-3.png)  

## Prepare (2) on Savannah Manager
Next, set up Savannah Manager.

You can setup on "Initialize".
This appears on first launch.



You can set up same on "Tools → Settings".

## Start a server
Let's start a server immediately after the preparation is completed.
Click the "Play" button.

![launch1](Images/SavannahManager2/launch1.png)  

*If it is grayed out, please check the "Local Server Mode" is checked in the Telnet tab of the server tab in the right column.  
*If it is not checked, you cannot use the server start button.  

Wait for a while when the window frame turns orange and enters the standby state.  
If the characters appear on the console log screen in the middle, the startup is complete.  

![launch2](Images/SavannahManager2/launch2.png)  

*7dtd Telnet may be disconnected after startup for some reason, so click "Connect with Telnet" if it is disconnected.

## Connect to an other server
If you have been disconnected for some reason or other servers that are already running, you will need to reconnect.
In that case, click "Connect with Telnet".

![telnet1](Images/SavannahManager2/telnet1.png)  

On the other hand, you can use same button when you disconnect from Telnet.
While connected to Telnet, the button changes to "Disconnect from Telnet" and can be disconnected by clicking.

### Connect Local PC Server
When connecting to a local server (server on the same PC), you can connect by simply pressing the button above by turning on the local server mode.

### Connect Remote PC Server
When connecting to a server that is not a local server (a server on other PC), turn off the local server mode, enter the IP, port, password underneath, and press the above button.

![telnet2](Images/SavannahManager2/telnet2.png)  

## Stop a server
Click the Stop button to stop the server.

![stop](Images/SavannahManager2/stop.png)  

You can use it regardless of your own server.
Sends the "shutdown" command to the server and terminates the Telnet connection.

## Force stop a server
If the server becomes uncontrollable for some reason, you can kill the server.
Click the stop button when Telnet connection is not established, the “Force Quit Window” will open.

![fstop](Images/SavannahManager2/fstop.png)  

The problem server process should be displayed there, select and kill it.
It is the same as Task Manager.

## Send a command
You can execute commands from the text box below the middle console log.

![cmd1](Images/SavannahManager2/cmd1.png)  

Enter the command you want to execute here, and press Enter to send the command.
Japanese and multibytes text is also available.

## Send and show chat
You can check and send the chat in the box at the bottom left.

![chat1](Images/SavannahManager2/chat1.png)  

## Check users and send admin command for user
You can check and manage users in the box at the top left.

![user1](Images/SavannahManager2/user1.png)  

Select a user and right-click to open a context menu.
Click here to select the command you want to issue.

![user2](Images/SavannahManager2/user2.png)  

## Backup and restore
