# ⚠ Failed to execute command:
![image](https://user-images.githubusercontent.com/55811932/230456530-c08aa6fc-6d25-4322-8911-1d521c782a79.png)<br>
Due to the condition that the main functional part of this bot is the sending of a various text messages to a character, sometimes you may suddenly encounter the problem that your message starts with a word that is being reserved for a certain command.
###### [upd]: Commands will not be executed with replies now, only with direct calls like `@mention command` and `.prefix command`.
#### Solution:
Change `@bot help me` to `@bot  help me` or `@bot .help me`. (`help` is a command) so it wouldn't be recognized as a command.<br>
This inconvenience will be fixed later.

# Restore the history from your browser:
In case you want to continue a *chat history* that you have started in your browser, or if you lost all your chats with the bot and want to restore some of these, you can use [`set history`](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/wiki/Commands#set-history-id---set-history-id-for-a-current-channel) command.<br>
Steps:
  1. Open a chat with a needed character:<br>
    ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/e17955ab-d000-409d-bd28-34f7e1cb223d)
  2. Go to the Saved Chats page and choose some chat:<br>
    ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/8427f1ac-23fe-4515-9844-98987dbef068)
    ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/b35df221-d869-431e-a652-cf0b9785a71a)
  4. Open it and look at the adress bar of your browser. You will see a link to the chat with a character and id of the *current history*, it will be right after `hist=...` part:<br>
    ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/822e1152-f502-4fe9-a5b3-68a4088200f1)
  5. Copy its value (after `=`) and open Discord.
  6. Call [`set history command`](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/wiki/Commands#set-history-id---set-history-id-for-a-current-channel) and specify the value as an argument:
    ![image](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/assets/55811932/7c978c07-7445-4b82-ad88-ee19513bedf7)
  7. That's it. Now all your subsequent messages will be sent to this chat.

## Memory consuming:
- At least 500mb of storage is required, due to the need to use a Puppeteer<br> (Linux dependencies are not included)
- RAM consuming is between **50-200mb** on Windows and **250-300mb** on Linux (WSL Ubuntu)