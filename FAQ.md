# FAQ

### Which datasets can I use?

Any source and endpoint of the OpenData Shop catalog. Run the action with dataset: catalog to list them, or browse the specification pages.

### What happens when a job runs long?

The action reads rows until wait_seconds runs out, writes what arrived and reports done=false with the job_id.

### Where does the data come from?

From publicly visible pages and public endpoints of each source. The service does not log in, bypass CAPTCHAs or paywalls, or collect private data. One row is one entity: one product, listing, job posting, hotel or business.

### How is usage billed?

Per delivered row on every channel. Zero-row results, invalid input, source failures and timeouts are not charged, and re-reading rows you already received is free.

### Can I get a spreadsheet without writing code?

Yes. Every dataset on [OpenData Shop](https://shop.opendata.best) is ordered as a CSV or Excel file: pick the source, the place or search and the number of rows, see the price, pay once. Each product has a free sample table.

### Which AI assistants are supported?

Any MCP client with Streamable HTTP. Step-by-step setup is documented for Claude (Claude.ai, Claude Desktop, Claude Code) and Gemini CLI; both can sign in with OAuth so no key needs to be copied.

### Is there a free way to evaluate the catalog?

Yes. `https://ai.opendata.best/public/mcp` answers `search_sources` and `describe_source` without an account, every shop product has a free sample CSV, and a public sample previews dataset is on Hugging Face (`kane120/opendata-best-public-samples`, published under the source sites' terms, not an open data license).

### How do I contact the maintainer?

Email kane@opendata.best or use the contact page at https://shop.opendata.best/pages/contact.
