# NerdGram1337

![NerdGram: if it isn't diagrammed, it's just a rumor. Code-first network diagrams in Mermaid, local, versioned, and fed by your real data.](images/nerdgram-banner.png)

NerdGram1337 is a free, open-source, local-first app for network diagrams in [Mermaid](https://mermaid.js.org/). You edit a diagram, preview it live, and keep it as a real `.mmd` file on disk. Generate a diagram from CSV, JSON, network JSON, CDP and LLDP, a routing table, or ARP and MAC tables you already have, and keep hand edits outside the generated block. There is no account, no hosted service, and no paywall.

I built it for myself, to take the friction out of creating and maintaining accurate network diagrams.

## Why Mermaid

Most diagram tools store geometry: boxes at coordinates, lines between them. The meaning lives in the head of whoever drew it, which is why those diagrams rot, and why automating them means reverse-engineering intent from pixels.

Mermaid inverts that. The source is the model: nodes, edges, and labels as plain text. It diffs, it versions, it generates. And in practice, most Mermaid is not hand-typed like a visual drawing. It is emitted by scripts, documentation pipelines, and agents. NerdGram1337 is built for that reality. The editor is there when you want to think visually, but everything the editor can do, a script can do too, through the [Automation API](Automation-API), the [command-line tool](Command-Line-Tool), and the [MCP server](MCP-Server).

Generating a diagram is the easy part now. The hard part is knowing the diagram is still true: that it agrees with your cable maps, rack elevations, and circuit inventories, and that you can see what changed. That is where NerdGram1337 puts its weight. The editor gets you started; the checks are what make it infrastructure.

![Editor open on NetworkMap, with the live preview](https://raw.githubusercontent.com/NetworkNerd1337/NerdGram1337/main/docs/images/editor.png)

Current release: **v3.5.3 "Lodestar"** (2026-12-24). MIT licensed, © Ryan Thomas Huff.

## Quick start

Docker is the install to use when you want the app:

```bash
docker pull ghcr.io/networknerd1337/nerdgram1337:latest
docker run -d \
  --name nerdgram1337 \
  --restart unless-stopped \
  -p 127.0.0.1:8787:8787 \
  -e NERDGRAM_DATA_DIR=/data \
  -e NERDGRAM_INSTALL=docker \
  -e NERDGRAM_INSTALL_HINT=run \
  -v nerdgram-data:/data \
  ghcr.io/networknerd1337/nerdgram1337:latest
```

Open [http://127.0.0.1:8787](http://127.0.0.1:8787). Compose, Node.js, and publishing on a LAN are in [Install](Install).

The `nerdgram` command-line client is on npm: `npm install -g nerdgram1337`. It talks to a running NerdGram server. See [Command-line tool](Command-Line-Tool).

## Documentation

### Get started

- [Install](Install). Run NerdGram with Docker, or with Node.js on the machine.
- [Features](Features). The dashboard, the editor, previews, cable maps, Config explorer, and the rest of the app.
- [FAQ](FAQ). Short answers to the questions that come up first, with a link to the page that has the detail.

### Use it

- [Generate from data](Generate-from-Data). A CSV, JSON, network JSON, routing table, or ARP and MAC paste can build the diagram.
- [Translators](Translators). A saved export from a tool like NetBox or LibreNMS becomes network JSON. The command does not log in to anything.
- [Design exports](Design-Exports). A diagram and its network JSON can be written as a pyATS testbed, a lab file, or an inventory. Credentials are placeholders.
- [Data and backups](Data-and-Backups). Where your library is, and how to keep and restore copies of it.
- [Git sync](GitHub-Sync). Keep a copy of the library in a repository you own, on GitHub or another Git server. It is off until you connect it.
- [Team use](Team-Use). One instance on the LAN, or several instances on one shared library. There are no accounts.

### Automate

- [Automation API](Automation-API). `/api/v1` is for scripts, CI, and other tools.
- [MCP server](MCP-Server). `/mcp` and `nerdgram mcp` let an MCP client use the same tools. The setups are under [Use cases](MCP-Server#use-cases).
- [Command-line tool](Command-Line-Tool). `nerdgram` is the command-line client for NerdGram1337.
- [Schema compatibility](Schema-Compatibility). Network JSON stays on schemaVersion 1 when a change only adds optional fields, and moves to 2 when a field's meaning changes.

### Operate

- [Configuration](Configuration). Environment variables and the bind address.
- [Security model](Security-Model). NerdGram1337 is a local, single-user personal tool.
- [Upgrading](Upgrading). Stop the app before you replace it.
- [Troubleshooting](Troubleshooting). Common startup, port, and network problems.

### Project

- [Versioning and releases](Versioning-and-Releases). Releases are semantic versions: `vX.Y.Z`, three numbers with no prerelease suffix.
- [Roadmap](Roadmap). 3.5.3 Lodestar is the current release, a maintenance release on the 3.5 line. 3.5.0 moved the diagram engine to Mermaid 13. 3.5.2 is the previous release. Future ideas at the end are not committed.
- [Developing](Developing). The project folders, the npm scripts, and what CI runs.

## Links

- Website: [nerdgram1337.com](https://nerdgram1337.com)
- Repository: [github.com/NetworkNerd1337/NerdGram1337](https://github.com/NetworkNerd1337/NerdGram1337)
- Questions and ideas: [Discussions](https://github.com/NetworkNerd1337/NerdGram1337/discussions)
- Bugs and feature requests: [Issues](https://github.com/NetworkNerd1337/NerdGram1337/issues)
