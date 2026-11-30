CS student at the University of Debrecen, Hungary. I build tools for AI coding agents and the security around them, small languages and systems code, and I test how well coding agents handle Arabic.

### Projects

<table>
<tr>
<td colspan="2" valign="top">

**[AgentWatch](https://github.com/LoomLabs-Venture-Studio/agentwatch)** · [agentwatch.info](https://agentwatch.info)

Monitors Claude Code, Cursor, Codex and other coding assistants while they work. It warns you when one loops, keeps failing, spends too much, or touches your keys or data in a risky way. It reads the logs your assistant already writes, on your machine. `pipx install agentwatch-monitor`

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Textual](https://img.shields.io/badge/Textual-TUI-5A4FCF?style=flat-square)
![PyPI](https://img.shields.io/pypi/v/agentwatch-monitor?style=flat-square&logo=pypi&logoColor=white&label=PyPI)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[mcp-firewall](https://github.com/zaid-akroush/mcp-firewall)**

A proxy that sits between a coding agent and its MCP servers. It blocks tool calls your policy forbids, strips API keys and tokens out of tool results, and logs every call. Python standard library only.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</td>
<td width="50%" valign="top">

**[agentbox](https://github.com/zaid-akroush/agentbox)**

Runs a command in a Linux sandbox built from namespaces, cgroups and a hand-written seccomp-BPF filter, with memory, process and time limits. For trying out code an agent wrote.

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Kilmeh](https://github.com/zaid-akroush/kilmeh)**

A benchmark that checks whether coding agents work for Arabic users: Jordanian dialect prompts, Arabizi, Arabic text inside code, and right-to-left interfaces. Code grades every task, and native speakers reviewed them. [v1 results](https://github.com/zaid-akroush/kilmeh/blob/main/results/v1-run-2026-11.md)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
<td width="50%" valign="top">

**[Quill](https://github.com/zaid-akroush/quill-lang)**

An interpreter in Java for a small scripting language with closures and first-class functions. I wrote the lexer, parser and interpreter by hand, with no dependencies.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Miniheap](https://github.com/zaid-akroush/miniheap)**

A `malloc`/`free` replacement in C. An `LD_PRELOAD` shim loads it into unmodified programs, so you can run real binaries on it.

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)

</td>
<td width="50%" valign="top">

**[Sentinel](https://github.com/zaid-akroush/sentinel-log-analyzer)**

A command-line tool that reads SSH and firewall logs and flags brute-force logins and port scans. It combines fixed rules with an Isolation Forest model.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[PricePulse](https://github.com/zaid-akroush/pricepulse)** · [live site](https://pricepulse-cw6.pages.dev)

My BSc thesis: an electronics price tracker. Search Google Shopping in your country, set a target price on a wishlist item, and get an email when it drops. Prices are re-checked every 3 to 48 hours depending on how much they move.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

</td>
</tr>
</table>

### Tools I use

**Languages:** Python, C, Java, JavaScript, TypeScript, C#, SQL

**Web:** React, Next.js, Node.js, Express, PostgreSQL, Prisma

**AI and ML:** scikit-learn, Unity ML-Agents, Anthropic API

**Other:** Docker, GitHub Actions, Linux, pytest, Jest
