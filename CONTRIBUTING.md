# Contributing

Thanks for helping. This repository holds the public docs and client setup for the TellTheAI MCP server; the server itself is not in it.

- **Found a bug in the tool, or have a question?** [Open an issue](../../issues/new/choose).
- **Fix in the docs** (a typo, a wrong setup step, a client that is missing): pull requests are welcome. Keep the wording plain and short, like the rest of the docs.
- **A listing is wrong, or it is your business:** use "Report or claim this listing" on its page at [telltheai.com](https://telltheai.com).
- **Security issue:** see [SECURITY.md](SECURITY.md); please don't open a public issue.

The rules on [how ranking works](docs/how-ranking-works.md) are product decisions, so changes to them start as an issue, not a pull request.

## Share an integration

1. Give users a **“List my product”** action or an optional step in your launch workflow. When they choose it, use public product details to prepare a draft. Give the review link privately to the owner, who signs in, reviews the draft and saves it for moderation. Follow the [launch guide](https://telltheai.com/launch#draft-api) for the one-call workflow.
2. Add a short file at `docs/integrations/your-project.md` with your project link, what users can do, and how to try it.
3. Open a PR using the [integration template](.github/PULL_REQUEST_TEMPLATE/integration.md). Add `template=integration.md` to the new pull request URL to load it in GitHub, or copy it into the PR description. Tell us how you tested the handoff.

Want your project listed on the [partner page](PARTNERS.md)? Give us the name and public URL you’d like us to use. We’ll add the credit once the integration is live and reviewed.
