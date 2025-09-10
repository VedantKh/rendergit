# rendergit

Just show me the code.

rendergit is a tiny CLI tool that flattens a GitHub repository into a single static HTML page. It renders small text files, applies syntax highlighting to code, renders Markdown content, and provides a left-hand navigation sidebar with a directory tree. It also lets you switch between a Human view and an LLM view for convenient copying of the file bundle.

Usage
- Install locally and run the CLI:

  - git clone https://github.com/your/repo
  - pip install -e .
  - rendergit https://github.com/owner/repo

By default, rendergit will clone the repository into a temporary directory, render all eligible files into a single HTML file, and open it in your browser. You can customize output, max file size, and whether to auto-open with:

- rendergit <repo_url> [-o/--out PATH] [--max-bytes BYTES] [--no-open]

Features
- Clones a repository to a temporary directory (depth 1)
- Collects files recursively, skipping symlinks and .git
- Skips oversized files by --max-bytes (default 50 KiB); marks as "too_large"
- Skips binaries by extension and simple heuristics; marks as "binary"
- Markdown files render to HTML with fenced code, tables, and toc
- Other text/code files render with Pygments syntax highlighting
- A directory-tree header and a Left-aligned table of contents
- A per-file section with anchor navigation and a Back to top link
- Repo metadata: URL, HEAD commit, file counts
- View toggle: Human view (default) and LLM view (CXML bundle)
- LLM view exposes a CXML-like bundle for easy copy-paste
- All output is UTF-8; the HTML is written to disk and can be opened in a browser
- Progress/status messages go to stderr

License
- Apache-2.0

