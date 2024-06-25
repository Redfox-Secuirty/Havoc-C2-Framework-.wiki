Havoc C2 has quickly become one of many peoples’ favorite open-source C2s. Its features offer everything you need to complete a pen test or red team engagement. It is a modern and malicious post-exploitation framework written and maintained by [C5 Spider](https://x.com/c5pider?s=21&t=YvhNECXQCiCv5OG5i7ULdg) If you are not familiar with the C2 framework, [click here](https://redfoxsec.com/blog/introduction-to-c2-frameworks/).

TL;DR: Now that you have a basic understanding of C2 frameworks, I will demonstrate how to deploy and experiment with Havoc C2 on a Kali machine in this blog.

# **Setup and Installation**
 
First, Let’s update our Kali machine.  

`sudo apt-get update && apt-get upgrade` 

With our Kali Linux updated, we can proceed with installing Havoc C2. 

## **Setting up Havoc C2**
 
First of all, we need to set up dependencies. 

`sudo apt install -y git build-essential apt-utils cmake libfontconfig1 libglu1-mesa-dev libgtest-dev libspdlog-dev libboost-all-dev libncurses5-dev libgdbm-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev libbz2-dev mesa-common-dev qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libqt5websockets5 libqt5websockets5-dev qtdeclarative5-dev golang-go qtbase5-dev libqt5websockets5-dev python3-dev libboost-all-dev mingw-w64 nasm ` 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/9883f985-809c-4194-ba9f-dcdd6bffc18a)

`Figure 1: Installing dependencies`

After successfully installing dependencies, copy the Havoc C2 GitHub [repository](https://github.com/HavocFramework/Havoc)into our Kali machine. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/b5fc8c66-2701-43e7-b020-86e66e355013)

`Figure 2: Cloning Repository`

After cloning Havoc, we must change the current directory to the cloned repository. 

`cd Havoc` 

Now we need to set up the bookworm repo for Python 3.10 (For that change to the root user) 

`echo 'deb http://ftp.de.debian.org/debian bookworm main'>> /etc/apt/sources.list sudo apt update sudo apt install python3-dev python3.10-dev libpython3.10 libpython3.10-dev python3.10 `

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/6fcfd8e1-58f6-4170-afcf-c70ae235101c)

`Figure 3: Setting up bookworm` 

After installing the dependencies, we can set up the Team Server and Client. 

## **Building the Teamserver**

`cd teamserver`  

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/0d5a3b30-e2de-487a-b1de-99f312372173)

`Figure 4: Team Server` 

Run the following command. 

`./install.sh `

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/28e135b6-eb5c-4b87-b4d9-a3bb0a79af17)

`Figure 5: Install.sh`

### **Installing Additional Go Dependencies**

`go mod download golang.org/x/sys`
`go mod download github.com/ugorji/go `
`cd ..`  

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/e29756b2-fe95-4b9a-b7d8-2c3f5a0c25f4)

`Figure 6: Installing Go dependencies`

## **Build and Run**

`make ts-build #make sure you are in havoc root directory before running the command` 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/5584f5b1-1c79-4237-b58f-dd3944ec67a9)

`Figure 7: Running Team Server` 

We have successfully compiled our Team Server.  

## **Building Client Binary**
 
Open a new terminal (ctrl+shift+T). 

`cd Havoc` 

Run the following command from the Havoc root directory. 

`cd make client-build` 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/9dbb12c7-0ca5-4e7b-a9df-33c1f4462199)

`Figure 8: Building client`

Run the Client. 

`./havoc client` 

After running the command, the Teamserver prompt should appear. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/5e1a9924-6ac1-4c07-8283-26529477a206)

`Figure 9: Teamserver prompt` 

> * The NAME field can be any name as per your choice. 

> * In the fields, Host and Port should contain the Teamserver host address/domain and port. 

> * The default port is 40056 

> * Try the default username Neo and password1234 

Note: We can also create our profile by editing the havoc.yaotl file.  

`sudo nano havoc/profiles/havoc.yaotl`

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/ac00af41-35bc-4134-9986-9784b9d05211)

`Figure 10: Profile Configuration`

Here for the host, I am using my ip config (eth0). Now, let’s Connect to the Team Server with the default credentials. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/6e913768-3420-4d32-9a21-992eb9d76737)

`Figure 11: Connecting to Teamserver` 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/7683d24c-bf26-4ba3-900c-b252a1b896ca)

`Figure 12: Team Server default window`

And we’re in! Now we should have our Havoc C2 up and running. The interface is clean and awesome. The above shows five options: Home, View, Attack, Scripts, and Help. On the right-hand side, we will see the event viewer tap, where we will see all the activity done by us. Make sure you type your HOST IP and USER and PASSWORD right. If not, you will see the logs in your Team server terminal, like ‘unable to authenticate the user’. 

## **Creating a Listener**
 
Before creating a payload, we have to generate a listener to hear a call back from our payload when it reaches back to us. You can name the listener and add the host. Click “View” then click on “Listeners” to set up our listener. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/fce8bbd5-d5cb-406a-bb8e-c46b2f2773e2)

`Figure 13: Creating a listener`

At the bottom of the screen, click “Add.”  

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/68475427-2492-40ee-a7b2-67f36826326c)

`Figure 14: Click “Add” to create a listener`

In the listener menu, select one name for your listener and click “Save”. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/283f6af0-4326-4be7-a10f-3910cc2beba6)

`Figure 15: Configuring a listener`

For this blog, I am giving my listener’s name, Demon. 

## **Generating Payload**
 
When we go to the Attack menu, we can see the payload option; once we click on it, we will have a popup window to set the details to generate the payload.

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/dd6e7a50-4884-47fc-8a26-ac59870e0ae7)

`Figure 16: Setting up payload` 

After the generation of the payload, Havoc will ask for the path where we need to save our payload. Select the path and save the payload to our Kali machine. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/4e42f862-82b9-4c0f-a4fc-fab39990074d)

`Figure 17: Payload saved successfully`

We can now set up our Python web server. 

## **Transferring Payload** 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/184e80a2-adff-4abb-9b41-6eec6e9131c9)

`Figure 18: Transferring payload`

When we go to our Windows 10 VM, we can access the web server and see our binary.  

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/e18a0768-4eb8-4b71-923c-40c7c36d4851)

`Figure 19: Downloading payload`

Note: Windows Defender detected Havoc’s payload. I tried some encryption techniques, but they didn’t work. Therefore, I turned off Windows Defender for this blog. When we click on the binary, we see a beacon returning to our Havoc C2. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/2b6875d3-a46b-48ce-96f8-60e61fbeb105)

`Figure 20: Beacon`

Just right-click on the beacon, and we can see an “interact” tab, Click on it, and it opens up a window with all the C2 commands. We can run shell commands directly on the target with the help of Havoc. 

`>>> shell [command]` 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/d3ab5001-6239-4493-b1b4-8540a4891043)

`Figure 21: Running the “ipconfig” command`

Next, let’s run another command. 

`Checkin` 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/9c412211-5fae-49fa-8a4f-8e8ee4213cb0)

`Figure 22: Checkin`

As we can see, it gives more details about the system, process, host info, etc., that was running in. We can even take a screenshot of the target machine. To do that, type the following command. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/9aa0cbd5-5956-4247-9f2e-265d767353cc)

`Figure 23: screenshot`

To view the screenshot, click the view tab at the top and select the loot tab. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/2842fdc5-2d43-4dff-afda-cf9f137e1e4a)

`Figure 24: Loot menu`

The screenshot will look like this. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/3466a229-3d63-43c9-88fb-233705c72ae5)

`Figure 25: screenshot`

You can also view the screenshot on our Kali machine. 

`cd /home/kali/Havoc/Havoc/data/loot/2023.07.23._09:27:25/agents/2bc8eb12/Screenshots`

Note: The screenshot directory may vary for me. This was my directory.

The screenshots are saved in .png format to view the image. You can use whatever tool you want. 

`feh image_name` 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/fce314ee-00a0-4c9e-99f8-4e78b612869e)

`Figure 26: Viewing a screenshot from the Kali terminal` 

Next, we can run the SharpUp tool. SharpUp is a great script that checks for privilege escalation vectors in Windows. We can git clone the Ghostpack precompiled binaries. Next, we can run the SharpUp.exe file. 

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/d9f93e55-8d49-483e-bf01-6ee3d63df21a)

`Figure 27: Running SharpUp`

In this case, my Windows machine is not vulnerable to any of these checks. Next, type the help command. 

`>>> help`

![image](https://github.com/Redfox-Secuirty/Havoc-C2-Framework-/assets/173128884/c68891c9-8345-41c2-b0ce-dceb6349744e)

`Figure 28: Help command` 

As a practice, try out a few of these commands to see the capabilities of the Havoc C2 framework.

[Redfox Security ](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you want to improve your organization’s security posture, [contact us ](https://redfoxsec.com/contact-us-2/)  today to discuss your security testing needs. Our team of security professionals can help you [ identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them.](https://redfoxsec.com/services/).

“Join us on our journey of growth and development by signing up for our comprehensive [Courses](https://academy.redfoxsec.com/)