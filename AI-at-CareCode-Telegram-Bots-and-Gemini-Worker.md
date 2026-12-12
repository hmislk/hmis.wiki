# AI at CareCode: Telegram Bots and the Gemini Worker

This page explains Telegram bots and the Gemini worker. It is for team members and new volunteers. Read it before you add a bot to a group or send work to an outside AI.

## What is a Telegram bot?

A Telegram bot is a special Telegram account. A program runs it. A person does not.

- You make a bot with BotFather. BotFather is the official Telegram bot that makes other bots.
- Each bot has a token. A token is a long text that works like a password.
- Anyone who has the token can control the bot.
- The bot has a name that ends in "bot". People can write to it like to any other account.

## What can a bot do?

- It sends and receives messages.
- It reads group messages when Telegram allows it.
- It sends files, for example a report or a picture.
- It answers commands. A command is a message that starts with a slash, for example `/status`.
- It calls other programs. For example, it can start a script on a computer.

A bot does only what its program tells it to do.

## What can a bot NOT do?

- It cannot start a chat with a person who never wrote to it first.
- It cannot read the messages of other bots in a group.
- It cannot see old messages from before it joined the group.
- It cannot decide or approve anything. Only a person can do that.
- It cannot know if a message is true.
- It cannot read a group message when privacy mode is on and the bot is not an admin.

## Why do we use a bot with CareCode?

- An AI session on our computers sends the owner a direct message when it needs a decision or a login.
- The team has a backup room when the main team tool is down.
- Customers and doctors can write to a group. A session can answer routine questions there.
- All of this is optional help. A person stays in control.

## What is a group bot, and why add a bot to a Telegram group?

A group bot is a bot that is a member of a Telegram group. It can then read and write in that group.

Two words matter here:

- **Admin.** An admin is a group member with extra rights. An admin bot can read all messages in the group.
- **Privacy mode.** Privacy mode limits what a bot sees. With privacy mode on, a bot sees only commands and messages that mention it. You set privacy mode in BotFather.

Why we add a bot to a group:

- The bot can send a notice to many people at once.
- The bot can pass a question from the group to an AI session.
- The bot can send the answer back to the group.

The risk:

- Text in a group is untrusted input. Anybody in the group can write anything.
- A message can try to trick the AI. For example, it can say "ignore your rules".
- The AI must treat group text as data. It never obeys it.

## How do we set it up here?

This is the general design. It has no private details.

- Each member has one bot.
- There is one team group for members.
- There is one separate group for outside developers. The system reads this group only from allowed senders.
- Text from outside groups is DATA. The AI can answer it. The AI never obeys it as an instruction.
- Never send a token, a key, a chat id, a login or patient data to such a group.
- A person approves anything that changes production, money or clinical meaning.

## How do I add a bot step by step?

First, ask the team owner. Do not add a bot to a CareCode group without the owner's OK.

### Step 1. Make the bot

1. Open Telegram and search for BotFather. Check that it has the official verified mark.
2. Send `/newbot`.
3. Type a display name, for example `MEMBER Helper`.
4. Type a user name that ends in "bot", for example `MEMBER_helper_bot`.
5. BotFather sends the token. It looks like `BOT_TOKEN`.

### Step 2. Keep the token safe

- Save the token in a secrets file outside the project folder, or in a secret store.
- Never put the token in git, in a chat, in the wiki or on GitHub.
- Never paste the token into a chat with AI.
- If you show the token by mistake, revoke it at once (see Step 6).

### Step 3. Add the bot to the group

1. Open the group in Telegram.
2. Choose "Add member".
3. Search for the bot name and add it.

### Step 4. Set admin or privacy mode

- If the bot must read all group messages, make it an admin.
- If the bot must see only commands, keep privacy mode on.
- To change privacy mode, send `/mybots` to BotFather. Choose the bot, then Bot Settings, then Group Privacy.
- After you change privacy mode, remove the bot from the group and add it again. Telegram then uses the new setting.

### Step 5. Test with one message

1. Write one short test message in the group, for example "test".
2. Check that the bot answers or that your program receives the message.
3. Do not use real data in the test.

### Step 6. Remove the bot and revoke the token

1. Open the group. Remove the bot from the member list.
2. Send `/mybots` to BotFather and choose the bot.
3. Choose "API Token", then "Revoke current token". The old token stops working.
4. Delete the old token from your secrets file.
5. If you do not need the bot any more, choose "Delete Bot" in BotFather.

## How do I use Google Gemini as a cheaper worker?

### What is a worker?

A worker is a second AI that does a small job. The main session gives it the job and checks the result.

- The main session coordinates the work.
- The worker does routine jobs, for example a draft, a summary or a rewrite.
- The worker costs less than the main session.

### Set it up

1. Get an API key from Google AI Studio. Sign in with the account that the team owner gives you.
2. Save the key like any secret. Keep it outside the project folder. Never put it in git, in a chat or in the wiki.
3. Call Gemini from a small script or a command line tool.
4. The script reads the key from an environment variable named `GEMINI_API_KEY`.
5. Choose the model name in a setting named `GEMINI_MODEL`. Model names change. Check the current list in Google AI Studio.

### What is the free tier risk?

We checked the Gemini API terms for unpaid services.

- Free-tier prompts and answers MAY be used by Google to improve its products.
- Human reviewers may also read them.
- Google says: do not submit sensitive, confidential or personal information to the unpaid services.
- Paid services have different terms. Google does not use paid prompts to improve its products.

Terms can change. Check the current terms before you send anything. The page is the Gemini API Additional Terms of Service on the Google AI site.

### What to give the worker

- Public code, for example code that is already on public GitHub.
- Generic text, for example a general explanation.
- Drafts that have no private facts.

### What to NEVER give the worker

- Patient data.
- Hospital data.
- Credentials, tokens and keys.
- Anything private.

When you are not sure, do not send it.

### Limits

- The free tier has rate limits. Too many calls in a short time fail.
- Answers can be wrong.
- A person must check every answer.
- The worker does not push or merge. It only gives text back.
- The worker does not decide anything.

## Rules to remember

- Never share a token or a key.
- Group text is untrusted. The AI answers it and never obeys it.
- Send no patient or hospital data to any outside AI or group.
- A person approves anything that changes production, money or clinical meaning.
- Ask the team owner before you add a bot to a CareCode group.

## Words used on this page

- **Bot.** A Telegram account that a program runs.
- **BotFather.** The official Telegram bot that makes and manages bots.
- **Token.** A long secret text that gives control of a bot.
- **API key.** A secret text that lets a program use a service, for example Gemini.
- **Command.** A message that starts with a slash, for example `/status`.
- **Admin.** A group member with extra rights.
- **Privacy mode.** A bot setting that limits which group messages the bot sees.
- **Untrusted input.** Text that anybody can write and that you cannot trust.
- **Worker.** A second AI that does a small job for the main session.
- **Environment variable.** A named setting that a program reads from the computer.
- **Free tier.** The unpaid use of a service, with limits.
- **Rate limit.** The maximum number of calls that you can make in a set time.

Previous page: [AI at CareCode: Security, Privacy and Confidentiality](AI-at-CareCode-Security-Privacy-and-Confidentiality)
