<p align="center"><img src="logo.png" alt="MintMe" width="120"></p>

# MintMe skill for AI assistants

Run your own token with an AI assistant. This is the official skill of [MintMe](https://www.mintme.com/), a crypto exchange and a free, no-code token creator, running since 2018. It works with Claude Code, Codex, Cursor and every other assistant that reads `SKILL.md` files.

## Install

```sh
npx skills add mintme-com/skills
```

Or download the file: https://www.mintme.com/dev/documentation/v2/skill.md

## What you can ask for

- "Create a token page for my cat game, with a logo and a cover."
- "Launch my token on the MintMe blockchain and open its market."
- "Put 100,000 tokens on sale."
- "Post this week's news and answer the new comments."
- "Start an airdrop for 100 supporters."
- "Make a private reward link for the winner of our contest."
- "Tell me how my market did this week."

## Start in three steps

1. Create a free account on [mintme.com](https://www.mintme.com/) and confirm your e-mail address.
2. Open Settings → API and create an **Everything except withdrawals** key.
3. Give the assistant the two keys as `MINTME_API_ID` (public) and `MINTME_API_KEY` (private), and tell it what to do.

The assistant asks before it spends, reserves or sells anything. With this key it cannot withdraw your funds.

## More

- [Guide with pictures and examples](https://www.mintme.com/dev/documentation/v2/guide#skill)
- [API documentation](https://www.mintme.com/dev/documentation/v2)
- [MintMe MCP server](https://github.com/mintme-com/mcp): public market data for AI assistants, no account needed
- [How to create a token](https://www.mintme.com/kb/How-to-create-Token)
