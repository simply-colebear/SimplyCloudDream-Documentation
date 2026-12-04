

---

file_name: gitConfigurationMobile
title: Notes on Configuration for git on Mobile Devices
author: [github.*simply-colebear*](https://github.com/simply-colebear)
created_date: 2026-08-20T01:10
version: 0.2
tags: #mobileNotes #setup  #git #iSH #openssh-client 

---


## Scratching tower: Thursday, August 20, 2026

- Document creation via Obsidian mobile device. 
- Set up and configured iSH on mobile device 
	- Documentation on installation and configuration process would help others as some have paid for in-app licenses for applications like [Git Client](https://apps.apple.com/us/app/git-client-working-copy/id896694807) for App Store. 
	- Read reviews. I wasn’t impressed with the quality and reviews but I could see someone who wants an easier experience using this service. $35 for a lifetime license. 
	
- iSH is a virtual Linux environment. Application runs on phone. 
	- is a virtual environment which requires client OS login credentials required before access to application. Also user could set up password protection before launch for more security. 
	- `apk update` 
		- Update packages
	- `apk add`
		- Install packages
	- `apk add git`
		- git commands
	- `apk add openssh-client`
		- open source ssh token creation service for git operations without passkey need to be used for each transaction. 
- Install Obsidian
	- Create “Temp” Vault
		- Will “Temp” folder later but for now we need folder location of Obsidian vault for git clone. 
- Confirm Obsidian folder location for mobile device. 
	- My Files
	- Find Obsidian **root** folder 
		- On my iPhone\Obsidian
	- Create New Folder (New Vault)
		- “Local-ObsidianRepo”

- Map folder in virtual environment to folder on client OS
	- Make new folder for Obsidian, git, and iOS to recognize. 
	- `mkdir documentation`
	- `mount -t ios . documentation`
		- File explorer window should appear 
		- Select “Local-ObsidianRepo”
- Generate Access Token(s)
	- Using same email address as GitHub account. 
	- `ssh-keygen -t ed25519-sk -C “[YOUR_EMAIL]@[ADDRESS].com”`
	- Press “Enter” key for default 
		- No password was needed for configuration as sufficient accessibility has been achieved through client OS. 
	- `cat C:\Users\[USERNANE]\.ssh\id_ed25519_sk.pub`
	-  Securely access GitHub.com on mobile device via browser requesting desktop site or securely send access token for GitHub configuration.  
	- Log into GitHub
		- Settings > SHH and GPG keys
		- Click the green “New SHH key” button
		- Name “Mobile Access Token”
		- Paste the exact copied output from the .pub file
	- SHH token has been successfully created and added to account. 
- Clone repo from GitHub utilizing ssh link
	- `git clone`
- Force Quit Obsidian and relaunch
- Folder structure should be included within vault named “Local-ObsidianVault”
	- Add files to repo via drag-and-drop or creating within the folder.
	- Since git has read and write access to repo folder. Directory of “Local-ObsidianVault” can be used as a standalone file organizer without the impacting the repo on cloud or other devices. 
	- Structure could look like the following:
		- Local-ObsidianVault
			- ClonedRepo(EaglesNest) 
			- Recipes
			- Shopping List
			- Budgets
	- this could be greater defined in an organization structure file but utilizing this structure would allow for encapsulated/finalized files to be published the repo while enabling Obsidian to still be used as a stand alone application for organizing local and/or temporary only files. 

## Reference/Bib
- https://forum.obsidian.md/t/mobile-sync-with-git-on-ios-for-free-using-ish/20861
- https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key
- https://forum.obsidian.md/t/how-to-change-ios-vault-location/46767/3
- https://docs.github.com/en/account-and-profile/reference/email-addresses-reference#your-noreply-email-address
- 

 