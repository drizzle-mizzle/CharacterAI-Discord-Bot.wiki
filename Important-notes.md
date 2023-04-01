## Channels:
When you use `find` or `set` command, or if you use auto-setup feature, bot finds or creates new chat with a character and sets it as default one. Henceforth, it's used in every channel by default whenever you call bot in it for the first time. The only exceptions are DMs and private channels created by executing `private` command, these do always create a brand new chat with a character.
If you want a separate history for some of your public channels, you can simply use `reset` command, and it will drop chat history only in current channel, creating a new one.

## upd 31.03.2023:
At least 500mb of storage is required, due to the need to use a Puppeteer now.<br>
RAM consuming still seems to stay under 50-60mb.