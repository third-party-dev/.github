# Third Party Dev

A utility library: small, sharp tools for documentation, terminals, reverse engineering, data, and safe AI agent execution.

## Projects

### Documentation Publishing

#### [**docpub**](https://github.com/third-party-dev/docpub)
*One manifest in, every documentation format out.*

- **What:** A documentation pipeline. A manifest references HTML, Markdown, and code files. docpub renders them as a paged website, a single-page website, PDF, info, man pages, or llms-full.txt.
- **Why:** Pandoc, Typst, and similar tools each cover part of this. None of them did it all while keeping the source content clean and easy for a human to write. docpub does.

### Terminal & Editor Tooling

#### [tmux-sidebar](https://github.com/third-party-dev/tmux-sidebar)
*A vertical tab list for tmux sessions, windows, and panes.*

- **Problem:** I kept creating dozens of tmux windows and forgetting them, because the status line only fits about three.
- **Solution:** A sidebar, borrowed from the vertical tabs in Firefox and Zen. Panes are listed for completeness. The real value is clicking a session or window to load it in the "Work Area."
- **How it works:** It nests tmux inside tmux. The outer instance owns the sidebar, so you can switch sessions and windows without losing it.
- **Builds:** Rust binary (fast, safe) or shell script (portable).

#### [code-gty](https://github.com/third-party-dev/code-gty)
*A libghostty-based terminal that replaces the built-in terminal in VSCode.*

- **Works in:** IDEs: VSCodium, VSCode, and code-server.
- **Features:** A fully dock-able web view. It supports many control sequences that Ghostty omits.
- **Standalone:** Runs on Linux, Windows, and macOS through a native web viewer, with no browser needed.
- **Status:** My daily driver in VSCode since v0.3.0.

#### [polltail](https://github.com/third-party-dev/polltail)
*`watch` for specific files, as a VS Code/VSCodium extension.*

- **Problem:** VS Code and VSCodium rely on event-based file watching (inotify in Linux) to pick up changes made outside the editor. After the IDE has been open a long time, or has too many files open, that watching falls behind. That's a problem when I'm monitoring logs, agent output, or other frequently changing files.
- **Solution:** polltail periodically polls the files I choose at a fixed time interval. It doesn't depend on file-system events, so it keeps up when VS Code's own watching doesn't.

### Binaries & Deployment

#### [flathead](https://github.com/third-party-dev/flathead)
*A static executable that carries its own payload and runs it.*

- **How it works:** Flathead reads trailer data appended to its own file. The trailer can hold binaries, scripts, or plain data. Flathead runs the binaries and scripts like applets, straight from itself.
- **Busybox:** A first-class embed. Flathead maps every busybox applet to a subcommand. It also runs the matching applet when invoked through a symlink named after one.
- **Main use case:** Push one file to a VPS to set up an application or system without the local package manager. A bundled script deploys it over plain ssh, with no scp or sftp.
  - [**flathead-olivetin**](https://github.com/third-party-dev/flathead-olivetin) - [OliveTin](https://www.olivetin.app/) Use Case
  - [**flathead-caddy**](https://github.com/third-party-dev/flathead-caddy) - [Caddy](https://caddyserver.com/) Use Case w/ new `svc` subcommand.
### Analysis & Parsing

#### [apkd](https://github.com/crazychenz/apkd)
*Dynamic analysis of Android APKs.*

- **How it works:** It uses JDB (the Java debugger) and Frida to instrument an APK while it runs, on an emulator or a physical device.
- **Why it matters:** You get a much deeper view of runtime behavior than static analysis or basic debugging gives.
- **Example:** apkd can read the raw memory of live Java object instances while the app executes. You see an object's actual contents, such as decrypted strings, keys, or internal state, instead of only what the decompiled code suggests.

#### [pparse](https://github.com/third-party-dev/pparse)
*A progressive parser that tolerates partial or incomplete data.*

- **What:** Recursively turns data formats into parse trees.
- **Key property:** It still produces useful output when the input is truncated or damaged.
- **Status:** A Python library today. A native version is planned once the proof of concept is closer to 1.0.0.

#### [yannt](https://github.com/third-party-dev/yannt) (Yet Another Neural Network Tool)
*Static analysis of AI artifacts such as models.*

- **Comparison:** Other tools visualize model formats. yannt analyzes artifacts.
- **Output:** Reports for humans or machines.

### Data & Storage

#### [unipath](https://github.com/crazychenz/unipath)
*A precise address for any file, wherever it lives.*

- **What:** A specification (or convention) with a reference implementation. It expresses the exact location of any file in a collection of data spread across machines and media.
- **Structure:** A unipath is an array of URLs, one per layer. Each URL is one of three kinds:
  - **Device:** a disk, tape, or memory
  - **Namespace:** a filesystem, zip file, or similar container
  - **Data:** a file or blob of content
- **Nesting:** Layers can nest to any depth. Take a file in a zip, in a tar, on a filesystem, on a partition, on a disk, on a host. One unipath points directly at that file.

#### opisar
*An index of every file I own, across all machines and media.*

- **What:** A recursive file, content, and data indexer.
- **Motivation:** I wanted to know how many places a piece of data is duplicated across all my media and machines.
- **Payoff:**
  - Quickly locate older data.
  - Deduplicate what I imagine is a lot of wasted space.

### Sandboxing & Agent Safety

#### izba
*A user-mode sandbox, like a container runtime that needs no privileges.*

- **What:** Gives you root-like control on machines where you lack admin rights, such as locked-down enterprise systems.
- **Key property:** No privileged setup is needed.

#### [vivarium](https://github.com/crazychenz/vivarium)
*Compose for izba: runs untrusted or potentially malicious AI agents safely.*

- **What:** Orchestrates multiple izba environments, much as Compose does for containers.
- **Safeguards:**
  - **No host access:** Agents have no capabilities on the machine they run on. They can only act on remote systems through MCP.
  - **Monitored network:** All connections go through MicroVMs and are inspected by a transparent L2 man-in-the-middle proxy.
  - **Optional token hiding:** The agent never sees its model API token. A compromised agent can't steal credentials, and every attempt is logged.

### Project Archive

*Older projects, kept for reference.*

#### [pathway](https://github.com/third-party-dev/pathway)
*A tool for managing `$PATH`.*

- **Real purpose:** A semi-useful program to implement across many languages, so I could compare their syntax and feel.
- **Status:** Very incomplete. Overtaken by events (OBE) now that LLMs exist.

#### [yaml](https://github.com/third-party-dev/yaml)
*The first third-party-dev project: a YAML handling library.*

- **Merging:** Additive, recursive merging of YAML trees without clobbering.
- **XML conversion:** Converts YAML to XML. This also gives a way to search and extract parts of a large YAML file with XPath.
- **Status:** Largely overtaken by events (OBE) by `yq` and many K8s tools, which have since gained popularity.
