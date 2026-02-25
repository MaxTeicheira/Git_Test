# ResearchKit

A lightweight CLI tool for organizing, searching, and managing research papers and notes.

## Features

- Import papers from PDF, BibTeX, or DOI
- Full-text search across your library
- Tag and categorize papers
- Generate citation lists in multiple formats (APA, MLA, Chicago)
- Export annotated bibliographies

## Installation

```
pip install researchkit
```

## Quick Start

```bash
# Import a paper
researchkit add paper.pdf --tags "machine-learning, transformers"

# Search your library
researchkit search "attention mechanism"

# Export citations
researchkit cite --format apa --tag "transformers" > references.txt
```

## Usage

```bash
researchkit add <file|doi|url>   # Add a paper to your library
researchkit search <query>       # Search papers by content or metadata
researchkit tag <id> <tags>      # Add tags to a paper
researchkit cite [--format fmt]  # Generate formatted citations
researchkit notes <id>           # Open notes for a paper
researchkit list [--tag tag]     # List papers, optionally filtered by tag
```

## License

MIT
