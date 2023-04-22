1. Download [Last Release](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/releases/latest)
2. Create a new Discord application with a bot (you can easily find guide on the internet, so I won't focus on this part here).
    - **All** `Privileged Gateway Intents` are required
    - Required permissions:
    
      ![image](https://user-images.githubusercontent.com/55811932/233805332-f08ebd05-dd23-4524-ac2a-7bc683b3f613.png)<br>
    - `Manage Channels` permission is required only for `private` command. You can don't give it to the bot if you feel unsafe with it, but `private` won't work.

3. Get your bot token and place it in `Config.json` file.
4. Create [CharacterAI](https://beta.character.ai/) account if you don't have one.
5. Sign in, open DevTools (<Ctrl+Shift+J> in Chrome), find "Network" page and go to the "Fetch/XHR" section.

    ![image](https://user-images.githubusercontent.com/55811932/212528975-9a162993-9c70-4e18-aab1-68a9df09f69e.png)

6. Reload the page (DevTools should remain open).
7. Now you should see a list of requests. Locate "auth0/" and open it's Response/Preview page.

    ![image](https://user-images.githubusercontent.com/55811932/208904061-f2628020-3e77-4f01-865b-809a8234c70b.png)

8. That's your accout auth token.

   ![image](https://user-images.githubusercontent.com/55811932/208904455-8331a2d5-5160-448e-9464-77fb62d410b7.png)

9. Copy it's value and place in `char_ai_user_token` field in `Config.json` file.
10. Launch the bot:
  - **Windows:**
    - Simply run **CharacterAI_Discord_Bot.exe**
  - **Linux:**
    - Install [dependencies](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md#chrome-headless-doesnt-launch-on-unix) (for Debian-like distros: `sudo apt install libgtk-3-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2`)
    - Execute `chmod 777 ./CharacterAI_Discord_Bot`
    - Run `./CharacterAI_Discord_Bot`
  - **WSL (Windows Subsystem for Linux):**
    - See [How to Install Ubuntu on WSL2 on Windows](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview)
    - In Windows, unzip bot archive in any convenient directory. I'll use C:\ root directory for axample.
    - Go to Ubuntu. Execute `sudo apt update && sudo apt upgrade && sudo apt install libgtk-3-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2`.
    - Move to the bot directory: `cd /mnt/c/cAI-Discord-Linux-x64` - `/mnt/c/` stands for C volume as a mounted drive.
    - Execute `chmod 777 ./CharacterAI_Discord_Bot`
    - Run `./CharacterAI_Discord_Bot`
11. Set character:
  - **With an embedded search:**
    - Run command `find <query>` and select a character
   
    ![image](https://user-images.githubusercontent.com/55811932/212528681-95b70fc8-9d42-4103-b5ba-444348595d42.png)

  - **With a browser:**
    - Open a chat with a character you want to add on your server.
    - In adress bar locate and copy character's id (it's right after '/chat?char=...').
   
    ![image](https://user-images.githubusercontent.com/55811932/208032897-71a459f4-4db3-47b0-a042-d772a3f0c01b.png)
   
    - Run bot command `set <id>`
   
    ![chrome_2fdXOMDEcS](https://user-images.githubusercontent.com/55811932/211129208-8cb7cc80-d1cd-4c04-a0f1-e146345972cc.gif)

**12. Enjoy converstaion!**<br>
0. Please, read [Important Notes](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/wiki/Important-notes) and [Additional configuration](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/wiki/Additional-configuration) to avoid some silly questions.
