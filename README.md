### Hi, I'm Aaryan 👋

I study Computer Science and English at the University of Chicago (class of 2027). I build low-level systems and data pipelines, usually to answer a question I actually care about in sports, finance or news. I'm also fluent in Japanese.

**What I've built**

- **[matchbook](https://github.com/aaryank077/matchbook)**: a limit order book matching engine in C, the core of a stock exchange. 6.5–8M orders/sec in one thread with a ~250 ns median. It rebuilds real NASDAQ order books from a full trading day of ITCH 5.0 data, using a C++20 decoder and parallel replay over lock-free queues. The busiest 20 symbols replay with zero violations, and the result matches an independent Python model on 648k top-of-book changes. It recovers from crashes through snapshots and a segmented write-ahead log, and it's fuzzed against Python reference models. *C, C++20, sanitizers, pandas*
- **[edgar-lens](https://github.com/aaryank077/edgar-lens)**: a Spring Boot service that turns raw SEC XBRL filings into clean annual financials and a DCF valuation for any US public company. It handles tag changes, restatements and SEC rate limits. A CLOCK-eviction memory cache sits in front of Postgres, and per-company single-flight fetches mean concurrent requests for the same ticker share one SEC call. 46 tests (~92% coverage), CI, Docker. *Java 21, Spring Boot, Postgres*
- **[courtside-signals](https://github.com/aaryank077/courtside-signals)**: ask NBA stat questions in plain English and get the answer plus the table behind it. A rule-based parser turns questions into SQL over a SQLite database that fills itself from nba_api on demand. *Python, SQLite*
- **[Corroborator](https://github.com/aaryank077/Corroborator)**: a prototype for a breaking-news desk that counts how many truly independent sources stand behind each claim. It's backed by a claim-by-claim reconstruction of how NHK, CNN and AP covered the 2024 Haneda collision. *Product design, research*

**Now:** building the discourse engine for courtside-signals, which turns what fans argue about into questions the data can answer.

**Toolbox:** C · C++20 · Python · Java · Go · SQL · Postgres · SQLite · Spring Boot · pandas · Docker · GitHub Actions

**Interests:** systems programming · data engineering · data journalism

**Open to:** 2027 new-grad roles in software engineering, data engineering and data journalism. Happy to talk about any of the projects above.

📫 aaryank@uchicago.edu
