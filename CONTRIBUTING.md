# Contributing

Thanks for helping keep this list useful. Anyone can suggest a project. Maintainers review every pull request.

Built something like this? Enter the next challenge at [drawerrr.com](https://www.drawerrr.com/). Last round: [Prevent irreversible autonomous actions](https://www.drawerrr.com/challenge/ai-safety-and-control/prevent-irreversible-autonomous-actions).

## The bar

A project gets in when it has all three:

1. **A working public repo or paper.** The link opens without a login. A repo has code or a README someone can read or run. A paper is publicly readable (arXiv, Zenodo, a conference site).
2. **A real AI safety feature.** It does something concrete to keep AI systems safe and under control, such as stopping, limiting, checking or finding problems in what an AI agent does. A company homepage, a profile page or a project that only mentions AI does not count.
3. **A one-line description.** One sentence that says what it does, in plain words. You can add a short, verified standout fact (for example a test count you actually ran) after a semicolon.

## Entry format

Add the entry to the section where it fits best, in the subtopic heading if the section has them. Keep entries in alphabetical order by name.

```markdown
- [**Name**](https://github.com/owner/name) - What it does; a verified standout fact if you have one.
```

For a paper or article, use the title and add 📄 after the link:

```markdown
- [**Paper title**](https://arxiv.org/abs/0000.00000) 📄 - One-line description.
```

Rules:

- The name is the repo or paper title, in bold inside the link.
- The description starts with a capital letter, ends with a full stop and has no marketing language.
- Only add a standout fact you can verify (for example tests you ran). Do not add scores, rankings or reviews.
- Do not invent facts. If you do not have a verified standout, the description alone is enough.

## Markers

| Marker | Meaning | Who adds it |
| --- | --- | --- |
| 🏆 | A placement in a linked challenge | Maintainers only |
| 📄 | Paper | Anyone, for papers and articles |

Please do not add the 🏆 tag, and do not edit the "Editor's choice" section. Maintainers add those after review, and the lint check fails a pull request from a non-maintainer that adds the marker or edits that section.

## Editor's choice

Only maintainers add or edit picks in Editor's choice. Contributors should not add placement tags or standout facts they have not verified.

## One project per pull request

Send one project per pull request, titled `Add <name>`. It keeps review simple and lets a good entry merge while another is still being discussed. To fix or remove an entry, say why in the pull request.

## Categories

- **Approval gates:** stop an agent before a high-stakes action and ask a person first.
- **Command guards:** stop destructive commands, deploys and database changes.
- **Access controls:** limit what an agent can see, fetch and send.
- **Agent permissions:** keep an agent within what the person actually approved.
- **Payment firewalls:** stop spending, transfers and trades without the right approval.
- **Robot kill switches:** stop robots, drones and other physical systems.
- **Security scanners:** find security holes in code, MCP servers, agent configs, prompts or tools.

If your project does not fit any of them, open an issue before the pull request.

## License

By contributing you agree that your contribution is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), the same as the list.
