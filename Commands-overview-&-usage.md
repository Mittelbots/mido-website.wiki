# **All commands you can use with the bot**
> Note that you may not be able to use some commands because of permissions set.

### 📌 !todo [@mention]
> This is the main command of the bot. Type the command and the bot will send you a message with all further informations

> You can add one mention to see others todo tasks

![!todo command](https://github.com/Mittelbots/mido-website/blob/deb7388c8ce8b3184cc27d52ff75f3e53de83c9b/git_docs/img/todo_example.png)
***
## Slashcommands

### 📌 /archive [isGuild]
> View your personal or the guild archive. The archive is a place for all deleted tasks.

![archive user command](https://github.com/Mittelbots/mido-website/blob/deb7388c8ce8b3184cc27d52ff75f3e53de83c9b/git_docs/img/archive_user_example.png)

**Options**
> [isGuild] -> `String` : `Required`

> > `True`: See the guild archive

> > `False`: See your own personal archive

![archive command options](https://github.com/Mittelbots/mido-website/blob/e212a31cd5a8fabbc4e64f7a90abadb566f727cf/git_docs/img/archive_options_example.png)

***

### 📌 /ping 
> If you have problems with the bot, you may check the ping before spamming the support chat.

![Ping command](https://github.com/Mittelbots/mido-website/blob/deb7388c8ce8b3184cc27d52ff75f3e53de83c9b/git_docs/img/ping_example.png)

***

### 📌 /resetcount
> If you have problems with the bot and buttons don't work as usual try this command and may fix it by yourself.

![Ping command](https://github.com/Mittelbots/mido-website/blob/deb7388c8ce8b3184cc27d52ff75f3e53de83c9b/git_docs/img/ping_example.png)

***

### 📌 /resetcount
> If you have problems with the bot and buttons don't work as usual try this command and may fix it by yourself.

***

## ⚙️ Settings
>! This is only accessable with administration permissions inside your guild.

***

### ⚙️ changelang `String` : `Required`
> Change your preffered language for your current guild.

***

### ⚙️ setlogchannel `Channel` : `Required`
> You want to see what your team are doing? Set up the built-in Log and get a message when a task gets created, delted or updated.

***

### ⚙️ removelogchannel
> You choose the wrong channel or dont want the logs anymore? There you go!

***

### ⚙️ permissions `Options` : `Required`
> The most important thing you have to do before letting your team transform their thoughts into mido tasks.

**Options**
> [role] -> `Role` : `Required`

> [viewtask] -> `Boolean` : `Required`

> [addtask] -> `Boolean` : `Required`

> [addproject] -> `Boolean` : `Required`

> [deleteproject] -> `Boolean` : `Required`

> [viewguildarchiv] -> `Boolean` : `Required`

> [editguildarchiv] -> `Boolean` : `Required`