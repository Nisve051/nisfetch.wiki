<h1><span>NISFETCH</span></h1><p><strong><span>Fast. Lightweight. Adaptive. Open Source.</span></strong></p><p><span>Welcome to the official documentation for </span><strong><span>NISFETCH</span></strong><span>, a fast and customizable system information utility written in C11.</span></p><p><span>NISFETCH provides detailed system and hardware information directly in your terminal, combining performance, accuracy, modularity, and a customizable interface.</span></p><p><strong><span>Current version:</span></strong><span> 3.13.11 FINAL</span><br><strong><span>Developer:</span></strong><span> Nisve</span><br><strong><span>License:</span></strong><span> MIT</span><br><strong><span>Language:</span></strong><span> C11</span><br><strong><span>Platforms:</span></strong><span> Linux, Android/Termux (adaptive support)</span></p><p><a href="https://github.com/Nisve051/nisfetch"><strong><span>Source Code</span></strong></a><span> | </span><a href="https://github.com/Nisve051/nisfetch/issues"><strong><span>Report an Issue</span></strong></a><span> | </span><a href="https://github.com/Nisve051/nisfetch/pulls"><strong><span>Contribute</span></strong></a></p><div><hr></div><h2><span>Overview</span></h2><p><span>NISFETCH is an independently developed system information tool inspired by the ecosystem of terminal utilities such as Fastfetch.</span></p><p><span>It focuses on:</span></p><ul><li><p><strong><span>Performance</span></strong><span> — fast execution with low memory overhead.</span></p></li><li><p><strong><span>Detailed hardware detection</span></strong><span> — CPU, GPU, RAM, storage, and displays.</span></p></li><li><p><strong><span>Adaptive behavior</span></strong><span> — support for desktops, headless systems, and virtual machines.</span></p></li><li><p><strong><span>Customization</span></strong><span> — configurable modules, logos, colors, and output.</span></p></li><li><p><strong><span>Portability</span></strong><span> — support for multiple Linux distributions and Android/Termux environments.</span></p></li><li><p><strong><span>Open development</span></strong><span> — source code available under the MIT License.</span></p></li></ul><p><span>The project includes original Tux artwork, detailed hardware detection routines, image handling, configurable output presets, and performance profiling.</span></p><h2><span>Quick Start</span></h2><h3><span>Dependencies</span></h3><p><span>On Arch Linux:</span></p><pre><code><span>sudo pacman -S --needed git base-devel cmake libpng giflib zlib</span></code></pre><h3><span>Clone the repository</span></h3><pre><code><span>git clone https://github.com/Nisve051/nisfetch.git
cd nisfetch</span></code></pre><h3><span>Build with CMake</span></h3><pre><code><span>cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"</span></code></pre><h3><span>Run NISFETCH</span></h3><pre><code><span>./build/nisfetch</span></code></pre><p><span>To check the version:</span></p><pre><code><span>./build/nisfetch --version</span></code></pre><p><span>To display output without the logo:</span></p><pre><code><span>./build/nisfetch --no-logo --no-color</span></code></pre><h2><span>Arch Linux Packaging</span></h2><p><span>NISFETCH includes an Arch Linux package build configuration.</span></p><p><span>To build a local package:</span></p><pre><code><span>makepkg -s</span></code></pre><p><span>To build and install it:</span></p><pre><code><span>makepkg -si</span></code></pre><p><strong><span>AUR publication status:</span></strong><span> Not yet published. Until an AUR package becomes available, use the source repository and its build instructions.</span></p><h2><span>System Information</span></h2><p><span>NISFETCH can display information about:</span></p>
Category | Examples
-- | --
Operating system | Distribution, kernel, architecture, uptime
Processor | CPU model, cores, frequency, temperature
Graphics | GPU model, driver, hardware detection
Memory | RAM usage, available memory, swap
Storage | Disk usage, filesystem information
Display | Resolution, refresh rate, connection
Desktop | Desktop environment, window manager, session
Terminal | Shell, terminal emulator
Packages | Installed package counts
Virtualization | Hypervisor and virtual hardware
Performance | System load and resource statistics

<p><span>Results depend on hardware, selected modules, cache state, and system configuration. The compared default outputs may not contain identical information.</span></p><h2><span>Project Structure</span></h2><pre><code><span>nisfetch/
├── CMakeLists.txt
├── PKGBUILD
├── README.md
├── LICENSE
├── config.example.jsonc
├── install.sh
└── src/
    ├── nisfetch.c
    ├── nis_tux.h
    ├── nis_distro_pixels.h
    └── ...</span></code></pre><h2><span>Documentation</span></h2><p><span>Detailed guides can be added as separate Wiki pages:</span></p><ul><li><p><span>Installation</span></p></li><li><p><span>Configuration</span></p></li><li><p><span>Command-Line Options</span></p></li><li><p><span>Available Modules</span></p></li><li><p><span>Customization</span></p></li><li><p><span>Images and Logos</span></p></li><li><p><span>CMake Build Guide</span></p></li><li><p><span>Arch Linux Packaging</span></p></li><li><p><span>Performance and Benchmarks</span></p></li><li><p><span>Troubleshooting</span></p></li><li><p><span>Contributing</span></p></li></ul><h2><span>Contributing</span></h2><p><span>Contributions, bug reports, and improvements are welcome.</span></p><p><span>To contribute:</span></p><ol start="1"><li><p><span>Fork the repository.</span></p></li><li><p><span>Create a development branch.</span></p></li><li><p><span>Make and test your changes.</span></p></li><li><p><span>Open a Pull Request.</span></p></li></ol><p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/Nisve051/nisfetch"><span>https://github.com/Nisve051/nisfetch</span></a></p><h2><span>License</span></h2><p><span>NISFETCH is distributed under the MIT License.</span></p><p><span>Copyright (c) 2026 Nisve.</span></p><p><span>See the </span><a href="https://github.com/Nisve051/nisfetch/blob/main/LICENSE"><span>LICENSE</span></a><span> file for details.</span></p><div><hr></div><p><strong><span>NISFETCH 3.13.11 FINAL</span></strong></p><p><em><span>Made By Nisve.</span></em></p># NISFETCH

**Fast. Lightweight. Adaptive. Open Source.**

Welcome to the official documentation for **NISFETCH**, a fast and customizable system information utility written in C11.

NISFETCH provides detailed system and hardware information directly in your terminal, combining performance, accuracy, modularity, and a customizable interface.

**Current version:** 3.13.11 FINAL  
**Developer:** Nisve  
**License:** MIT  
**Language:** C11  
**Platforms:** Linux, Android/Termux (adaptive support)

**[[Source Code](https://github.com/Nisve051/nisfetch)](https://github.com/Nisve051/nisfetch)** | **[[Report an Issue](https://github.com/Nisve051/nisfetch/issues)](https://github.com/Nisve051/nisfetch/issues)** | **[[Contribute](https://github.com/Nisve051/nisfetch/pulls)](https://github.com/Nisve051/nisfetch/pulls)**

---

## Overview

NISFETCH is an independently developed system information tool inspired by the ecosystem of terminal utilities such as Fastfetch.

It focuses on:

- **Performance** — fast execution with low memory overhead.
- **Detailed hardware detection** — CPU, GPU, RAM, storage, and displays.
- **Adaptive behavior** — support for desktops, headless systems, and virtual machines.
- **Customization** — configurable modules, logos, colors, and output.
- **Portability** — support for multiple Linux distributions and Android/Termux environments.
- **Open development** — source code available under the MIT License.

The project includes original Tux artwork, detailed hardware detection routines, image handling, configurable output presets, and performance profiling.

## Quick Start

### Dependencies

On Arch Linux:

```bash
sudo pacman -S --needed git base-devel cmake libpng giflib zlib
```

### Clone the repository

```bash
git clone https://github.com/Nisve051/nisfetch.git
cd nisfetch
```

### Build with CMake

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

### Run NISFETCH

```bash
./build/nisfetch
```

To check the version:

```bash
./build/nisfetch --version
```

To display output without the logo:

```bash
./build/nisfetch --no-logo --no-color
```

## Arch Linux Packaging

NISFETCH includes an Arch Linux package build configuration.

To build a local package:

```bash
makepkg -s
```

To build and install it:

```bash
makepkg -si
```

**AUR publication status:** Not yet published. Until an AUR package becomes available, use the source repository and its build instructions.

## System Information

NISFETCH can display information about:

| Category | Examples |
|---|---|
| Operating system | Distribution, kernel, architecture, uptime |
| Processor | CPU model, cores, frequency, temperature |
| Graphics | GPU model, driver, hardware detection |
| Memory | RAM usage, available memory, swap |
| Storage | Disk usage, filesystem information |
| Display | Resolution, refresh rate, connection |
| Desktop | Desktop environment, window manager, session |
| Terminal | Shell, terminal emulator |
| Packages | Installed package counts |
| Virtualization | Hypervisor and virtual hardware |
| Performance | System load and resource statistics |

Available information depends on the platform and permissions.

## Configuration

A reference configuration is provided in the source repository:

**[[config.example.jsonc](https://github.com/Nisve051/nisfetch/blob/main/config.example.jsonc)](https://github.com/Nisve051/nisfetch/blob/main/config.example.jsonc)**

The intended user configuration location is:

```text
~/.config/nisfetch/config.jsonc
```

The exact configuration loading behavior should be checked against the installed build.

NISFETCH provides customization of module selection and terminal presentation.

## Performance

NISFETCH is developed with a strong focus on reducing execution latency and memory usage.

Example benchmarks measured on Arch Linux with an AMD Ryzen 7 5700X:

| Benchmark | NISFETCH | Fastfetch |
|---|---:|---:|
| Warm execution | 2.0 ms | 6.0 ms |
| Dropped filesystem cache | 10.5 ms | 37.1 ms |
| Average memory (warm) | 5.2 MiB | 10.6 MiB |

Results depend on hardware, selected modules, cache state, and system configuration. The compared default outputs may not contain identical information.

## Project Structure

```text
nisfetch/
├── CMakeLists.txt
├── PKGBUILD
├── README.md
├── LICENSE
├── config.example.jsonc
├── install.sh
└── src/
    ├── nisfetch.c
    ├── nis_tux.h
    ├── nis_distro_pixels.h
    └── ...
```

## Documentation

Detailed guides can be added as separate Wiki pages:

- Installation
- Configuration
- Command-Line Options
- Available Modules
- Customization
- Images and Logos
- CMake Build Guide
- Arch Linux Packaging
- Performance and Benchmarks
- Troubleshooting
- Contributing

## Contributing

Contributions, bug reports, and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a development branch.
3. Make and test your changes.
4. Open a Pull Request.

**Repository:** https://github.com/Nisve051/nisfetch

## License

NISFETCH is distributed under the MIT License.

Copyright (c) 2026 Nisve.

See the [[LICENSE](https://github.com/Nisve051/nisfetch/blob/main/LICENSE)](https://github.com/Nisve051/nisfetch/blob/main/LICENSE) file for details.

---

**NISFETCH 3.13.11 FINAL**

*Made By Nisve.*