# Contribution Guide

We welcome any and all contributions to the Homelab Community guides.

- Make suggestions or report problems via [GitHub issues](https://github.com/HomelabCommunity/guides-mkdocs/issues)
- Contribute guides or give feedback on [open pull requests](https://github.com/HomelabCommunity/guides-mkdocs/pulls)
- Ask questions on [Discord](https://discord.gg/homelab)

## How to Contribute

- All changes to this website are managed through GitHub pull requests, so you'll need a [GitHub account](https://github.com/) to contribute.
- You can suggest an edit directly via the edit button (pencil icon) at the top right of each page.
- To create a new page, you can use the [GitHub browser interface](https://github.com/HomelabCommunity/guides-mkdocs); the content is in `docs`.
    - Please read about [the navigation](#navigation) before creating a new page.
- If you want to clone the repository and work locally, this site is built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). You need Python 3.11 or newer (Cloudflare Pages builds the site with Python 3.13, set in `.python-version`):

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

`mkdocs serve` runs a local preview at <http://127.0.0.1:8000> that reloads as you edit. This is especially useful when you're working with changes that involve links or navigation. Before opening a pull request, run `.venv/bin/mkdocs build --strict`: it fails on warnings such as broken links. Pages missing from `nav` are only listed as `INFO`, so check that list too.

### Navigation

- The navigation is defined in the `nav` section of `mkdocs.yml`. A new page doesn't appear in the menu until it's added there.
    - [How to configure navigation](https://www.mkdocs.org/user-guide/writing-your-docs/#configure-pages-and-navigation)
- Put pages in a folder for their topic under `docs/` (for example `docs/Automation/Docker/`) and images in `docs/img/`.

### Sections

Each top-level section except Community has an introduction page at `docs/<Section>/index.md` with the same layout: a title, a short description, and a `## Guides` list. Sections without guides show a shared "Coming soon" note, kept in `includes/coming-soon.md` and pulled in with:

```text
;--8<-- "coming-soon.md"
```

When you add the first guide to a section, replace that line with a link to your guide. To add a new section, copy an existing `index.md` into a new folder and add the section to `nav` in `mkdocs.yml`; topic sections are listed alphabetically after Community.
