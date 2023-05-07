## ⚠ Failed to execute command:
![image](https://user-images.githubusercontent.com/55811932/230456530-c08aa6fc-6d25-4322-8911-1d521c782a79.png)<br>
Due to the condition that the main functional part of this bot is the sending of a various text messages to a character, sometimes you may suddenly encounter the problem that your message starts with a word that is being reserved for a certain command. How to deal with it? - just add a spacebar before this word so it wouldn't be recognized as a command.<br>
###### [upd]: Commands will not be executed with replies now, only with direct calls like `@mention command` and `.prefix command`.
#### Solution:
Change `@bot help me` to `@bot  help me` or `@bot .help me`. (`help` is a command)


## [upd 14.04.2023] Memory consuming:
- At least 500mb of storage is required, due to the need to use a Puppeteer now.<br> (Linux dependencies are not included)
- RAM consuming is between 50-200mb (on Windows). May be bigger on linux.
