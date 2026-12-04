
---

file_name: inProgress_ObsidianCloudConfig
title: Obsidian Configuration for Mobile Device and PC usage
author: [github.*simply-colebear*](https://github.com/simply-colebear)
created_date: 2026-12-02T01:12
version: 0.1
tags: #configuartion #mobileDevice #versioncontrolsystem 

---


# Sections
1. Software
2. How to decide on a which mobile application to use to virtualize a Linux Shell
3. Create Repository for Documentation Needs
4. Initial Download of Repository on Device
5. Conclusion

---

# Mission Statement
Simply it is a dream for all individuals to have the knowledge and access to own their data on the cloud.  

# Overview

The purpose of this document is to provide individuals access to knowledge that will enable their own personal devices access to standard internet protocols. This utilization enables a version control management system that empowers individuals the freedom to see view archive edit history on any document, set read and write permissions for multiple users, and simply write notes and documentation. 

The strategy to adopt for the future is data rights protection.  Let's keep those recipes safe, or that short story that keep saying you are going to finish this spring. 

# 1. Software

This section will go over the details of the software used, how it was chosen, and then a rubric on how to pick a future application if any software becomes obsolete or a data privacy policy is updated to not meet our requirements for ownership. 

## How to choose a note taking application.

Any IDE editor can do. However, the choice can impactful especially as the author of the data is choosing the trust layer. 

Text editors like Obsidian, Word, and Google Docs are capable of hosting your files in the cloud. However this comes at a cost for the premium service to handle the troubleshooting of peer-to-peer file sharing. 

Application choice is important especially if your main priority is trusting that your data is truly yours.
Trusting that grandma's empanada recipe does not end up on another cooking website without your consent.

All in all, research the companies mission statement and active law suits is a great start. I recommend *Obsidian* for the following reasons:
- Free software used to create documents
- Community plugins to make any *vault* personal
- Availability on all major platforms including mobile, Windows, Linux, and macOS. 
- Folder directory structure that is common and easy for people to navigate. 
- Tagging system is searchable 
- Templates used for creating budgets, nutrition  tracking, daily list, etc. 
## 1a. Text Editor, Note Creation, Obsidian

 A personal knowledge base note taking application that operates on a word processing language known as Markdown.   
	https://en.wikipedia.org/wiki/Obsidian_(software)

Free software for both personal and commercial use
	- **Premium:** offered cloud services, commercial licenses, troubleshooting, etc...
### Features 
- Searchable document within application as *vaults* have built in file system within sub directories that maps to user's system
-  *Vaults* are encapsulated document projects.
- Multiple *vaults* can be owned by a single author.
- Ability to utilize embedded links to either internal or external sources
- Graphing tool that is an enable digital form of the [Zettlekasten](https://en.wikipedia.org/wiki/Zettelkasten) method. This provides users with a graphical representation of the file structure's linked documents
# 2. How to decide on a which mobile application to use to virtualize a Linux Shell

This section will go over the details of the application chosen that virualizes a Linux shell and rubric for how to pick a future application if the command line tool becomes obsolete or data privacy policy change. 

## How to decide on a application (Linux Shell) 
1. Ease of use and download.
	1. Apple devices have several protections in place to discourage developer tools unlike android devices. There are bypasses which open up common users to vulnerabilities. Therefore, we want to open a crack in the window not break the whole wall. The window being the file system in a virtual linux environment. 
		1. At this time I do not see a need of jail breaking, modding, or enabling dev tools on the devices as a necessity. 
2. Linux shell
	1. Any virtual Linux shell application will do.  Preferably an active open source project so a bug is discovered an issue ticket can be opened up and be fixed by a contributor. 
	2. Paid vs Unpaid
		1. These paid services do come with a connivence. However the purpose of this repo is make taking simple notes accessible and easy for others without asking for a $35 license fee(s) for a couple of scripts.  
	
Other weights may be discovered as documentation is written and defined. Command line interface applications are not the only the way to complete this process as paid applications that script these actions do exist. The price to pay for those when the user could simply pay for Obsidian Publish (official premium obsidian service) is worth the hassle as the troubleshooting is closer to the application home state.  Purpose of this repo is to enable taking notes accessible and easy for others without asking for a $35 license fee(s) for a couple of scripts.

Back in the day it used to be a pen and paper. It is simpler than companies make it out to be

***Application Checklist for a Linux Shell***
- [ ] Easily to download on the mobile device
- [ ] Linux shell used to execute commands on the operating system (mobile device)
- [ ] Active open source community 
- [ ] 

For apple devices:
	 **Recommendation: [iSH](https://ish.app/).****
	Github: https://github.com/ish-app/ish
For android devices: 
	**Recommendation**: https://www.zdnet.com/article/how-to-use-the-new-linux-terminal-on-android/
	If Linux terminal is enabled on android device then iSH is **not** needed for setup. 
	
## 2a. Configuration and Setup on Apple Device(s)

#### Launch App Store
- Download [iSH Shell](https://apps.apple.com/us/app/ish-shell/id1436902243)
- Download [Obsidian](https://apps.apple.com/us/app/obsidian-connected-notes/id1557175442)

#### Password Protect Before Launch (Optional):
If multiple people use the device. It would be responsible to lock the shell down with a separate password from the phone so sticky fingers looking for a game can not accidently move or delete directories. 
	This can be done with parental controls. An official guide to[ lock or hide an app on iPhone](https://support.apple.com/guide/iphone/lock-or-hide-an-app-iph00f208d05/ios) has been published by Apple technicians. 

#### Launch iSH for Initialization 
A virtual command line interface will be displayed with a message "Welcome to Alpine!"
	User will start in their home directory. If user logged in is considered "root" or administrator user. Then directory will be "/root". This can be confirmed when the *pwd* command is executed.

Utilize the [Command line Reference Guide](https://www.geeksforgeeks.org/linux-unix/linux-commands-cheat-sheet/) and the following steps to update the environment, install packages, create new directories, and then mapping created directories to file structure on the device. 
	*The following commands need to be enter as shown in the code snippets. The command-line-interface (CLI) has case sensitive input. The following code can be copied and paste for ease of use. Then once pasted press **Enter-key** to execute command*

**Update Environment**
	This is the same as installing an update on your Mac, iPhone, iPad, etc...
```
apk update
```

**Install necessary software ([git](https://www.man7.org/linux/man-pages/man1/git.1.html), [openssh-client](https://www.openssh.org/manual.html))**
```
apk add git
```
```
apk add openssh-client
```


**Create documentation directory in the [/mnt](https://tldp.org/LDP/Linux-Filesystem-Hierarchy/html/mnt.html) folder.**
	The choice to create the virtual directory for our documentation needs in the /mnt directory is for a number of reasons. One, to follow standards set by Linux for mounting file systems. Two, its organizes the file structure so it is easier to navigate. Three, enables effective troubleshooting by enabling the community involvement on similar issues.

**Make new directory, navigate to created directory**
```
mkdir /mnt/documentation | cd /mnt/documentation
```
*The "|" or pipe operator is used in the above code snippet. It enables both items to run but in a sequence from left to right as the interrupter understands when the pipe operator is used in the CLI. The leftmost command executes first then pipes its output to the right. The above command could also be run as two separate commands. However the make directory command must come first as a user cannot move, create, or edit a resource that does not exist yet.*

#### Launch Obsidian
Create Vault 
	Vault location: Device Storage
Vault was successfully created. 

Vault name can be unique but differ from your other devices. For example:
	Laptop: Laptop_ObsidianVault
	IPhone: Phone_ObsidianVault
	IPad: IPad_ObsidianVault
Utilizing a naming convention is good organization practice. For the rest of the walkthrough the steps will be using "Phone-ObsidianVault" as the vault name.

#### Launch Files
Need to confirm and the Obsidian Vault folder location for IPhone, IPad, etc...
Find Obsidian folder in ***Files*** application
Confirm directory "Phone-ObsidianVault" exist in Obsidian folder.

#### Launch iSH to complete directory mapping
**Navigate to previously created directory**
```
cd /mnt/documentation
```


**Map virtual directory to IOS folder structure**
```
mount -t ios documentation
```

- File explore window will popup
- *Select* "Phone-ObsidianVault"

#### Generate Public SSH Key
This step is to ensure only privileged individuals can access your files. Github configuration steps will need to be completed before token can be generated. 

- Have a GitHub account. Use the same email as the one assoicated to your GitHub account.

```
ssh-keygen -t ed25519-sk -C "[YOUR_EMAIL]@[ADDRESS].com"
```

Any additional prompts from ssh-keygen program. User should press **Enter-key** to bypass prompt or accept defaults.

Public key is needed to be shared and referenced in your GitHub account for git activities. 
Execute the following command and temporaliy copy the output. 
```
cat /root/.ssh/id_ed25519.pub
```
**Example output to copy:**
```
ssh-ed25519 AAAAAAAAAAAAAAAAAAAAAAAA12333 [YOUR_EMAIL]@[ADDRESS].com
```


#### Create Access SSH Key for git Actvities
**Either:**
- Access [GitHub](https://github.com/) via *Safari* or additional browser on mobile device. 
- Securely send public access token to an additional device via secure email protocol or local FTP server. 

**The following steps go over the details of creating an access token:**
- Access & Login to [GitHub](https://github.com/) via *Safari* or additional browser on mobile device. 
	- Request desktop site
- From profile banner drop down then navigate to:
	- *Settings > SSH  and GRG keys*
- **Click** the green "New SSH key" button
	Title: "Mobile Access Token"
	Key Type: Authentication Key
	Key: "ssh-ed25519 AAAAAAAAAAAAAAAAAAAAAAAA12333 [YOUR_EMAIL]@[ADDRESS].com"
- **Click** the green "Add SSH key" button
If successful the page will reload. User should see new confirmed key under the section header *Authentication keys*

### 3. Create Repository for Documentation Needs
A repository can help organize your documents. Let's say the author is writing a research paper. It would be best to keep the research separate and organized away from a grocery list you have been updating throughout the week. It is good practice. 

From logged in GitHub home page. On the right side of the screen
Hamburger Menu > All Repositories > New Repository
	Configuration:
		**Visibility: Private**

Once selections and name decided. **Click** green Create repository button

User will be redirected to repository home page. 

### 4. Initial Download of Repository on Device
The same steps will be followed for all initial downloads of the repository on each additional device:
**Click** green Code dropdown:
	Under Clone section
		Switch tab to SSH and copy the link generated. 
		git@github.com:simply-colebear/DocumentationExample.git
#### Mobile Device
Launch Linux shell application. 
**Navigate to previously created directory**
```
cd /mnt/documentation
```
 **Download the repository**
 Utilizing the copied linked from GitHub Clone Section
 ```
 git clone git@github.com:simply-colebear/DocumentationExample.git
 ``` 

Official GitHub cloning a repository [article](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) for reference

Trust certificate should enable author to clone repository. User may need to enter "Y" to confirm the trust certificate in the command-line-interface.

After successful download. Message will appear "Resolving deltas: 100%, done."

At this point. Fully close Obsidian by swiping up on it from multitasker. Relaunch Obsidian. Repository of research notes or recipes easily downloaded onto your device. 
### 5. Conclusion

Congrats you have securely mapped a mounted folder on your mobile device to GitHub. Any files placed within the mounted "Phone-ObsidianVault/DocumentationExample" can be reviewed, added, removed before you push updates about your book, task board, or documentation. Any files that exist in "Phone-ObsidianVault" will persist and exist only locally. Therefore a choice can be made of when to publish or upload documents into GitHub repository. 

Example file structure are [discussed and evaluated](https://markdowneditoronline.com/blog/obsidian-folder-structure) by the community. [[Reference Sheets]] can also be used by the community to help with FAQ. Feel free to suggest work or report bugs! 

Happy writing. At this point in time any new files, data, or additional user settings set in obsidian will be uploaded to Github. These are capable of being retrieved on any device that is also set up similarly following these steps. Files are also capable of being accessed via the browser directly on GitHub for download, for reading, and limited edit access. Therefore, your recipe book is with you wherever you go. Simply yours. 



