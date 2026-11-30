# Hi, I'm Konstantin 

[![LinkedIn](https://img.shields.io/badge/LinkedIn-theconstanta-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/theconstanta/)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-0%2F60_clean-brightgreen?style=flat-square)](https://www.virustotal.com/gui/file/15774e8e906fbc684ec1cca4cf3dd27f65ae64199813344f1a9d1eddb1f36c4f)

I am IT Enthusiast. I am seeking knowledge and wisdom to bring the world closer to the Noon of the 22nd century.

Currently working as a Product Manager. Around 6 years in IT, the last 3 building and shipping AI-powered products. I think in business and product metrics: unit economics, A/B testing, ROI. Data-driven end to end from CustDev and hypothesis prioritization to measured outcomes. Work with Claude Code, MCP, AI pipelines. English C1, international education (South Korea), open to business trips.

I don't limit myself to a purely managerial role. I actively develop technical skills and ship pet projects to prove it.

## Pet projects

- **[qa-agent-evals](https://github.com/vonavikon/qa-agent-evals)** · acceptance testing for LLM systems via role subagents (Claude Code plugin). An analyst profiles the target system, human-approved scenario cards are played by executor agents in an isolated environment, a deterministic layer proves facts before a judge model issues verdicts. Bilingual docs, every run's artifacts published. *(Python)*
- **[zcode-agent-teams](https://github.com/vonavikon/zcode-agent-teams)** · multi-agent development for ZCode: one lead session runs a team of subagents over a shared code base with engine-enforced acceptance. Every submission is an immutable pinned snapshot, verification runs against that snapshot (machine checks plus structured verifier reports bound to the commit SHA), and only accepted SHAs integrate through a gate with a separate apply step. Lost executors are fenced and quarantined; runs report tokens, cost and speedup. *(Python)*
- **[agents-doctor](https://github.com/vonavikon/agents-doctor)** · checks AGENTS.md health, finds leaked secrets (redacted, HMAC-fingerprinted), cleans junk, and tells you what it costs in plain language (EN/RU). Nine gates, typed findings, deterministic scanner, safe cleanup with restore, SARIF for CI. Claude Code / Z Code / standalone. *(Python)*
- **[video-factcheck](https://github.com/vonavikon/video-factcheck)** · fact-checks YouTube videos while you watch: extracts checkable claims from subtitles, then verifies each via human fact-checks (ClaimReview), a double web-search pass, and biomedical literature (Europe PMC, OpenAlex). The science layer is deliberately cautious: a paper can only downgrade a verdict to "unclear" with a verbatim quote, never declare it false. RU/EN interface, self-hosted backend. *(Chrome MV3, Python)*
- **[music-search-mate](https://github.com/vonavikon/music-search-mate)** · Telegram bot that finds music from a plain-language description: "AC/DC, but modern, and in German", a song from a movie scene, or a track similar to one you name. Sends the track as an audio file with artwork; downloads by link too, video included (up to 2 GB via a self-hosted Bot API). RU/EN, works in groups via @mention. *(Python)*
- **[injection-reaction](https://github.com/vonavikon/injection-reaction)** · deterministic prompt-injection detector for chat services that pass user text to an LLM: explicit phrasings read through disguises, mention guards that tell a command from a discussion of the command. Pure Python, no model calls; shipped as the gate of Music Search Mate. *(Python)*
- **[flibusta-mcp](https://github.com/vonavikon/flibusta-mcp)** · MCP server for searching and downloading books from any MCP client: Claude Code, Claude Desktop, Cursor. *(TypeScript)*
- **[music-search-mate-web](https://github.com/vonavikon/music-search-mate-web)** · web app that finds a song from a plain-language description: a line of lyrics, a mood, the scene of a movie you heard it in. Track card with cover, artist bio, a fact and lyrics; a player with a queue; downloads as tagged .m4a. Same search engine as the Telegram bot. RU/EN, live at musicsearchmate.pro. *(Python)*
- **[conspect](https://github.com/vonavikon/conspect)** · browser extension that builds a video conspect right on the YouTube page. *(TypeScript)*
- **[quote-search-bot](https://github.com/vonavikon/quote-search-bot)** · semantic search over a Telegram channel: vector index, PD-art cards, Wikipedia summaries. *(Python)*
