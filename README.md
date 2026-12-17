# Devil's Advocate website

Capstone project by Santiago Flores Chávez, Understanding Generative AI.

A website version of the Devil's Advocate decision partner. Anyone with the link can use it, without a Claude account.

## Free version (what runs now)

public/index.html is a free landing page. Its "Start a decision" button opens the chat on claude.ai (https://claude.ai/artifact/7kLM45bZ4bPoKc13VePd7B), where each visitor signs in with a free Claude account. No API key or payment is needed. To deploy it, follow steps 2, 3 and 5 below and skip the key.

## Paid version (optional, for later)

- public/app.html: the chat page that runs directly on this website.
- api/chat.js: a small server function. It holds the Devil's Advocate instructions and your Anthropic API key, sends the chat to Claude, and streams the answer back. The key never reaches visitors.
- package.json: tells the host to install Anthropic's official code library.

## Step by step (about 20 minutes, free hosting)

1. Get an API key. Go to platform.claude.com (the Claude Developer Platform, separate from your normal Claude account), sign up, add a small amount of credit under Billing (usually 5 US dollars minimum), and set a monthly spend limit so you can never be charged more than you choose. Then go to API Keys, create a key, and copy it somewhere private. Never paste it into the page, a chat or GitHub.
2. Put the files on GitHub. Make a free account at github.com, click New repository, name it devils-advocate, keep it Private, and create it. Click "uploading an existing file" and drag in everything from this folder (the public and api folders, package.json and this README). Click Commit changes.
3. Host it on Vercel. Go to vercel.com, sign up with your GitHub account (free Hobby plan), click Add New, then Project, and Import the devils-advocate repository.
4. Add your key. Before clicking Deploy, open Environment Variables and add: Name ANTHROPIC_API_KEY, Value your key. Optional: add ACCESS_CODE with a word only your class knows, so strangers can't use up your credit.
5. Click Deploy. After a minute Vercel gives you a link like devils-advocate.vercel.app. That is your website. With a key added, the built-in chat is at /app.html; you can then point the buttons on index.html to app.html.

To change something later, edit the file on GitHub and Vercel updates the site automatically.

## Cost

Each reply costs a few cents at most with the default model (Claude Opus 5.5), so 5 dollars of credit covers roughly 150 to 200 replies. To make it far cheaper (well under a cent per reply, with somewhat simpler answers), add one more environment variable in Vercel: CLAUDE_MODEL with the value claude-haiku-5-5, then redeploy.

## Safety notes

- Only Vercel ever sees your API key. If it leaks, delete it on platform.claude.com and make a new one.
- The server cuts very long messages and long chats, so one visitor can't run up a big bill.
- The advocate never makes the decision for you, only helps with personal decisions, and points to a professional for serious medical, legal or money questions.
