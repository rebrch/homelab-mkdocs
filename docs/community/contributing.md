# Contribution Guide

We welcome any and all contributions to the Homelab Community guides.

- Make suggestions or report problems via [GitHub issues](https://github.com/HomelabCommunity/guides-mkdocs/issues)
- Contribute guides or give feedback on [open pull requests](https://github.com/HomelabCommunity/guides-mkdocs/pulls)
- Ask questions on [Discord](https://discord.gg/homelab)

## How to Contribute

- All changes to this website are managed through GitHub pull requests, so you'll need a [GitHub account](https://github.com/) to contribute.
- You can suggest an edit to any page with the **Edit on HomelabCommunity/guides-mkdocs** link at the top right of the page.
- To create a new page, you can use the [GitHub browser interface](https://github.com/HomelabCommunity/guides-mkdocs); the content is in `docs`.
    - Please read about [the site layout](#site-layout) before creating a new page.

## Working locally

The site is built with [MkDocs](https://www.mkdocs.org/) using its built-in [ReadTheDocs theme](https://www.mkdocs.org/user-guide/choosing-your-theme/#readthedocs), with a dark stylesheet on top (`docs/css/rtd-dark.css`). You need Python 3.11 or newer; Cloudflare Pages builds the site with Python 3.13, set in `.python-version`.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

`mkdocs serve` runs a local preview at <http://127.0.0.1:8000> that reloads as you edit. This is especially useful when you're working with changes that involve links or navigation. Before opening a pull request, run `.venv/bin/mkdocs build --strict`: it fails on warnings such as broken links. Pages missing from `nav` are only listed as `INFO`, so check that list too.

`requirements.txt` pins every package, so local builds match the live site. It includes `mkdocs-material` even though Material isn't the theme: the emoji settings in `mkdocs.yml` use its helpers. Leave it in unless you remove those settings too.

## Site layout

### Navigation follows folders

- The sidebar is defined in the `nav` section of `mkdocs.yml`. A new page doesn't appear in the menu until it's added there.
    - [How to configure navigation](https://www.mkdocs.org/user-guide/writing-your-docs/#configure-pages-and-navigation)
- Groups in the sidebar mirror the folders under `docs/`. A page at `docs/<Section>/<group>/page.md` goes under a `<group>:` entry inside `<Section>:`. For example, `docs/Hardware/Memory/dimm-types.md` sits under **Hardware → Memory**, and `docs/Cloudflare/dns/ddns-with-curl.md` under **Cloudflare → DNS**. Labels can be friendlier than folder names (the `Automation/` folder is labelled "Automation & Orchestration").
- Community is the one exception: its pages are picked by hand.
- Sections are listed alphabetically after Community.
- Images go in `docs/img/`. Link them with a path relative to your page, such as `../../img/name.png` from a page two folders deep.

### Topics on the Welcome page

Sections don't have their own introduction pages. Instead, the [Welcome page](../index.md) has a **Topics** list with one short description per section, linked to its first guide. Sections without guides yet are listed as *coming soon*.

- **Adding a guide to an existing section:** put it in the right folder and add it to `nav`. If it's the section's first guide, link the section's Topics entry to it and drop the *coming soon* mark.
- **Adding a new section:** create its folder, add it to `nav`, and add a Topics entry with a one-line description, in alphabetical order.
- **A group with no guides yet:** give it a placeholder page labelled "Coming soon" in `nav`. Copy `docs/Cloudflare/zero-trust/index.md` and change the title and description.

### Notes and warnings

Use admonitions for callouts. The site styles `note`, `info`, `tip` and `warning`:

```markdown
!!! note
    Indented text inside the note. `Code` works here too.
```

### Moving or renaming a page

A page's URL comes from its path, so moving it breaks existing links. Add a line to `docs/_redirects` (old path, new path, `301`) so old links keep working. Copy one of the existing lines as a starting point.
