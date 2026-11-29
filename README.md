# Ravenfield Chat Reborn

Say you're playing as Miller and you get ten kills in one life. The last bot you dropped might type “ok Miller ten is plenty.” Later, the bot you kept sending back to spawn ends your run. Now *they* have something to say.

If you liked the old Chat Feed Enhanced, this is that little corner of the screen with a memory. Chat Reborn gives offline Ravenfield the sound of an English CoD lobby. The names come from your scoreboard. One squadmate can give you credit for a triple, another can chime in, and a quiet bot might sit through the whole argument.

## Where the chatter comes from

The mutator listens for kills, squad orders, captures and vehicle losses. It keeps a short history of who fought whom and which exchanges actually happened. A squad can call out a tank near a flag. A bot that lost twice to the same opponent can take a shutdown personally. In Point Match, taking back the flag lead can get a bigger reaction than an ordinary capture.

Bots have their own voices and cooldowns. Conversations stop after one reply, and big matches limit how many bots speak. Everything runs offline. For the rowdier lobby, try **Medium toxicity** with **Lobby Banter**, **Bot-to-Bot Replies** and **Profanity** enabled. Toxicity and profanity are off by default.

## Play on Ravenfield EA39

1. [Download ChatReborn.rfc](https://github.com/GavrilaM/ravenfield-bot-communication-mod/raw/refs/heads/main/ChatReborn.rfc) and place it in `ravenfield_Data/Mods/Chat Reborn/` inside your game folder. Create the folder if needed.
2. Start Ravenfield and enable **Ravenfield Chat Reborn** under **Instant Action > Mutators**.
3. Deploy and watch the feed on the left. Press **K** to hide or show it.

## What's next

Today the chat reacts to the battle. The goal is for it to shape the battle too. When a squad calls a flank, it should take the long way around. When a teammate asks for help with a tank, someone should answer and go after it.
