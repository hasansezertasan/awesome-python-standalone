<!-- markdownlint-disable -->
<h1 align="center">
    awesome-python-standalone
    <br>
</h1>

<p align="center">
    <strong>🏆&nbsp; A ranked list of awesome projects. Updated weekly.</strong>
</p>

<p align="center">
    <a href="https://best-of.org" title="Best-of Badge"><img src="http://bit.ly/3o3EHNN"></a>
    <a href="#Contents" title="Project Count"><img src="https://img.shields.io/badge/projects-56-blue.svg?color=5ac4bf"></a>
    <a href="#Contribution" title="Contributions are welcome"><img src="https://img.shields.io/badge/contributions-welcome-green.svg"></a>
    <a href="https://github.com/hasansezertasan/awesome-python-standalone/releases" title="Best-of Updates"><img src="https://img.shields.io/github/release-date/hasansezertasan/awesome-python-standalone?color=green&label=updated"></a>
</p>

This curated list contains 56 awesome open-source projects with a total of 120K stars grouped into 5 categories. All projects are ranked by a project-quality score, which is calculated based on various metrics automatically collected from GitHub and different package managers. If you like to add or update projects, feel free to open an [issue](https://github.com/hasansezertasan/awesome-python-standalone/issues/new/choose), submit a [pull request](https://github.com/hasansezertasan/awesome-python-standalone/pulls), or directly edit the [projects.yaml](https://github.com/hasansezertasan/awesome-python-standalone/edit/main/projects.yaml). Contributions are very welcome!

## What is a standalone Python application?

A **standalone Python application** runs on an end user's machine without asking them to install Python or any dependencies first. Instead of "set up a virtual environment, `pip install`, and hope the right interpreter is on the `PATH`," you hand over a single executable, archive, or installer that just works.

The tools below take different routes to get there — bundling the interpreter, downloading it on first run, or compiling to native code — each trading off artifact size, build time, and whether the target needs an internet connection or a pre-installed Python.

> 🧙‍♂️  Discover other [best-of lists](https://best-of.org) or [create your own](https://github.com/best-of-lists/best-of/blob/main/create-best-of-list.md).

## Contents

- [Launchers](#launchers) _3 projects_
- [Freezers](#freezers) _26 projects_
- [Compilers](#compilers) _5 projects_
- [Zipapps](#zipapps) _4 projects_
- [Miscellaneous](#miscellaneous) _14 projects_
- [Others](#others) _4 projects_

## Explanation
- 🥇🥈🥉&nbsp; Combined project-quality score
- ⭐️&nbsp; Star count from GitHub
- 🐣&nbsp; New project _(less than 6 months old)_
- 💤&nbsp; Inactive project _(6 months no activity)_
- 💀&nbsp; Dead project _(10000 months no activity)_
- 📈📉&nbsp; Project is trending up or down
- ➕&nbsp; Project was recently added
- ❗️&nbsp; Warning _(e.g. missing/risky license)_
- 👨‍💻&nbsp; Contributors count from GitHub
- 🔀&nbsp; Fork count from GitHub
- 📋&nbsp; Issue count from GitHub
- ⏱️&nbsp; Last update timestamp on package manager
- 📥&nbsp; Download count from package manager
- 📦&nbsp; Number of dependent projects
- <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" style="display:inline;" width="13" height="13">&nbsp; Written in C
- <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13">&nbsp; Written in Python
- <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" style="display:inline;" width="13" height="13">&nbsp; Written in Rust
- <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" style="display:inline;" width="13" height="13">&nbsp; Written in C++
- <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original-wordmark.svg" style="display:inline;" width="13" height="13">&nbsp; Written in Go

<br>

## Launchers

<a href="#contents"><img align="right" width="15" height="15" src="https://git.io/JtehR" alt="Back to top"></a>

_Small bootstrap binaries that download Python and dependencies on first run (typically via uv). Tiny artifact, but requires internet access the first time it runs._

<details><summary><b><a href="https://github.com/ofek/pyapp">pyapp</a></b> (🥇21 ·  ⭐ 2K) - Runtime installer for Python applications. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/ofek/pyapp) (👨‍💻 15 · 🔀 68 · 📥 150K · 📦 63 · 📋 72 - 40% open · ⏱️ 27.10.2026):

	```
	git clone https://github.com/ofek/pyapp
	```
</details>
<details><summary><b><a href="https://github.com/razorblade23/PyCrucible">PyCrucible</a></b> (🥉15 ·  ⭐ 220) - A robust, cross-platform builder and launcher for Python.. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/razorblade23/PyCrucible) (👨‍💻 5 · 🔀 5 · 📥 1.1K · 📦 3 · 📋 38 - 21% open · ⏱️ 30.08.2026):

	```
	git clone https://github.com/razorblade23/PyCrucible
	```
</details>
<details><summary><b><a href="https://github.com/AmadeusITGroup/uvbox">uvbox</a></b> (🥉11 ·  ⭐ 58 · 📈) - Fast, simple and cross-platform Python application packaging. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original-wordmark.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/AmadeusITGroup/uvbox) (👨‍💻 3 · 🔀 2 · 📥 610 · 📋 6 - 33% open · ⏱️ 13.12.2026):

	```
	git clone https://github.com/AmadeusITGroup/uvbox
	```
</details>
<br>

## Freezers

<a href="#contents"><img align="right" width="15" height="15" src="https://git.io/JtehR" alt="Back to top"></a>

_Bundle the Python interpreter and dependencies into a self-contained package. Fully offline, larger artifact, no Python required on the target._

<details><summary><b><a href="https://github.com/pyinstaller/pyinstaller">pyinstaller</a></b> (🥇39 ·  ⭐ 13K) - Freeze (package) Python programs into stand-alone.. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/pyinstaller/pyinstaller) (👨‍💻 510 · 🔀 1.9K · 📥 750K · 📦 95K · 📋 5.6K - 1% open · ⏱️ 14.12.2026):

	```
	git clone https://github.com/pyinstaller/pyinstaller
	```
</details>
<details><summary><b><a href="https://github.com/RustPython/RustPython">RustPython</a></b> (🥇37 ·  ⭐ 23K) - A Python Interpreter written in Rust. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/RustPython/RustPython) (👨‍💻 550 · 🔀 1.5K · 📥 8.8K · 📦 900 · 📋 1.5K - 13% open · ⏱️ 17.12.2026):

	```
	git clone https://github.com/RustPython/RustPython
	```
</details>
<details><summary><b><a href="https://github.com/beeware/briefcase">briefcase</a></b> (🥇31 ·  ⭐ 3.4K) - Tools to support converting a Python project into a standalone.. <code><a href="http://bit.ly/3aKzpTv">BSD-3</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/beeware/briefcase) (👨‍💻 240 · 🔀 560 · 📥 1.8K · 📦 910 · 📋 1.1K - 12% open · ⏱️ 15.12.2026):

	```
	git clone https://github.com/beeware/briefcase
	```
</details>
<details><summary><b><a href="https://github.com/brentvollebregt/auto-py-to-exe">auto-py-to-exe</a></b> (🥈30 ·  ⭐ 5K) - Converts .py to .exe using a simple graphical interface. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/brentvollebregt/auto-py-to-exe) (👨‍💻 43 · 🔀 810 · 📥 32K · 📦 6.5K · 📋 420 - 0% open · ⏱️ 04.12.2026):

	```
	git clone https://github.com/brentvollebregt/auto-py-to-exe
	```
- [PyPi](https://pypi.org/project/auto-py-to-exe) (📥 20K / month):
	```
	pip install auto-py-to-exe
	```
</details>
<details><summary><b><a href="https://github.com/mherrmann/fbs">fbs</a></b> (🥈25 ·  ⭐ 3.9K · 💤) - Create Python GUIs with Qt in minutes. <code><a href="http://bit.ly/2M0xdwT">❗️GPL-3.0</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/mherrmann/fbs) (👨‍💻 14 · 🔀 190 · 📥 25 · 📦 930 · 📋 270 - 24% open · ⏱️ 06.01.2025):

	```
	git clone https://github.com/mherrmann/fbs
	```
- [PyPi](https://pypi.org/project/fbs) (📥 1.9K / month):
	```
	pip install fbs
	```
</details>
<details><summary><b><a href="https://github.com/indygreg/PyOxidizer">PyOxidizer</a></b> (🥈24 ·  ⭐ 6.2K · 💤) - A modern Python application packaging and distribution.. <code><a href="http://bit.ly/3postzC">MPL-2.0</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/indygreg/PyOxidizer) (👨‍💻 54 · 🔀 250 · 📥 44K · 📦 160 · 📋 570 - 58% open · ⏱️ 03.11.2024):

	```
	git clone https://github.com/indygreg/PyOxidizer
	```
</details>
<details><summary><b><a href="https://github.com/py2exe/py2exe">py2exe</a></b> (🥈24 ·  ⭐ 1K) - Create standalone Windows programs from Python code. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" style="display:inline;" width="13" height="13"></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/py2exe/py2exe) (👨‍💻 25 · 🔀 120 · 📥 29K · 📦 2.3K · 📋 190 - 8% open · ⏱️ 06.12.2026):

	```
	git clone https://github.com/py2exe/py2exe
	```
</details>
<details><summary><b><a href="https://github.com/conda/constructor">constructor</a></b> (🥈24 ·  ⭐ 500) - tool for creating installers from conda packages. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/conda/constructor) (👨‍💻 86 · 🔀 180 · 📥 290 · 📦 30 · 📋 470 - 10% open · ⏱️ 17.12.2026):

	```
	git clone https://github.com/conda/constructor
	```
- [PyPi](https://pypi.org/project/constructor) (📥 130 / month):
	```
	pip install constructor
	```
</details>
<details><summary><b><a href="https://github.com/ronaldoussoren/py2app">py2app</a></b> (🥈24 ·  ⭐ 420 · 💤) - py2app is a Python setuptools command which will allow.. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/ronaldoussoren/py2app) (👨‍💻 31 · 🔀 45 · 📦 5.6K · 📋 530 - 39% open · ⏱️ 26.05.2026):

	```
	git clone https://github.com/ronaldoussoren/py2app
	```
- [PyPi](https://pypi.org/project/py2app) (📥 27K / month):
	```
	pip install py2app
	```
</details>
<details><summary><b><a href="https://github.com/marcelotduarte/cx_Freeze">cx_Freeze</a></b> (🥈22 ·  ⭐ 1.6K) - Creates standalone executables from Python scripts with.. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/marcelotduarte/cx_Freeze) (👨‍💻 130 · 🔀 240 · 📋 1.1K - 3% open · ⏱️ 16.12.2026):

	```
	git clone https://github.com/marcelotduarte/cx_Freeze
	```
</details>
<details><summary><b><a href="https://github.com/pytauri/pytauri">PyTauri</a></b> (🥈22 ·  ⭐ 1.4K · 💤) - Tauri binding for Python through Pyo3. <code><a href="http://bit.ly/3nYMfla">Apache-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" style="display:inline;" width="13" height="13"></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/pytauri/pytauri) (👨‍💻 5 · 🔀 31 · 📥 1.1K · 📦 15 · 📋 51 - 27% open · ⏱️ 10.09.2025):

	```
	git clone https://github.com/pytauri/pytauri
	```
- [PyPi](https://pypi.org/project/pytauri) (📥 34K / month):
	```
	pip install pytauri
	```
</details>
<details><summary><b><a href="https://github.com/takluyver/pynsist">pynsist</a></b> (🥉20 ·  ⭐ 990) - Build Windows installers for Python applications. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/takluyver/pynsist) (👨‍💻 32 · 🔀 120 · 📦 260 · 📋 180 - 16% open · ⏱️ 20.08.2026):

	```
	git clone https://github.com/takluyver/pynsist
	```
- [PyPi](https://pypi.org/project/pynsist) (📥 4.8K / month):
	```
	pip install pynsist
	```
</details>
<details><summary><b><a href="https://github.com/JonathonReinhart/staticx">staticx</a></b> (🥉20 ·  ⭐ 430) - Create static executable from dynamic executable. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" style="display:inline;" width="13" height="13"></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/JonathonReinhart/staticx) (👨‍💻 6 · 🔀 47 · 📥 310 · 📦 170 · 📋 170 - 32% open · ⏱️ 10.11.2026):

	```
	git clone https://github.com/JonathonReinhart/staticx
	```
- [PyPi](https://pypi.org/project/staticx) (📥 39K / month):
	```
	pip install staticx
	```
</details>
<details><summary><b><a href="https://github.com/skywind3000/PyStand">PyStand</a></b> (🥉16 ·  ⭐ 1.2K) - Python Standalone Deploy Environment !!. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/skywind3000/PyStand) (👨‍💻 6 · 🔀 140 · 📥 18K · 📋 92 - 43% open · ⏱️ 21.11.2026):

	```
	git clone https://github.com/skywind3000/PyStand
	```
</details>
<details><summary><b><a href="https://github.com/niess/python-appimage">python-appimage</a></b> (🥉15 ·  ⭐ 220) - AppImage distributions of Python. <code><a href="http://bit.ly/2M0xdwT">❗️GPL-3.0</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/niess/python-appimage) (👨‍💻 11 · 🔀 32 · 📥 39K · 📋 81 - 24% open · ⏱️ 05.11.2026):

	```
	git clone https://github.com/niess/python-appimage
	```
- [PyPi](https://pypi.org/project/python-appimage) (📥 3K / month):
	```
	pip install python-appimage
	```
</details>
<details><summary><b><a href="https://github.com/TanixLu/pyfuze">pyfuze</a></b> (🥉12 ·  ⭐ 890 · 💤) - Package Python projects into executables. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/TanixLu/pyfuze) (🔀 53 · 📦 2 · 📋 16 - 12% open · ⏱️ 18.09.2025):

	```
	git clone https://github.com/TanixLu/pyfuze
	```
- [PyPi](https://pypi.org/project/pyfuze) (📥 600 / month):
	```
	pip install pyfuze
	```
</details>
<details><summary><b><a href="https://github.com/jamesabel/pyship">pyship</a></b> (🥉12 ·  ⭐ 48) - pyship - ship Python desktop apps to end users. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/jamesabel/pyship) (👨‍💻 2 · 🔀 3 · 📦 13 · ⏱️ 15.11.2026):

	```
	git clone https://github.com/jamesabel/pyship
	```
- [PyPi](https://pypi.org/project/pyship) (📥 240 / month):
	```
	pip install pyship
	```
</details>
<details><summary><b><a href="https://github.com/metaist/cosmofy">cosmofy</a></b> (🥉11 ·  ⭐ 110 · 💤) - Cosmopolitan Python Bundler. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/metaist/cosmofy) (📥 220 · 📦 2 · 📋 120 - 2% open · ⏱️ 13.01.2026):

	```
	git clone https://github.com/metaist/cosmofy
	```
- [PyPi](https://pypi.org/project/cosmofy) (📥 81 / month):
	```
	pip install cosmofy
	```
</details>
<details><summary><b><a href="https://github.com/schmir/bbfreeze">bbfreeze</a></b> (🥉11 ·  ⭐ 91 · 💤) - UNMAINTAINED. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/schmir/bbfreeze) (👨‍💻 15 · 🔀 22 · 📦 32 · 📋 25 - 36% open · ⏱️ 23.06.2014):

	```
	git clone https://github.com/schmir/bbfreeze
	```
- [PyPi](https://pypi.org/project/bbfreeze) (📥 280 / month):
	```
	pip install bbfreeze
	```
</details>
<details><summary><b><a href="https://github.com/likianta/pyportable-installer">pyportable-installer</a></b> (🥉11 ·  ⭐ 67 · 💤) - Build and distribute installation-free python.. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/likianta/pyportable-installer) (🔀 5 · 📥 180 · 📦 4 · 📋 13 - 15% open · ⏱️ 24.04.2024):

	```
	git clone https://github.com/likianta/pyportable-installer
	```
- [PyPi](https://pypi.org/project/pyportable-installer) (📥 110 / month):
	```
	pip install pyportable-installer
	```
</details>
<details><summary><b><a href="https://github.com/jlevy/py-app-standalone">py-app-standalone</a></b> (🥉11 ·  ⭐ 56 · 💤) - Standalone, relocatable Python app installs with uv. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/jlevy/py-app-standalone) (🔀 4 · ⏱️ 19.04.2025):

	```
	git clone https://github.com/jlevy/py-app-standalone
	```
- [PyPi](https://pypi.org/project/py-app-standalone) (📥 170 / month):
	```
	pip install py-app-standalone
	```
</details>
<details><summary><b><a href="https://github.com/tusharsadhwani/packaged">packaged</a></b> (🥉10 ·  ⭐ 200 · 💤) - The easiest way to ship python applications. <code><a href="http://bit.ly/2KucAZR">❗️GPL-2.0</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/tusharsadhwani/packaged) (👨‍💻 2 · 🔀 8 · 📥 890 · 📋 11 - 36% open · ⏱️ 28.11.2024):

	```
	git clone https://github.com/tusharsadhwani/packaged
	```
</details>
<details><summary><b><a href="https://github.com/mbachry/exxo">exxo</a></b> (🥉9 ·  ⭐ 460 · 💤) - Build portable Python binaries. <code><a href="http://bit.ly/3hkKRql">ISC</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/mbachry/exxo) (👨‍💻 3 · 🔀 9 · 📋 12 - 50% open · ⏱️ 26.01.2023):

	```
	git clone https://github.com/mbachry/exxo
	```
</details>
<details><summary><b><a href="https://github.com/Python-PyQt/pyqtdeploy">pyqtdeploy</a></b> (🥉9 ·  ⭐ 2 · 💤) - A tool for building self-contained PyQt applications for.. <code><a href="http://bit.ly/3rqEWVr">BSD-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/Python-PyQt/pyqtdeploy) (🔀 2 · ⏱️ 07.07.2025):

	```
	git clone https://github.com/Python-PyQt/pyqtdeploy
	```
- [PyPi](https://pypi.org/project/pyqtdeploy) (📥 300 / month):
	```
	pip install pyqtdeploy
	```
</details>
<details><summary><b><a href="https://github.com/zsquareplusc/python-embedded-launcher">python-embedded-launcher</a></b> (🥉7 ·  ⭐ 25 · 💤) - Runner for isolated Python installations or packaged.. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" style="display:inline;" width="13" height="13"></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/zsquareplusc/python-embedded-launcher) (👨‍💻 2 · 🔀 6 · 📦 14 · 📋 7 - 42% open · ⏱️ 01.02.2023):

	```
	git clone https://github.com/zsquareplusc/python-embedded-launcher
	```
</details>
<details><summary><b><a href="https://github.com/joaompinto/py2static">py2static</a></b> (🥉5 ·  ⭐ 3) - Build Linux static binaries from Python scripts. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/joaompinto/py2static) (⏱️ 18.07.2026):

	```
	git clone https://github.com/joaompinto/py2static
	```
- [PyPi](https://pypi.org/project/py2static) (📥 38 / month):
	```
	pip install py2static
	```
</details>
<br>

## Compilers

<a href="#contents"><img align="right" width="15" height="15" src="https://git.io/JtehR" alt="Back to top"></a>

_Compile Python to C or machine code for performance and obfuscation. Fully standalone, slowest to build._

<details><summary><b><a href="https://github.com/Nuitka/Nuitka">nuitka</a></b> (🥇32 ·  ⭐ 15K) - Nuitka is a Python compiler written in Python. Its fully.. <code><a href="http://bit.ly/3pwmjO5">❗️AGPL-3.0</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" style="display:inline;" width="13" height="13"></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/Nuitka/Nuitka) (👨‍💻 220 · 🔀 800 · 📦 4.3K · 📋 3K - 4% open · ⏱️ 17.12.2026):

	```
	git clone https://github.com/Nuitka/Nuitka
	```
</details>
<details><summary><b><a href="https://github.com/exaloop/codon">Codon</a></b> (🥈26 ·  ⭐ 17K · 📉) - A high-performance, zero-overhead, extensible Python compiler.. <code><a href="http://bit.ly/3nYMfla">Apache-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/exaloop/codon) (👨‍💻 24 · 🔀 610 · 📥 82K · 📋 550 - 16% open · ⏱️ 15.12.2026):

	```
	git clone https://github.com/exaloop/codon
	```
</details>
<details><summary><b><a href="https://github.com/py2many/py2many">py2many</a></b> (🥉24 ·  ⭐ 1.4K) - Transpiler of Python to many other languages. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/py2many/py2many) (👨‍💻 21 · 🔀 88 · 📦 36 · 📋 310 - 38% open · ⏱️ 30.10.2026):

	```
	git clone https://github.com/py2many/py2many
	```
- [PyPi](https://pypi.org/project/py2many) (📥 460 / month):
	```
	pip install py2many
	```
</details>
<details><summary><b><a href="https://github.com/shedskin/shedskin">Shed Skin</a></b> (🥉22 ·  ⭐ 1K) - Shed Skin is a restricted-Python-to-C++ transpiler. Read.. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/shedskin/shedskin) (👨‍💻 30 · 🔀 120 · 📥 16K · 📋 650 - 18% open · ⏱️ 10.12.2026):

	```
	git clone https://github.com/shedskin/shedskin
	```
</details>
<details><summary><b><a href="https://github.com/wasmerio/py2wasm">py2wasm</a></b> (🥉16 ·  ⭐ 240 · 💤) - Nuitka is a Python compiler written in Python. Its fully.. <code><a href="http://bit.ly/3nYMfla">Apache-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/wasmerio/py2wasm) (👨‍💻 170 · 🔀 9 · ⏱️ 10.04.2024):

	```
	git clone https://github.com/wasmerio/py2wasm
	```
- [PyPi](https://pypi.org/project/py2wasm) (📥 250 / month):
	```
	pip install py2wasm
	```
</details>
<br>

## Zipapps

<a href="#contents"><img align="right" width="15" height="15" src="https://git.io/JtehR" alt="Back to top"></a>

_Package the application as an executable zip archive. Requires Python to already be installed on the target — best for internal/dev distribution._

<details><summary><b><a href="https://github.com/pex-tool/pex">pex</a></b> (🥇29 ·  ⭐ 4.2K) - A tool for generating .pex (Python EXecutable) files, lock files and.. <code><a href="http://bit.ly/3nYMfla">Apache-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/pex-tool/pex) (👨‍💻 130 · 🔀 320 · 📥 1.2M · 📋 1.3K - 4% open · ⏱️ 17.12.2026):

	```
	git clone https://github.com/pex-tool/pex
	```
</details>
<details><summary><b><a href="https://github.com/linkedin/shiv">shiv</a></b> (🥈18 ·  ⭐ 2K · 💤) - shiv is a command line utility for building fully self contained.. <code><a href="http://bit.ly/3rqEWVr">BSD-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/linkedin/shiv) (👨‍💻 45 · 🔀 120 · 📥 4K · 📋 130 - 36% open · ⏱️ 22.05.2026):

	```
	git clone https://github.com/linkedin/shiv
	```
</details>
<details><summary><b><a href="https://github.com/facundobatista/pyempaq">pyempaq</a></b> (🥉14 ·  ⭐ 55) - A simple but powerful Python packer to run any project with any.. <code><a href="http://bit.ly/2M0xdwT">❗️GPL-3.0</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/facundobatista/pyempaq) (👨‍💻 5 · 🔀 9 · 📥 100 · 📦 6 · 📋 39 - 23% open · ⏱️ 25.11.2026):

	```
	git clone https://github.com/facundobatista/pyempaq
	```
- [PyPi](https://pypi.org/project/pyempaq) (📥 57 / month):
	```
	pip install pyempaq
	```
</details>
<details><summary><b><a href="https://github.com/ClericPy/zipapps">zipapps</a></b> (🥉12 ·  ⭐ 85 · 💤) - Package your python code into an executable zip file (with the.. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/ClericPy/zipapps) (👨‍💻 2 · 🔀 6 · 📥 140 · ⏱️ 25.04.2026):

	```
	git clone https://github.com/ClericPy/zipapps
	```
- [PyPi](https://pypi.org/project/zipapps) (📥 730 / month):
	```
	pip install zipapps
	```
</details>
<br>

## Miscellaneous

<a href="#contents"><img align="right" width="15" height="15" src="https://git.io/JtehR" alt="Back to top"></a>

_If you can think of a more appropriate category for the items below, PRs welcome!_

<details><summary><b><a href="https://github.com/conda/conda-pack">conda-pack</a></b> (🥇30 ·  ⭐ 580) - Package conda environments for redistribution. <code><a href="http://bit.ly/3aKzpTv">BSD-3</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/conda/conda-pack) (👨‍💻 44 · 🔀 100 · 📦 3.9K · 📋 190 - 6% open · ⏱️ 15.12.2026):

	```
	git clone https://github.com/conda/conda-pack
	```
- [PyPi](https://pypi.org/project/conda-pack) (📥 110K / month):
	```
	pip install conda-pack
	```
</details>
<details><summary><b><a href="https://github.com/dmgbuild/dmgbuild">dmgbuild</a></b> (🥇28 ·  ⭐ 220) - macOS command line utility to build disk images. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/dmgbuild/dmgbuild) (👨‍💻 30 · 🔀 46 · 📥 34 · 📦 1.4K · 📋 52 - 7% open · ⏱️ 07.12.2026):

	```
	git clone https://github.com/dmgbuild/dmgbuild
	```
- [PyPi](https://pypi.org/project/dmgbuild) (📥 260K / month):
	```
	pip install dmgbuild
	```
</details>
<details><summary><b><a href="https://github.com/astral-sh/python-build-standalone">python-build-standalone</a></b> (🥈27 ·  ⭐ 4.6K · 📈) - Produce redistributable builds of Python. <code><a href="http://bit.ly/3postzC">MPL-2.0</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/astral-sh/python-build-standalone) (👨‍💻 65 · 🔀 320 · 📥 1.8M · 📋 530 - 27% open · ⏱️ 16.12.2026):

	```
	git clone https://github.com/astral-sh/python-build-standalone
	```
</details>
<details><summary><b><a href="https://github.com/winpython/winpython">WinPython</a></b> (🥈26 ·  ⭐ 2.3K) - A free Python-distribution for Windows platform, including.. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/winpython/winpython) (👨‍💻 27 · 🔀 350 · 📥 120K · 📋 700 - 11% open · ⏱️ 13.12.2026):

	```
	git clone https://github.com/winpython/winpython
	```
</details>
<details><summary><b><a href="https://github.com/sveinbjornt/Platypus">Platypus</a></b> (🥈21 ·  ⭐ 3.5K · 💤) - Create native macOS applications from command line scripts. <code><a href="http://bit.ly/3aKzpTv">BSD-3</a></code></summary>

- [GitHub](https://github.com/sveinbjornt/Platypus) (👨‍💻 15 · 🔀 200 · 📥 46K · 📋 280 - 12% open · ⏱️ 27.04.2026):

	```
	git clone https://github.com/sveinbjornt/Platypus
	```
</details>
<details><summary><b><a href="https://github.com/mwilliamson/stickytape">stickytape</a></b> (🥈17 ·  ⭐ 260 · 💤) - Convert Python packages into a single script. <code><a href="http://bit.ly/3rqEWVr">BSD-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/mwilliamson/stickytape) (👨‍💻 4 · 🔀 29 · 📦 67 · 📋 25 - 12% open · ⏱️ 01.05.2023):

	```
	git clone https://github.com/mwilliamson/stickytape
	```
- [PyPi](https://pypi.org/project/stickytape) (📥 7.7K / month):
	```
	pip install stickytape
	```
</details>
<details><summary><b><a href="https://github.com/facebookincubator/xar">XAR</a></b> (🥉16 ·  ⭐ 1.6K · 💤) - executable archive format. <code>❗Unlicensed</code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/facebookincubator/xar) (👨‍💻 44 · 🔀 54 · 📋 33 - 24% open · ⏱️ 28.12.2023):

	```
	git clone https://github.com/facebookincubator/xar
	```
- [PyPi](https://pypi.org/project/xar) (📥 2.4K / month):
	```
	pip install xar
	```
</details>
<details><summary><b><a href="https://github.com/bjia56/portable-python">portable-python</a></b> (🥉16 ·  ⭐ 92) - Portable Python binaries. <code><a href="http://bit.ly/3nYMfla">Apache-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/bjia56/portable-python) (👨‍💻 5 · 🔀 6 · 📥 15K · 📦 13 · ⏱️ 17.12.2026):

	```
	git clone https://github.com/bjia56/portable-python
	```
</details>
<details><summary><b><a href="https://github.com/nylas/make-deb">make-deb</a></b> (🥉12 ·  ⭐ 290 · 💤) - Tool for building debian packages from your python projects. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/nylas/make-deb) (👨‍💻 4 · 🔀 33 · 📦 28 · 📋 20 - 65% open · ⏱️ 28.03.2016):

	```
	git clone https://github.com/nylas/make-deb
	```
- [PyPi](https://pypi.org/project/make-deb) (📥 19 / month):
	```
	pip install make-deb
	```
</details>
<details><summary><b><a href="https://github.com/gregneagle/relocatable-python">relocatable-python</a></b> (🥉10 ·  ⭐ 160 · 💤) - A tool for building standalone relocatable.. <code><a href="http://bit.ly/3nYMfla">Apache-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/gregneagle/relocatable-python) (👨‍💻 9 · 🔀 48 · 📋 17 - 23% open · ⏱️ 08.10.2024):

	```
	git clone https://github.com/gregneagle/relocatable-python
	```
</details>
<details><summary><b><a href="https://github.com/ripeda/macOS-Pkg-Builder">macOS-Pkg-Builder</a></b> (🥉10 ·  ⭐ 21 · 💤) - Python module for creating macOS packages easily. <code><a href="http://bit.ly/3aKzpTv">BSD-3</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/ripeda/macOS-Pkg-Builder) (🔀 1 · 📥 190 · 📋 2 - 50% open · ⏱️ 15.10.2024):

	```
	git clone https://github.com/ripeda/macOS-Pkg-Builder
	```
- [PyPi](https://pypi.org/project/macos-pkg-builder) (📥 1.1K / month):
	```
	pip install macos-pkg-builder
	```
</details>
<details><summary><b><a href="https://github.com/Akrog/pinliner">pinliner</a></b> (🥉9 ·  ⭐ 130 · 💤) - Python Inliner merges in a single file all files from a.. <code><a href="http://bit.ly/3nYMfla">Apache-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/Akrog/pinliner) (👨‍💻 2 · 🔀 20 · 📦 7 · 📋 12 - 66% open · ⏱️ 02.08.2018):

	```
	git clone https://github.com/Akrog/pinliner
	```
- [PyPi](https://pypi.org/project/pinliner) (📥 70 / month):
	```
	pip install pinliner
	```
</details>
<details><summary><b><a href="https://github.com/jpakkane/msicreator">msicreator</a></b> (🥉9 ·  ⭐ 110 · 💤) - Python script to generate MSI installers. <code><a href="http://bit.ly/3nYMfla">Apache-2</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/jpakkane/msicreator) (👨‍💻 5 · 🔀 21 · 📋 6 - 50% open · ⏱️ 12.03.2024):

	```
	git clone https://github.com/jpakkane/msicreator
	```
</details>
<details><summary><b><a href="https://github.com/gammazero/pymakeself">pymakeself</a></b> (🥉8 ·  ⭐ 11 · 💤) - Make self-extracting archives using Python. <code><a href="http://bit.ly/34MBwT8">MIT</a></code> <code><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" style="display:inline;" width="13" height="13"></code></summary>

- [GitHub](https://github.com/gammazero/pymakeself) (👨‍💻 3 · 🔀 8 · 📦 8 · 📋 5 - 60% open · ⏱️ 15.10.2024):

	```
	git clone https://github.com/gammazero/pymakeself
	```
- [PyPi](https://pypi.org/project/pymakeself) (📥 120 / month):
	```
	pip install pymakeself
	```
</details>
<br>

## Others

<a href="#contents"><img align="right" width="15" height="15" src="https://git.io/JtehR" alt="Back to top"></a>

🔗&nbsp;<b><a href="https://docs.python.org/3/library/zipapp.html">zipapp — Manage executable Python zip archives</a></b>  

🔗&nbsp;<b><a href="https://www.youtube.com/watch?v=3BfGAYfKZIg">Why it's so hard to redistribute standalone Python apps</a></b>  

🔗&nbsp;<b><a href="https://www.youtube.com/watch?v=xiwdz2LAtGc">How to use the Python embeddable redistribution to make standalone apps</a></b>  

🔗&nbsp;<b><a href="https://pydevtools.com/handbook/explanation/how-do-i-ship-a-python-application-to-end-users/">How do I ship a Python application to end users?</a></b>  


---

## What qualifies as a standalone Python tool?

To be listed here, a project must help package or distribute a Python application so it runs on a target machine **without the user manually installing Python or its dependencies**. Tools generally take one of these routes:

- **Bundle** the interpreter and dependencies into a self-contained artifact (freezers).
- **Bootstrap** Python on first run, typically via a small downloader (launchers).
- **Compile** Python to C or native machine code (compilers).
- **Package** the app as an executable archive that runs against an existing interpreter (zipapps).

If a project only manages virtual environments or installs packages for development — without producing something shippable to an end user — it likely belongs on a traditional best-of list, not this one.

## Related Resources

- [**Best-of lists**](https://best-of.org): Discover other best-of lists with awesome open-source projects on all kinds of topics.

## Contribution

Contributions are encouraged and always welcome! If you like to add or update projects, choose one of the following ways:

- Open an issue by selecting one of the provided categories from the [issue page](https://github.com/hasansezertasan/awesome-python-standalone/issues/new/choose) and fill in the requested information.
- Modify the [projects.yaml](https://github.com/hasansezertasan/awesome-python-standalone/blob/main/projects.yaml) with your additions or changes, and submit a pull request. This can also be done directly via the [Github UI](https://github.com/hasansezertasan/awesome-python-standalone/edit/main/projects.yaml).

If you like to contribute to or share suggestions regarding the project metadata collection or markdown generation, please refer to the [best-of-generator](https://github.com/best-of-lists/best-of-generator) repository. If you like to create your own best-of list, we recommend to follow [this guide](https://github.com/best-of-lists/best-of/blob/main/create-best-of-list.md).

For more information on how to add or update projects, please read the [contribution guidelines](https://github.com/hasansezertasan/awesome-python-standalone/blob/main/CONTRIBUTING.md). By participating in this project, you agree to abide by its [Code of Conduct](https://github.com/hasansezertasan/awesome-python-standalone/blob/main/.github/CODE_OF_CONDUCT.md).

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
