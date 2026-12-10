# Chiostro Legal AI: connector for Claude

[![Chiostro Legal MCP Server - Listed on Claude AI Directory](https://www.claudeai.directory/badge/chiostro-legal-mcp-server)](https://www.claudeai.directory/launches/chiostro-legal-mcp-server)

Chiostro is a legal research connector for Claude on Italian and EU law: https://chiostro.legal

Chiostro is listed in Claude's connector directory. Add it in a minute and, from the conversation you are already working in, query the sources of Italian law that Chiostro holds in its database: legislation in force, case law and regulatory practice, every statement with a reference to the source it comes from.

This repository holds documentation only. Chiostro hosts the server; there is nothing to install.

- Server address (Streamable HTTP): `https://chiostro.legal/mcp`
- Documentation: https://chiostro.legal/en/connector
- Official MCP Registry: `legal.chiostro/connector`
- Privacy notice: https://chiostro.legal/privacy

## How to add it

1. **Find it in Claude's directory.** In Claude open Settings, then Connectors, and search for "Chiostro" among the available connectors. On team plans the administrator adds it once for the firm; then each person connects it with their own Chiostro account.
2. **Connect it.** Press "Connect". No keys, nothing to install.
3. **Sign in with your account.** Claude opens the Chiostro sign-in page: sign in as usual and confirm the connection. From then on Claude can query Chiostro on your behalf.

Or, as a custom connector, with this address: `https://chiostro.legal/mcp`

## What Claude can ask Chiostro

| Tool | What it does |
| --- | --- |
| `cerca_nel_corpus` | **Search the sources.** Chiostro returns the relevant provisions, decisions and regulatory documents, each with its title, the link to the source and an excerpt of the actual text. No generated answer: only sources to open. |
| `chiedi_a_chiostro` | **Ask for a reasoned answer.** Chiostro answers the question using only the sources it retrieved, with numbered references and the list of sources cited. Quotations are compared word for word with the text of the source, and every [n] reference points to a source Chiostro actually retrieved. Paraphrases and references to paragraphs or points are not checked: check each statement against the sources. |
| `verifica_vigenza` | **Check what is still in force.** Paste a contract, a pleading or a memo: for every provision cited, Chiostro says whether it is in force, repealed or partly repealed, and, where the source states it, by which act. The verdict is not decided by a language model. A provision may also come back as not found in the database: that does not mean it does not exist. The pasted text can be up to 40,000 characters. |
| `controlla_sentenze` | **Check the judgments cited.** Paste a pleading: Chiostro searches its database for the judgments cited by number and year, up to 30 at a time, and gives you the link to the ones it finds. If the citation is incomplete, it tells you. The database does not hold every judgment: check the ones it does not find on the official source. Chiostro checks only the citation, not what the judgment says. |
| `calcola_termine` | **Work out a deadline.** Forwards from a date, or backwards from a hearing: Chiostro works out the deadline and shows each step with the provision behind it, from the summer suspension to public holidays. Which deadline applies is for you to decide. |
| `leggi_fonte` | **Read the full text.** When a source found by the search is needed in full, Claude reads it page by page, using the reference the search gave it. The text is what the database holds now: for a provision, the text in force as of the database's latest update. |

## Before you connect

- **What you need.** A Chiostro account, on trial or subscribed, and a Claude plan that lets you add connectors.
- **How much you can use it.** Requests coming from Claude use tokens from the same balance: they count like questions asked on the website. Same free trial (1 million tokens), same subscription, same technical limits, set out in the Terms.
- **What Chiostro sees.** Only the text Claude sends with each request. Questions asked this way stay in your history, like the others. As always, do not include names of people: describe the facts anonymously.
- **How to disconnect.** From Chiostro's Connectors page, under "Assistenti collegati" (connected assistants), or from Claude's settings. The connection expires after 90 days without use and, in any case, after one year: Claude will then ask you to sign in again.
- **Other assistants.** The connector follows the open MCP standard: an assistant that supports it can connect to the same address. We test it with Claude.

## Support

ciao@chiostro.legal. Data processing is described in the [privacy notice](https://chiostro.legal/privacy), conditions in the [Terms](https://chiostro.legal/termini).

© 2026 Chiostro · IMANAGER S.R.L. · Viale Monza 256, Milan, Italy
