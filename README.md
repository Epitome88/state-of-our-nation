# The State Of Our Nation

A free, phone-friendly guide to the United States government: how it works, who runs it, the key laws and documents, who is related to whom, and how people moved from one job to another.

Live app: https://claude.ai/artifact/V89j63EQEbfqM4ugTFjCnk

## What's inside

- **People**: every current member of Congress, the President, Vice President, Cabinet and federal judges, with official portraits where available.
- **How it works**: the three branches, how a bill becomes law, and diagrams of how power is split.
- **Laws and Library**: key laws, the Constitution, the Federalist Papers and other founding documents.
- **Agencies**: all 368 federal agencies, with when each began, who leads it now, and the source for each fact.
- **Connections and Careers**: political families, who appointed whom, and how leaders moved between jobs.
- **Armed Forces, Courts, Contracting, Budget, Immigration, USPTO (patents, trademarks, copyrights), Elections, State and local**: plain-language guides to each.
- **References**: every source the app uses, numbered and linked.

## Sources

Official and government sources only: Congress.gov, GovInfo, the House Clerk, the Senate, the National Archives, the Federal Judicial Center, the Library of Congress, agency websites and the Federal Register. Wikipedia, Wikidata and Wikimedia are not used. Where no official source exists, a news report is used and labeled as news.

## Running it

It's a static site. Open `index.html` through any web server, for example:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Files

- `index.html`: the whole app (layout, styles and code).
- `*.json`: the app's data, loaded as needed.
- `career/`, `p/`, `photos/`: per-person career stories and portraits.
