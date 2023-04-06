## Channels:
When you use `find` or `set` command, or if you use auto-setup feature, bot finds or creates new chat with a character **and sets it as default one**. Henceforth, this chat history will be used in every other channel by default whenever you call bot in it for the first time.<br>
The only exceptions are **DMs** and **private channels** created by executing `private` command, these do always create a brand new chat with a character.<br>
If you want to create a separate chat history for some channel, simply use `reset` command, and it will drop chat history **only in current channel**, creating a new one.

## ⚠ Failed to execute command:
![image](https://user-images.githubusercontent.com/55811932/230456530-c08aa6fc-6d25-4322-8911-1d521c782a79.png)<br>
Due to the condition that the main functional part of this bot is the sending of a various text messages to a character, sometimes you may suddenly encounter the problem that your message starts with a word that is being reserved for a certain command. How to deal with it? - just add a spacebar before this word so it wouldn't be recognized as a command.

## [upd 31.03.2023] Memory consuming:
At least 500mb of storage is required, due to the need to use a Puppeteer now.<br>
RAM consuming still seems to stay under 50-60mb.
