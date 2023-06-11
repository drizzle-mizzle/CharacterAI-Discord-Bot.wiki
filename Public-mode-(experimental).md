#### If you want to host this bot publicly and let the other users to add it on their own servers, you will have to enable the `public_mode` in your Config file.
What it does? For now, it simply:
1. Disables all global commands, like `set character` or `reboot`;
2. With the `hoster_discord_id` specified with your Discord account ID, it allows you execute all these commands on **your own** server, or on the other server if you have a bot role there;
3. Changes list of commands in `help`