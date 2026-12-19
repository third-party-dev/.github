# Third Party Dev

A utility library.

## Projects

**docpub** - Documentation pipeline that takes HTML, Markdown, and Code references in a manifest and outputs the result into paged website, single website, PDF, info, man. Pandoc, typst, and other tools didn't "do it all" while permitting clean human authored content, docpub does.

**[tmux-sidebar](https://github.com/third-party-dev/tmux-sidebar)** - A sidebar for managing tmux sessions, windows, and panes. The reality is that I find myself creating dozens of windows in tmux that I forget are there because the horizontal window list in the status line only fits like 3 windows. I took a note from firefox/zen's where they list tabs horizontally and applied it to tmux. I've added panes for completeness, but the real value is in being able to click a session or window and have it updated in the "Work Area". It works by nesting tmux inside of tmux. Outer tmux manages the sidebar, allowing the session and window changes without losing the sidebar. The tool comes as a rust binary for snappiness and safety or a shell script for portability.

**[flathead](https://github.com/third-party-dev/flathead)** - Static executable that reads trailer data in its own file. The data can be binary executables, scripts, or data. The binary executables and scripts are run like applets straight from the flathead file. busybox has been made a first class embedding. When you embed busybox into flathead, it will automatically map all busybox applets to flathead as a subcommand and automatically infer that applet if the symlink is named that applet. The primary use case for flathead is to quickly push a single binary file to a VPS that can setup an application or system independent of the local package manager. In fact, flathead comes with a script that will deploy itself over ssh (not to be confused with scp or sftp, but ssh!).

**[code-gty](https://github.com/third-party-dev/code-gty)** - libghostty based terminal that primarily exists as a VSCodium/VSCode/code-server terminal replacement. It operates as a web view, is completely dock-able, and works with a massive amount of terminal control sequences that ghostty avoids. I've additionally developed the terminal as a standalone terminal that works through a local Linux, Windows, and MacOS web viewers (not a browser). That allows the terminal to run with or without VScode on any desktop. I've been using code-gty as a daily driver in VSCode since version 0.3.0.

**[apkd](https://github.com/crazychenz/apkd)** - APK analysis tool that assists with instrumentation of APKs and utilizes JDB and Frida to instrument running APKs in emulation or on real hardware for deeper analysis than typically considered. For example, one of apkd's super powers is the ability to read the raw memory of Java object instances used in the APK at execution.

**[unipath](https://github.com/crazychenz/unipath)** - A new specification (or convention?) and reference implementation that demonstrates the ability to reference any file on any system or media (recursively). If you have a file that was in a zip, that zip in a tar, that tar on a file system, that file system on a partition, that partition on a disk, that disk on a host, there is a unipath that points directly at the original file. Unipath is an array of namespaces, devices, and data expressed as URLs. Disks, tapes, memory are devices. File systems, zip files, etc are namespaces and files or blobs of content are the data. The primary reason for unipath is to be able to express the exact location of any file anywhere in a collection of data across machines and media (as used in pparse and opisar).

**[pparse](https://github.com/third-party-dev/pparse)** - The progressive parser, recursively parses data formats into parse trees while being highly tolerant of partial data. Primarily a python library. I intend on developing a native version once an original proof on concept is closer to a 1.0.0 release.

**[yannt](https://github.com/third-party-dev/yannt)** - Yet Another Neural Network Tool, for static analysis of AI artifacts (e.g. models). While tools like Netron provide visualizations of model formats, yannt is designed to perform autonomous static analysis of AI artifacts and generate derived information in reports designed for humans or machines.

**izba** - Usermode sandboxing framework for when you need root like access but are on a system you do not control or have the permissions to do what you require (via enterprise one-size fits all mindset).

**[vivarium](https://github.com/crazychenz/vivarium)** - If you compare izba to a container runtime, vivarium would be the compose or orchestration of Izba environments. Vivarium was primarily built to operate as an AI sandbox for unevaluated or potentially malicious agents. By design, agents are stripped of any capability on the system they run on and can only operate on remote systems via MCP. All connections are strictly controlled via MicroVMs and monitored with transparent L2 MitM. Optionally, agents are never aware of their model token and therefore a compromised agent can't have credentials stolen and all attempts are captured.

**opisar** - Recursive file, content, and data indexer across all machines and media. I wanted to be able to know how many places a file of data was duplicated across all my media and machines. Having an index of every file across all media I own would also present a fantastic way to quickly locate older data and allow deduplication of what I imagine is much wasted space.

**[polltail](https://github.com/third-party-dev/polltail)** - VSCode/VScodium extension that acts like `watch` for specific files. VSCode/VSCodium depend on many different cogs to dynamically update files that are modified outside of their editors (often via inotify). When to many things get opened or the IDE has been alive to long, its ability to keep up with file changes deteriorates. The degraded capability is inexcusable when I'm actively monitoring specific files (logs, agent updates, and so forth). Therefore I've developed polltail as an extension in VSCode that will eagerly poll changes in a file so I don't have to worry about VSCode's event based monitoring failing on me.

**[pathway](https://github.com/third-party-dev/pathway)** - Tool for managing $PATH. Primary reason for the tool was that I wanted to implement something semi-useful but across an array of languages to compare their syntaxes and feel. (Very incomplete project rendered generally OBE by LLMs).

**[yaml](https://github.com/third-party-dev/yaml)** - Initial project for third-party-dev. Yaml handling library that facilitated additive recursive merging of YAML trees without clobbering. Conversion of YAML to XML and inherently a technique for searching and extracting parts of a large YAML with XPath. Largely OBE by `yq` and many K8s tools that have sense garnered some popularity.


