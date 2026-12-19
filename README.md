<img src="assets/banner.svg" width="100%" alt="Technical founder · AI for human cell research · AI agents and research software">

# Jeff Low

I’m a technical founder based in Singapore. I build **research software and AI agents** for teams that need to explain how they reached a decision. My focus is AI for human cell research and business operations.

[ACN Ventures](https://www.acn.ventures/) · [UL Cell](https://www.ulcell.bio/) · [LinkedIn](https://www.linkedin.com/in/jefflow/)

## Try a project

| Question | Start here | What you can verify |
| --- | --- | --- |
| Did a file change in transit? | [File Check](https://github.com/Jefflowfuleex/hcos-file-check) | Two 18-byte exports differ by one digit. Compare their digests. |
| Can two editors use the same glossary? | [UL ARC Tools](https://github.com/Jefflowfuleex/ul-arc-tools) | Find three terminology suggestions in a bilingual notice. |
| Why was an invoice flagged? | [AccountBuddy](https://github.com/Jefflowfuleex/accountbuddy-invoice-match-demo) | Trace 100 billed units to 80 delivered, offline. |
| Where do I start with a business brief? | [MyBX](https://mybx.io/) | Draft an example with fictional details. MyBX is now the home for visitors from GroundCall and AsiaGround. |
| How do I assess AI search claims? | [Awesome GEO](https://github.com/Jefflowfuleex/awesome-geo) | Compare research methods, examples and measurement options in this bilingual fork. |

**First contribution** · [Try the Xero fixture task](https://github.com/Jefflowfuleex/accountbuddy-invoice-match-demo/issues/1). A small invented example and the result you expect are enough to start. Keep customer and research records private.

## Human cell research

My biotech work focuses on **autologous cell technologies**, which use a person’s own cells without genetic modification.

### <a href="https://github.com/Jefflowfuleex/hcos-file-check"><img src="assets/cell.svg" width="45" height="36" alt="" align="absmiddle"> Human Cell OS Tools</a>

At **UL Bio**, I develop **Human Cell OS** to help researchers trace how a result was produced. One practical question is whether two collaborators are reviewing the same file.

[**File Check**](https://github.com/Jefflowfuleex/hcos-file-check) compares files locally using Python and SHA-256. In the example below, changing one digit changes the digest while both exports remain 18 bytes.

[Python source](https://github.com/Jefflowfuleex/hcos-file-check/blob/61e007cd54a2604c7cf26d004569dd6591382836/file_check.py) · [13 tests](https://github.com/Jefflowfuleex/hcos-file-check/blob/61e007cd54a2604c7cf26d004569dd6591382836/test_file_check.py) · [Cite File Check](https://github.com/Jefflowfuleex/hcos-file-check/blob/61e007cd54a2604c7cf26d004569dd6591382836/CITATION.cff)

<details>
<summary>Reproduce the comparison in Python</summary>

```python
from hashlib import sha256

original = b"sample,value\nA,10\n"
revision = b"sample,value\nA,11\n"
for export in (original, revision):
    print(len(export), sha256(export).hexdigest()[:12])
```

| Example | Bytes | SHA-256 prefix |
| --- | ---: | --- |
| Original | 18 | `dfb7b015c919` |
| Revision | 18 | `38b89f17fc54` |

The example uses invented values. Use the full digest when checking files against a trusted reference.

</details>

## AI engineering

**ACN OS and Dot COS** let me trace an AI agent’s work from the original instruction to the reviewer’s decision. I design the task routing, permission checks and recovery logic.

### <a href="https://github.com/topgeoclaim/signalos-playbook"><img src="assets/signal.svg" width="45" height="36" alt="" align="absmiddle">SignalOS Playbook</a>

At **[TopGEOClaim](https://topgeoclaim.com)**, I build tools for generative engine optimization (GEO). The [SignalOS Python checker](https://github.com/topgeoclaim/signalos-playbook/blob/main/tools/signalos_check.py) tests whether a page loads without a login, which AI crawlers its rules allow and whether it publishes structured data.

`Python` `TypeScript` `OpenAI API` `Model Context Protocol` `PostgreSQL`

## Other engineering work

### <a href="https://github.com/Jefflowfuleex/accountbuddy-invoice-match-demo"><img src="assets/invoices.svg" width="45" height="36" alt="" align="absmiddle">AccountBuddy Demo</a>

**100 units invoiced, 80 delivered.** The demo flags the gap and identifies the purchase order, invoice and delivery record behind it.

<details>
<summary><strong>Business software and other projects</strong></summary>

<ul>
<li><b>AccountBuddy</b> · Invoice matching and exception review for finance teams</li>
<li><b>TopGEOClaim</b> · Bilingual content workflows, channel permissions and publishing budgets</li>
<li><b>B2B sourcing marketplace</b> · Catalogue search, sourcing enquiries, events directory</li>
<li><b>MyBX / Business Exchange</b> · Explore examples and prepare a draft brief</li>
<li><b>Knights Express / Oasis Café</b> · Digital menus, preorders, catering enquiries</li>
<li><b>TalentPool</b> · Business websites and supporting web tools</li>
<li><b>Exchange platform</b> · Earlier venture work</li>
<li><b>Utilities</b> · Partner routing, question coverage checker</li>
</ul>

</details>

<details>
<summary><strong>Technology stack</strong></summary>

<ul>
<li><b>Human Cell OS Tools</b> · Python, unittest, SHA-256</li>
<li><b>AccountBuddy</b> · Python, FastAPI, PostgreSQL, Next.js</li>
<li><b>ACN OS / Dot COS</b> · TypeScript, Cloudflare Workers, Playwright</li>
<li><b>TopGEOClaim</b> · TypeScript, Fastify, React</li>
</ul>

<ul>
<li><b>AI</b> · Claude Code · Codex · OpenAI API · Model Context Protocol</li>
<li><b>Code</b> · Python · TypeScript · React · Next.js · Node.js · FastAPI</li>
<li><b>Data and cloud</b> · PostgreSQL · Supabase · Cloudflare · Vercel · Docker</li>
<li><b>Quality</b> · Playwright · Vitest · GitHub Actions</li>
</ul>

</details>

---

**Research collaboration** · I welcome conversations with scientists and engineers working on AI agents, research software and evidence tracking in cell biology.

[Connect on LinkedIn](https://www.linkedin.com/in/jefflow/) · [TopGEOClaim on LinkedIn](https://www.linkedin.com/company/topgeoclaim/)
