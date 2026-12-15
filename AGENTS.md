# AGENTS.md

Guidance for AI coding agents (and humans) working on the **Open-Source IS-IS Configuration Labs** repository. The labs are published at <https://isis.bgplabs.net/>; the upstream repository is <https://github.com/bgplab/isis>.

## What this repository is

A collection of hands-on IS-IS lab exercises. Each lab consists of:

1. A **[netlab](https://netlab.tools/) topology** (`<category>/<lab>/topology.yml`) that builds the lab and preconfigures the external routers (usually FRRouting).
2. Optional **validation tests** (`validate.yml`) run with `netlab validate`.
3. Optional **custom configuration templates** (`*.j2`) for the lab devices.
4. A **lab description** in `docs/<category>/<lab>.md`, rendered into the website with MkDocs.

There is no application code to build; the "code" is YAML topologies, Jinja2 templates, a few netlab plugins (Python), and Markdown documentation.

## Repository layout

| Path | Contents |
|------|----------|
| `basic/`, `feature/`, `advanced/` | Lab directories, grouped by category. One directory per lab (e.g., `basic/1-simple-ipv4/`). `advanced/1-…` to `advanced/9-…` are advanced labs; `advanced/10-…` and higher are the "challenge" labs (SR-MPLS, TI-LFA, Flexible Algorithms). |
| `docs/` | MkDocs source. `docs/<category>/<lab>.md` is the lab description; `docs/<category>/*.png` are topology diagrams and validation screenshots; `docs/basic/index.md` is the overview of the basic labs (there are no overview pages for `feature` and `advanced`). |
| `docs/index.md`, `docs/3-upcoming.md`, `docs/99-about.md` | Site home page (the list of all labs), planned labs, and project history. |
| `docs/1-setup.md`, `docs/4-codespaces.md`, `docs/img/` | Installation and GitHub Codespaces instructions (and their screenshots). |
| `defaults.yml` | Project-wide netlab defaults pulled in by every topology (`defaults.sources.extra`): default device (`frr`), provider (`clab`), external-router device, plugin search path. |
| `defaults-ipv6.yml` | Extra defaults (IPv6 addressing pools) used by the dual-stack labs (`basic/5-ipv6`, `feature/5-drain`, `feature/8-bfd`). |
| `plugin/` | Project netlab plugins: `check_validate` (removes validation tests when the netlab release is older than `_validate_version`), `check_isis_type` (warns when link-level `isis.type` needs a newer netlab release), `check_static` (warns when a device can't configure static routes). |
| `_template/` | Starting point for a new lab: `topology.yml`, `validate.yml`, `README.md`, and `index.md` (docs page skeleton). The files describe the most common lab setup (student configures RTR, preconfigured X1 and X2) and include commented-out optional elements. |
| `mkdocs.yml` | Site configuration and **explicit navigation**; also enables the `llms.txt` hook (see below). |
| `_mkdocs_theme/` | Git submodule (`../mkdocs-theme.git`) with the custom MkDocs theme, shared with the other bgplabs.net sites. |
| `_html/` | Generated site output (git-ignored). Never edit it. |
| `.devcontainer/` | GitHub Codespaces definition (netlab devcontainer image). |

Some labs carry extra files in their directory: lab-local plugins (`advanced/11-ti-lfa/enable_sr.py`), helper scripts (`feature/8-bfd/up.sh`, `down.sh`), custom configuration templates (`feature/3-md5/isis_md5/`, `advanced/12-delay/flex-algo/`), overrides of netlab module templates (`feature/3-md5/templates/isis/frr.j2`), or sample device configurations for users not running netlab (`basic/1-simple-ipv4/config/`).

## Installing and using the labs

### Running a lab

Requirements: netlab (25.12.03 or later; recent release recommended — many labs set a higher `version:`), plus Docker/containerlab (default provider `clab`) or libvirt/VirtualBox. See `docs/1-setup.md`.

```bash
cd basic/1-simple-ipv4    # any lab directory
netlab up                 # build the lab (prints a lab-specific message)
netlab connect rtr        # log into your router
netlab validate           # run automated checks (if validate.yml exists)
netlab down               # tear the lab down
```

- Change the device under test or the external-router device in `defaults.yml` (`device:`, `groups.external.device:`) or with netlab user defaults (`netlab defaults`)/environment variables — not in individual labs.
- GitHub Codespaces: open the repo in a codespace (`.devcontainer/devcontainer.json`); only container-based devices work there.

### Building the documentation site

```bash
git submodule update --init          # fetch _mkdocs_theme
python3 -m venv .venv && . .venv/bin/activate
pip install mkdocs mkdocs-include-dir-to-nav
mkdocs serve                         # live preview at http://127.0.0.1:8000
mkdocs build                         # writes the site to _html/
```

The `_mkdocs_theme/hooks/llmstxt.py` hook (enabled in `mkdocs.yml`) publishes the Markdown source of every page next to its HTML page, adds a `<link rel="alternate" type="text/markdown">` to every page, and generates `/llms.txt` from the navigation. Its settings are in `extra.llmstxt` in `mkdocs.yml`; the "Upcoming" nav section is listed as optional. A page's description in `llms.txt` is its first top-level paragraph, so start every page with a paragraph that summarizes it.

### Checks

`.pre-commit-config.yaml` runs `yamllint` (config in `.yamllint`: 120-char lines, non-indented sequences, `truthy` disabled). Run it manually before proposing changes:

```bash
yamllint $(git ls-files '*.yml')
```

If you have netlab installed, also run `netlab create` (or `netlab up`) in the lab directory you changed to make sure the topology still transforms without errors. Run `mkdocs build` after changing documentation or `mkdocs.yml` and check for warnings (broken links, pages missing from the navigation).

## Creating a new lab

Labs are identified by `<category>/<id>-<slug>`, where `<id>` is a number (`basic/7-unnumbered`, `feature/8-bfd`, `advanced/12-delay`). Pick the next free number in the category; challenge-style labs in `advanced` use numbers starting at 10.

1. **Lab directory** — copy the template:
   ```bash
   mkdir feature/9-newlab
   cp _template/topology.yml _template/validate.yml _template/README.md feature/9-newlab/
   ```
   The template files describe the most common lab setup; uncomment the optional elements you need and remove the rest. Recent labs (`basic/1-simple-ipv4`, `feature/7-redistribute`, `advanced/12-delay`) are good references for other setups.
2. **`topology.yml`**:
   - First line: a comment with the lab title (must match the docs title).
   - `defaults.sources.extra: [ ../../defaults.yml ]` (add `../../defaults-ipv6.yml` for dual-stack labs).
   - `version:` — the minimum netlab release the lab needs (25.12.03 or later). Quote the value: unquoted, YAML reads `26.10` as the float `26.1`.
   - `plugin: [ check_validate, ... ]` when the lab has validation tests; add `check_isis_type`, `check_static`, or netlab plugins as needed.
   - `_include: [ validate.yml ]` when you have validation tests; add a quoted `_validate_version:` only when the tests need a newer netlab release than the lab.
   - `isis.area` / `isis.type` set globally; per-node or per-link overrides as needed.
   - `groups.external.members` — the routers the student does **not** configure (preconfigured by netlab, `module: [ isis ]` on the group). In labs where the student configures IS-IS from scratch, the device under test (usually `rtr`) has no IS-IS module, but FRRouting still needs `frr.daemons: [ isisd ]` to start the IS-IS daemon.
   - Use **netlab features** (`isis.*` attributes, `frr.daemons`) instead of custom configuration templates whenever possible.
   - Custom device config goes into `<name>/<device>.j2` or `<name>/<node>.<device>.j2` inside the lab directory and is referenced with `config: [ <name> ]` on the node or group.
   - `message:` — tells the user the lab is ready and which node to connect to.
   - Don't use the top-level topology `name:` attribute in new labs (older labs still have it; the newer ones don't). Link-level `name:` attributes (link descriptions) are fine. Don't use symlinks.
3. **`validate.yml`** — tests run from the external routers using netlab validation plugins (`isis_neighbor`, `isis_prefix`, `ping`, …). Restrict tests to devices that support them (`devices: [ frr ]`). Reference addresses through the topology (`nodes.x1.loopback.ipv4`), not as literal prefixes.
4. **`README.md`** — `# <Title>`, a sentence linking to `../../docs/<category>/<lab>.md`, and the topology diagram (`![Lab topology](../../docs/<category>/topology-<slug>.png)`; see `basic/1-simple-ipv4/README.md`).
5. **Docs page `docs/<category>/<lab>.md`** — copy `_template/index.md`, replace the placeholders, and remove the HTML comments and the optional sections you don't need. The page structure (references: `docs/basic/1-simple-ipv4.md`, `docs/feature/5-drain.md`):
   - `# Title`, optional author byline (`By [Name](url)` followed by `{.author-byline }`), introduction, `![Lab topology](topology-<slug>.png)`
   - `## Device Requirements`
   - `## Starting the Lab` (own infrastructure or GitHub Codespaces; change directory; `netlab up`; `netlab connect`)
   - Optional `## The Problem` / `## Existing Device Configuration`
   - `## Configuration Tasks`
   - `## Validation` (`netlab validate` screenshot, then sample `show` printouts)
   - Optional background section (e.g., `## Background Information {#bg}`)
   - `**Next:**` link when the lab is part of a sequence
   - `## Reference Information` (`### Lab Wiring` and `### Lab Addressing` tables, derived from `netlab report`/`netlab create` output)
6. **Images** — put `topology-<slug>.png` and `validate-<slug>.png` next to the docs page.
7. **Register the lab** — a lab doesn't appear on the site until it is linked:
   - `mkdocs.yml` `nav:` (in the right section),
   - the lab list in `docs/index.md` (new labs are marked with `<!--new-->` until they are announced on the ipSpace.net blog),
   - `docs/basic/index.md` for `basic` labs,
   - the top-level `README.md` lab list (links use the lab directory, e.g. `feature/1-passive`),
   - remove it from `docs/3-upcoming.md` if it was listed there.
   Unfinished labs go into the "Upcoming" nav section with the "still under development" tip from `_template/index.md`.

## Writing style

- American English, second person ("you'll configure…"), concise.
- _netlab_ in italics; commands in **bold** within prose (**netlab up**), file names and paths in `code`.
- Node names are lowercase in commands (`netlab connect rtr`) and uppercase in prose (RTR, X1).
- MkDocs extensions available: footnotes, abbreviations, admonitions (`!!! Tip`, `!!! Warning`), `def_list`, `attr_list` (`{#anchor}`, `{ .code-caption }` before a printout), `sane_lists`, `smarty`, `nl2br`.
- Printouts in fenced code blocks, usually taken from FRRouting or Arista EOS.
- Keep titles consistent across the topology comment, the lab README, the docs page, `mkdocs.yml`, and the index pages. Capitalize titles and headings according to the Chicago Manual of Style (18th edition): capitalize the first and last words and all major words; lowercase articles (a, an, the), coordinating conjunctions (and, but, for, or, nor), *to* and *as*, and prepositions of four or fewer letters (in, into, on, over, with); capitalize longer prepositions (Across, Between, Through) and both parts of hyphenated words (Intra-Area, LLA-Only); for example, "Running IS-IS over Unnumbered Interfaces" and "Suboptimal IS-IS Intra-Area Routing". Index-page list items that continue a sentence ("you'll learn how to: [establish an EBGP session](...)") are not titles.

## Things to avoid

- Don't commit solutions: `*.solution.*`, `solution/`, `solved/` are git-ignored on purpose.
- Don't commit netlab-generated files (`clab.yml`, `Vagrantfile`, `hosts.yml`, `ansible.cfg`, `group_vars/`, `host_vars/`, `node_files/`, `netlab.snapshot.pickle`).
- Don't edit `_html/` or the `_mkdocs_theme` submodule (theme changes belong in the theme repository).
- Don't change `defaults.yml` device/provider settings as part of a content change.
