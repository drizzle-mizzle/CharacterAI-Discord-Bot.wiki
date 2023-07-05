# Foreword
Even though this guide is so clear-n-easy that even my grandma wound not have any problems with that, you still need to have at least some basic PC-user skills. Don't expect me to help you with things like creating the Discord Bot itself or solving the problems with your operating system, this is a Google's job.

---

#### 1. Go to the [Last Release](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/releases/latest) page and download the version for your OS.
  - ![image](https://user-images.githubusercontent.com/55811932/236683375-21c5def7-b1ee-45ec-82be-da8ba38a170d.png)

#### 2. Create a new Discord application (you can easily find the guides on the internet, so I won't focus on this part here).
  - **Enable `SERVER MEMBERS INTENT` and `MESSAGE CONTENT INTENT`:**
    
    ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/b055f210-4c33-4cb5-92db-8e6399458c45)

  - Required bot permissions:
    
    ![image](https://user-images.githubusercontent.com/55811932/233805332-f08ebd05-dd23-4524-ac2a-7bc683b3f613.png)

    - `Manage Roles` permission is required so bot could create a role from the config file. See [Additional-configuration](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/wiki/Additional-configuration).
    - `Manage Channels` permission is required only for the `private` command to work. You may not give it to the bot if you feel unsafe with it, but `private` won't work.

#### 3. Get your bot token and place it in the `Config.json` file.
#### 4. Create [CharacterAI](https://beta.character.ai/) account if you don't have one.
#### 5. Sign in, open DevTools (`<Ctrl+Shift+J>` in Chrome), find the `Network` page and go to the `Fetch/XHR` section.

  - ![image](https://user-images.githubusercontent.com/55811932/212528975-9a162993-9c70-4e18-aab1-68a9df09f69e.png)

#### 6. Refresh the page (DevTools should remain open).
#### 7. Now you should see a list of requests. Locate `auth0/` and open its `Response` or `Preview` page (these are the same thing).

  - ![image](https://user-images.githubusercontent.com/55811932/208904061-f2628020-3e77-4f01-865b-809a8234c70b.png)

#### 8. That's your accout auth token **(don't mix it up with the one in `Payload` page!!! You need the one that starts with a `key:`)**

  - ![image](https://user-images.githubusercontent.com/55811932/208904455-8331a2d5-5160-448e-9464-77fb62d410b7.png)

#### 9. Copy its value and place in the `char_ai_user_token` field in the `Config.json` file.

  - ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/2f854b0d-e684-44f7-aa33-c3834a376431)

#### 10. Launch the bot:
  - ##### **Windows:**
    - Simply run **CharacterAI_Discord_Bot.exe** (you can launch it from the terminal too)
  - ##### **Linux:**
    - Install [dependencies](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md#chrome-headless-doesnt-launch-on-unix) (for Debian-like distros: `sudo apt install libgtk-3-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2`);
    - `cd` to the project folder;
    - Execute `chmod 777 ./CharacterAI_Discord_Bot`;
    - Run it with `./CharacterAI_Discord_Bot`
  - ##### **WSL (Windows Subsystem for Linux) for those who have problems launching it on Windows and have zero Linux experience:**
    - See [How to Install Ubuntu on WSL2 on Windows](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview);
    - In Windows, unzip bot archive in any convenient directory. I'll use `C:\` root directory for axample;
    - Open wsl Ubuntu. Execute `sudo apt update && sudo apt upgrade && sudo apt install libgtk-3-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2`;
    - Move to the bot directory: `cd /mnt/c/cAI-Discord-Linux-x64` - `/mnt/c/` stands for the **C volume** as a mounted drive and `cAI-Discord-Linux-x64` - for the folder that contains all the bot files;
    - Execute `chmod 777 ./CharacterAI_Discord_Bot`;
    - Run it with `./CharacterAI_Discord_Bot`
#### 11. Set the character:
  - ##### **With an embedded search:**
    - Run command `#find <query>` and select a character

      ![image](https://user-images.githubusercontent.com/55811932/212528681-95b70fc8-9d42-4103-b5ba-444348595d42.png)

  - ##### **With a browser:**
    - Open a chat with a character you want to add on your server;
    - In adress bar locate and copy character's id (it's right after '/chat?char=...');
    - ![image](https://user-images.githubusercontent.com/55811932/208032897-71a459f4-4db3-47b0-a042-d772a3f0c01b.png)
    - Run the bot command `set <id>`

      ![chrome_2fdXOMDEcS](https://user-images.githubusercontent.com/55811932/211129208-8cb7cc80-d1cd-4c04-a0f1-e146345972cc.gif)

#### 12. **Enjoy converstaion!**<br>
- **And please, read the [Important-Notes-and-Additional-Guides](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/wiki/Important-Notes-and-Additional-Guides) and [Additional-configuration](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/wiki/Additional-configuration) pages to avoid silly questions.**
