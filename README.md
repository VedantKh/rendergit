# rendergit

Just show me the code.

rendergit is a tiny CLI tool that flattens a GitHub repository into a single static HTML page. It provides a left sidebar with a table of contents, syntax highlighting for code, Markdown rendering for docs, and a toggle between a Human view and an LLM view that emits a compact XML-like bundle of all included files.

## Basic usage

- Install (editable):
  - git clone <repo> && cd rendergit
  - python -m build && pip install -e .
- Run directly from source (for testing):
```
python repo_to_single_page.py https://github.com/owner/repo --out /path/to/output.html
```

You can also rely on the packaging to install a console script named rendergit:
```
rendergit https://github.com/owner/repo
```

The tool will clone the repository into a temporary directory, render its small text files into a single HTML page, and open it in your browser by default (unless --no-open is passed).

## Features
- Clones a repo URL to a temporary directory (depth 1)
- Collects files recursively, skipping symlinks and the .git folder
- Inclusion rules per file: skip if larger than max-bytes (default 50 KiB), skip binaries by extension or heuristic, otherwise render as text
- Markdown rendering for README-like files using Python-Markdown with fenced_code, tables, and toc extensions
- Syntax highlighting for other text/code files using Pygments
- Inline CSS with Pygments styles; left sidebar with anchor-linked TOC; directory tree header
- A Skipped items section listing binary and too-large files with relative paths and sizes
- One section per included file with anchor id based on slugified path; a Back to top link on each section
- LLM view that outputs a CXML-like bundle for all included files, wrapped safely in CDATA
- Output path defaults to a {repo_name}.html file in the system temp directory if -o/--out is not provided
- Option to suppress browser opening via --no-open
- Progress/status messages printed to stderr

## Usage details
- Human view shows header, directory tree, a table of contents, and file sections with syntax highlighting or rendered Markdown.
- LLM view presents a large read-only textarea containing the CXML bundle with a numbered list of documents and their sources.
- The tool prints progress to stderr and cleans up the temporary clone automatically.

## License

Apache-2.0

