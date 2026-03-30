# CLAUDE.md — web3.archive

## Repository Purpose

`web3.archive` is a curated knowledge archive of Web3 resources. It is a static reference library, not a software project — there is no application code, build system, or test suite. The repository stores structured markdown files containing categorized links, articles, tools, and references for Web3 topics.

## Repository Structure

```
web3.archive/
├── README.md                        # Minimal project title
├── DAO Library                      # Curated DAO resources and tools (markdown)
└── NFT/
    └── NFT + Metaverse Library      # Curated NFT/Metaverse resources (markdown)
```

### File Naming Convention

- Top-level library files use plain names without extensions (e.g., `DAO Library`)
- Subdirectory library files are placed in a folder named after the topic (e.g., `NFT/NFT + Metaverse Library`)
- These files originated as Notion exports; retain the markdown format when editing

## Content Structure Conventions

Each library file follows this pattern:

```markdown
# Topic Title

[Link Title](url)
[Link Title](url)

# SECTION HEADING

## Subsection

- Links
    [Link Title](url)

| Name | Blockchain | Notes |
| --- | --- | --- |
```

- Top-level `#` headings are used for major topic sections
- `##` headings are used for subcategories or tool groupings
- External links use standard markdown format: `[Display Name](url)`
- Tables are used to organize marketplace or comparative data
- Inline images from original Notion exports may appear as broken paths — this is expected and does not need to be fixed unless assets are re-added

## Topics Covered

| File | Topics |
|---|---|
| `DAO Library` | DAO fundamentals, governance, coordination, tools (Aragon, Gnosis Safe, Coordinape, DAOstack, DAOhaus, etc.) |
| `NFT/NFT + Metaverse Library` | NFT launches, metaverse overviews, blockchain gaming, NFT marketplaces (Ethereum, WAX, Solana), analytics tools |

## Development Workflow

This is a content repository. There are no build steps, linting tools, or tests.

### Adding New Resources

1. Find or create the appropriate library file for the topic
2. Add entries under the relevant section heading
3. Use standard markdown link format: `[Descriptive Title](https://url)`
4. Group new links under an existing `##` subsection or create a new one if needed
5. Keep descriptions concise — the link title should convey the content

### Adding a New Topic Library

1. If the topic warrants its own directory (as with `NFT/`), create a subdirectory named after the topic
2. Inside, create a file named `<Topic> Library` (no extension)
3. Start with a `# Topic Library` heading
4. Follow the section/link structure used in existing files

### Editing Existing Files

- Preserve existing section structure when adding links
- Do not remove working links without reason
- Broken or dead links may be removed or replaced
- Tables in `NFT + Metaverse Library` (NFT MARKETS section) are intentionally left incomplete — fill in when data is available

## Branch Strategy

- `main`: stable, published state of the archive
- Feature branches: use for adding new topic libraries or significant restructuring
- Direct commits to `main` are acceptable for small link additions

## Key Constraints for AI Assistants

- **Do not add code files** — this is a pure content/documentation repository
- **Do not create build config, package.json, CI pipelines, or similar** unless explicitly requested
- **Preserve Notion export artifacts** (broken image paths, URL-encoded filenames) unless explicitly asked to clean them up
- **Do not restructure existing content** without being asked — link ordering and grouping reflect intentional curation
- **External URLs are user-curated** — do not validate, modify, or remove URLs speculatively
