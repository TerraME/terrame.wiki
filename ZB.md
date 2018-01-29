# Configuring ZeroBrane
_Pedro R. Andrade, R. Avancini_

**This tutorial is under development and works with TerraME version 2.0.0-RC6-dev or greater.**

This tutorial describes how to configure ZeroBrane to run TerraME. Before starting, _**make sure that ZeroBrane is closed**_.

## Choose your Operational System

* **<a href="#Windows">Windows</a>**
* **<a href="#Linux">Linux</a>**
* **<a href="#Mac">Mac</a>**

<a name='Windows'></a>
## Windows

1. Run ZeroBrane. Create a new file and write

```lua
os.execute("c:/terrame/bin/terrame -zb")
```

If TerraME was installed in another directory, use the correct path. Save the file giving it a name. Click in `Run`, as shown below:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/ZeroBrane/win-zb-command.png">
</p>

2. If everything works properly, you will get the message below. Otherwise, please follow the instructions shown in the error messages.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/ZeroBrane/win-successfully-configured.png">
</p>

<a name='Linux'></a>
## Linux

Just run

```
terrame -zb
```

from a terminal using the same user you will run ZeroBrane.

<a name='Mac'></a>
## Mac

1. Open a terminal. To do so, first run `Lunchpad`:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/ZeroBrane/mac-run-lunchpad.png">
</p>

then click in `Other`:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/ZeroBrane/mac-lunchpad.png">
</p>

and finally click in `Terminal`:

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/ZeroBrane/mac-terminal.png">
</p>

2. Type `terrame -zb` in the terminal and then click `<Enter>`.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/ZeroBrane/mac-terminal-command.png">
</p>


3. If everything works properly, you will get the message below. Otherwise, please follow the instructions shown in the error messages.

<p align="center">
<img src="https://github.com/TerraME/docs-terrame/raw/master/ZeroBrane/mac-installed.png">
</p>