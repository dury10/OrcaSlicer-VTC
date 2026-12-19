# CN3D — Predictive Volumetric Temperature Compensation (VTC)

**An experimental approach to consistent extrusion temperature and surface finish in FFF 3D printing.**

Concept and original idea: Nadir @ CN3D. Initial native C++ implementation: Tommaso Bianchi. See the [original OrcaSlicer pull request #14086](https://github.com/OrcaSlicer/OrcaSlicer/pull/14086).

## Current release — Alpha v0.3 (work in progress)

**By makers, for makers.** We develop CN3D VTC because we want a better printing experience for ourselves and the community. The source is open for inspection, modification and contributions under the applicable open-source licenses. Ideas, feedback and support are welcome.

| Resource | Purpose |
| --- | --- |
| [Alpha v0.3 source package (ZIP)](CN3D_VTC_Predictive_Alpha_v0.3.zip) | Integration code, planner, calibration tools and tests |
| [Engineering progress report (v0.1–v0.3)](CN3D_VTC_Engineering_Progress_Report_Alpha_v0.1_to_v0.3_EN.pdf) | Findings, design evolution and simulations |
| [Windows installation and community testing](CN3D_VTC_Windows_Installation_and_Community_Testing_EN.pdf) | Portable installation, backup and feedback |
| [Klipper / Moonraker calibration guide](CN3D_VTC_Klipper_Moonraker_Calibration_Guide_EN.pdf) | Supervised calibration and profile guidance |
| [CHANGELOG](CHANGELOG.md) | Development history |
| [GitHub Actions](https://github.com/dury10/OrcaSlicer-VTC/actions) | Windows x64 portable build status and artifacts |

### What's new

VTC uses estimated volumetric flow after slicing constraints rather than speed alone. It uses time-based lookahead, adaptive partial compensation, and avoids unnecessary restoration to nominal temperature at the end of sustained low-flow printing. Alpha v0.2 was an internal development milestone; we proceeded directly to v0.3 for the next public build. Alpha v0.3 adds optional, bounded temporary thermal setpoints with a predicted release to accelerate transitions while keeping firmware PID in control. This shaping is **disabled by default** and requires validated thermal measurements. No direct heater-power commands or new blocking waits are introduced. Nominal G-code timing remains approximate, and block thermistor temperature is not actual melt temperature.

### Help us test

Check Actions for the latest successful Alpha v0.3 Windows x64 portable build; the source ZIP is not an executable. Preserve your existing installation and back up your profiles. Follow the installation and calibration guides. We welcome repeatable A/B comparisons with VTC off and on, across printers, hotends, filaments, chamber conditions and geometries. Include the exact alpha version, printer/nozzle, filament, baseline temperature, maximum volumetric flow, calibration and settings, G-code, temperature plots, and photos in consistent lighting. Report unsuccessful tests too, and remove private information before sharing.

### Important disclaimer

**EXPERIMENTAL ALPHA — WORK IN PROGRESS, NOT A FINISHED PRODUCT.** Software tests and simulations do not establish hardware safety or guarantee improved surface finish or bonding. Use only within verified equipment and material limits, supervise all tests, preserve firmware protections, and stop if behavior is unexpected. Never leave experimental heating or extrusion unattended. Participate at your own risk and responsibility. To the extent permitted by applicable law, the contributors provide this experimental work without warranty and accept no liability for resulting damage or loss. Review the applicable source licenses and notices. This branch is independent of the upstream PR; it is not an official OrcaSlicer release.

---

## How It All Started

It all started with a relatively simple feature we used in SuperSlicer back in 2022–2023: the ability to change the nozzle temperature at specific layer heights.

When moving to OrcaSlicer, we missed this feature because it allowed us to manually compensate for temperature-related surface inconsistencies throughout a print.

While discussing the missing functionality with Tommaso Bianchi, we started explaining not only **what we wanted, but also why we needed it.** That conversation helped us define the problem more clearly and raised a more interesting question:

> What if the slicer could automatically anticipate these temperature adjustments instead of requiring us to manually decide when and where they should happen?

And that is how the CN3D VTC project began.

## From Practical Observations to Scientific Evidence

At CN3D, our initial motivation was purely visual. We wanted to understand why certain areas of a printed object appeared matte while others appeared glossy, despite using the same filament and a constant nozzle temperature.

Changes in printing speed and volumetric flow affect the time the filament spends inside the hotend. Under different flow conditions, the effective temperature of the extruded material can therefore change even when the hotend temperature remains constant.

Rather than manually adjusting temperatures at specific layer heights, we envisioned a system capable of analysing the planned extrusion process and anticipating thermal adjustments based on future extrusion demand.

Our philosophy is simple:

> **We are not trying to maintain a constant hotend temperature. We are trying to maintain the most consistent effective temperature of the extruded material possible, to achieve a uniform surface finish without sacrificing printing speed.**

While developing a solution to this problem, we discovered several scientific studies that experimentally measured and quantified the physical phenomenon we had independently observed. It was encouraging to see that what we had been noticing visually was supported by real measurements under controlled laboratory conditions.

This also opens up another potential opportunity: beyond achieving a uniform surface finish, more consistent extrusion conditions may improve interlayer bonding and mechanical consistency. These potential benefits remain to be experimentally validated for VTC.

## Scientific References

The following independent studies support the physical principles behind our approach:

- **Pennsylvania State University (2022)** — [Real-Time Sensing of Output Polymer Flow Temperature and Volumetric Flowrate in Fused Filament Fabrication Process](https://doi.org/10.3390/ma15020618). Examines the relationship between extrusion flow and actual polymer temperature, rather than relying solely on the hotend temperature setpoint.
- **Anderegg et al. (2019)** — [In-situ monitoring of polymer flow temperature and pressure in extrusion based additive manufacturing](https://doi.org/10.1016/j.addma.2019.01.002). Reports measured melt-temperature changes of up to 6.5 °C under varying extrusion conditions.
- **Roberto Spina (2025)** — [Surface appearance of poly lactic acid due to variations in material extrusion processing parameters](https://doi.org/10.1038/s41598-025-14484-0). Investigates how processing parameters affect the surface appearance of PLA.

These publications provide independent scientific support for the underlying physical problem. They do not represent validation of the CN3D VTC algorithm itself.

## Predictive VTC Approach

- Use the user-selected nozzle temperature and maximum volumetric flow as the reference conditions.
- Analyse upcoming extrusion demand along the planned print timeline.
- Reduce the temperature when a sustained reduction in volumetric flow justifies compensation.
- Anticipate both cooling and reheating based on the calibrated thermal response of the hotend under extrusion.
- Smooth transitions and ignore short or physically impossible-to-compensate flow variations.
- Prioritise safe extrusion and consistent visible surfaces, using less visually sensitive extrusion phases for transitions where feasible.
- Calibrate thermal response for each relevant printer, hotend and filament combination, with a proposed Klipper/Moonraker-assisted calibration workflow.

## Development Alpha v0.1

- [Predictive VTC source package (ZIP)](CN3D_VTC_Predictive_Alpha_v0.1.zip)
- [Project Brief v0.2 (English)](CN3D_VTC_Project_Brief_v0.2_EN.pdf)
- [Implementation and Calibration Guide v0.1 (English)](CN3D_VTC_Implementation_and_Calibration_Guide_v0.1_EN.pdf)

**Historical status:** Alpha v0.1 was compiled for Windows x64; initial G-code checks informed subsequent development. Physical validation remains pending.

---

## Upstream OrcaSlicer documentation

<div align="center">

<picture>
  <img alt="OrcaSlicer logo" src="resources/images/OrcaSlicer.png" width="15%" height="15%">
</picture>

<a href="https://trendshift.io/repositories/15552" target="_blank"><img src="https://trendshift.io/api/badge/repositories/15552" alt="OrcaSlicer%2FOrcaSlicer | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

[![GitHub Repo stars](https://img.shields.io/github/stars/OrcaSlicer/OrcaSlicer)](https://github.com/OrcaSlicer/OrcaSlicer/stargazers) [![Build all](https://img.shields.io/github/actions/workflow/status/OrcaSlicer/OrcaSlicer/main_build_status.yml?label=Build%20all)](https://github.com/OrcaSlicer/OrcaSlicer/actions/workflows/build_all.yml)

OrcaSlicer: an open source Next-Gen Slicing Software for Precision 3D Prints.  
Optimize your prints with ultra-fast slicing, intelligent support generation, and seamless printer compatibility—engineered for perfection.

# Official links and community

#### Official Website:

<a href="https://www.orcaslicer.com/" style="font-size:2em;">OrcaSlicer.com</a>

#### Github Repository:

<a href="https://github.com/OrcaSlicer/OrcaSlicer"><img src="https://img.shields.io/badge/OrcaSlicer-181717?style=flat&logo=github&logoColor=white" width="200" alt="GitHub Logo"/> </a>

#### Follow us:

<a href="https://twitter.com/real_OrcaSlicer"><img src="https://img.shields.io/badge/real__OrcaSlicer-000000?style=flat&logo=x&logoColor=white" width="200" alt="X Logo"/> </a>  
<a href="https://www.youtube.com/@OfficialOrcaSlicer"><img src="https://img.shields.io/badge/OfficialOrcaSlicer-FF0000?style=flat&logo=youtube&logoColor=white" width="200" alt="YouTube Logo"/> </a>

#### Join our Discord community:

<a href="https://discord.gg/P4VE9UY9gJ"><img src="https://img.shields.io/badge/-Discord-5865F2?style=flat&logo=discord&logoColor=fff" width="200" alt="discord logo"/> </a>

<table border="2" style="border-color: #ffa500; background-color:rgb(232, 220, 180); color: #856404;">
<tr>
<td>
<strong>⚠️ CAUTION:</strong><br>
Several clickbait and malicious websites, such as <b>orca-slicer[.]com</b> and <b>orcaslicer[.]net</b>, are pretending to be the official OrcaSlicer site. These sites may redirect you to dangerous downloads or contain misleading information.<br>
<b>Our only official website is <a href="https://www.orcaslicer.com/">www.orcaslicer.com</a>.</b><br><br>
If you come across any of these in search results, please <b>report them</b> as unsafe or phishing to help keep the community secure with:<br>
 - <a href="https://safebrowsing.google.com/safebrowsing/report_phish/">Google Safe Browsing</a><br>
 - <a href="https://www.microsoft.com/en-us/wdsi/support/report-unsafe-site">Microsoft Security Intelligence</a><br>
 - <a href="https://ipthreat.net/tools/reportphishing">IPThreat</a>
</td>
</tr>
</table>

</div>

# Main features

- **[Advanced Calibration Tools](https://www.orcaslicer.com/wiki/calibration_guide)**  
  Comprehensive suite: temperature towers, flow rate, retraction & more for optimal performance.
- **[Precise Wall](https://www.orcaslicer.com/wiki/quality_settings_precision#precise-wall) and [Seam Control](https://www.orcaslicer.com/wiki/quality_settings_seam)**  
  Adjust outer wall spacing and apply scarf seams to enhance print accuracy.
- **[Sandwich Mode](https://www.orcaslicer.com/wiki/quality_settings_wall_and_surfaces#innerouterinner) and [Polyholes](https://www.orcaslicer.com/wiki/quality_settings_precision#polyholes) Support**  
  Use varied infill [patterns](https://www.orcaslicer.com/wiki/strength_settings_patterns) and accurate hole shapes for improved clarity.
- **[Overhang](https://www.orcaslicer.com/wiki/quality_settings_overhangs) and [Support Optimization](https://www.orcaslicer.com/wiki#support-settings)**  
  Modify geometry for printable overhangs with precise support placement.
- **[Granular Controls and Customization](https://www.orcaslicer.com/wiki#process-settings)**  
  Fine-tune print speed, layer height, pressure, and temperature with precision.
- **Network Printer Support**  
  Seamless integration with Klipper, PrusaLink, and OctoPrint for remote control.
- **[Mouse Ear Brims](https://www.orcaslicer.com/wiki/others_settings_brim) & [Adaptive Bed Mesh](https://www.orcaslicer.com/wiki/printer_basic_information_adaptive_bed_mesh)**  
  Automatic brims and adaptive mesh calibration ensure consistent adhesion.
- **User-Friendly Interface**  
  Intuitive drag-and-drop design with pre-made profiles for popular printers.
- **[Open-Source](https://github.com/OrcaSlicer/OrcaSlicer) & [Community Driven](https://discord.gg/P4VE9UY9gJ)**  
  Regular updates fueled by continuous community contributions.
- **Wide Printer Compatibility**  
  Supports a broad range of printers: Bambu Lab, Prusa, Creality, Voron, and more.
- **[Belt Printer Support](https://www.orcaslicer.com/wiki/belt_printing)**  
  Slice for belt / conveyor (infinite-Z) printers, with belt-aware supports and a tilted-bed preview. Contributed by [Joseph Robertson (@HarrierPigeon)](https://github.com/HarrierPigeon).
- **[IDEX/IQEX Parallel Printing Support](https://www.orcaslicer.com/wiki/idex_iqex_parallel_printing)**  
  Print copies or mirror images of a part on every carriage of an IDEX or IQEX printer at once, with the mode chosen per plate and nozzle clearance zones shown on the bed. Contributed by [Clifford (@cgarwood82)](https://github.com/cgarwood82).
- Additional features can be found in the [change notes](https://github.com/OrcaSlicer/OrcaSlicer/releases/).

# Wiki

The [wiki](https://www.orcaslicer.com/wiki) aims to provide a detailed explanation of the slicer settings, including how to maximize their use and how to calibrate and set up your printer.

- **[Access the wiki here](https://www.orcaslicer.com/wiki)**
- **[Contribute to the wiki](https://www.orcaslicer.com/wiki/how_to_wiki)**

# Download

## Stable Release

📥 **[Download the Latest Stable Release](https://github.com/OrcaSlicer/OrcaSlicer/releases/latest)**  
Visit our GitHub Releases page for the latest stable version of OrcaSlicer, recommended for most users.  
Windows and macOS release and nightly builds are code signed.

## Nightly Builds

🌙 **[Download the Latest Nightly Build](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds)**  
Explore the latest developments in OrcaSlicer with our nightly builds. Feedback on these versions is highly appreciated.

# How to install

## Windows

Download the **Windows Installer exe** for your preferred version from the [releases page](https://github.com/OrcaSlicer/OrcaSlicer/releases). Both `x64` and `arm64` installers are published — pick the one matching your CPU.

- *For convenience there is also a portable build available.*
    <details>
    <summary>Troubleshooting</summary>

  - *If you have troubles to run the build, you might need to install following runtimes:*
  - [MicrosoftEdgeWebView2RuntimeInstallerX64](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v1.0.10-sf2/MicrosoftEdgeWebView2RuntimeInstallerX64.exe)
    - [Details of this runtime](https://aka.ms/webview2)
    - [Alternative Download Link Hosted by Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703)
  - [vcredist2019_x64](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v1.0.10-sf2/vcredist2019_x64.exe)
    - [Alternative Download Link Hosted by Microsoft](https://aka.ms/vs/17/release/vc_redist.x64.exe)
    - This file may already be available on your computer if you've installed visual studio.  Check the following location: `%VCINSTALLDIR%Redist\MSVC\v142`
    </details>

### Microsoft Store

Install from the [Microsoft Store](https://apps.microsoft.com/detail/9mv6gl23xm59) when you prefer a Store-signed package (helps on Windows 11 Smart App Control).

### Windows Package Manager

```shell
winget install --id=SoftFever.OrcaSlicer -e
```

## Mac

1. Download the universal DMG, which runs on both Apple Silicon and Intel Macs.
2. Drag OrcaSlicer.app to Application folder.
3. *If you want to run a build from a PR, you also need to follow the instructions below:*

    <details>
    <summary>Quarantine</summary>

    - Option 1 (You only need to do this once. After that the app can be opened normally.):
      - Step 1: Hold _cmd_ and right click the app, from the context menu choose **Open**.
      - Step 2: A warning window will pop up, click _Open_

    - Option 2:
      Execute this command in terminal:

      ```shell
      xattr -dr com.apple.quarantine /Applications/OrcaSlicer.app
      ```

    - Option 3:
        - Step 1: open the app, a warning window will pop up  
            ![mac_cant_open](./SoftFever_doc/mac_cant_open.png)
        - Step 2: in `System Settings` -> `Privacy & Security`, click `Open Anyway`:  
            ![mac_security_setting](./SoftFever_doc/mac_security_setting.png)
    </details>

### Homebrew Cask

```shell
brew install --cask orcaslicer
```

The [Homebrew cask](https://formulae.brew.sh/cask/orcaslicer) installs the official macOS DMG from [GitHub Releases](https://github.com/OrcaSlicer/OrcaSlicer/releases).

## Linux

### Flathub (Recommended)

OrcaSlicer is available through FlatHub:

<a href='https://flathub.org/apps/com.orcaslicer.OrcaSlicer'><img width='240' alt='Download on Flathub' src='https://dl.flathub.org/assets/badges/flathub-badge-en.png'/></a>

Install from the command line:

```shell
flatpak install flathub com.orcaslicer.OrcaSlicer
flatpak run com.orcaslicer.OrcaSlicer
```

It can also be installed through graphical software managers (KDE Discover, GNOME Software, etc.) when Flathub is enabled. Search for **OrcaSlicer** in your software center.

### AppImage

AppImages are published for both **x86_64** and **aarch64** (ARM64). Pick the file matching your CPU — the ARM64 build has `aarch64` in its name (e.g. `OrcaSlicer_Linux_AppImage_Ubuntu2404_aarch64_*.AppImage`).

 1. Download App image from the [releases page](https://github.com/OrcaSlicer/OrcaSlicer/releases).
 2. Double click the downloaded file to run it.

 3. If you run into trouble executing it, try this command in the terminal:
    `chmod +x /path_to_appimage/OrcaSlicer_Linux.AppImage`

# How to Compile

All updated build instructions for Windows, macOS, and Linux are now available on the official [OrcaSlicer Wiki - How to build](https://www.orcaslicer.com/wiki/how_to_build) page.

Please refer to the wiki to ensure you're following the latest and most accurate steps for your platform.

# Klipper Note

If you're running Klipper, it's recommended to add the following configuration to your `printer.cfg` file.

```gcode
# Enable object exclusion
[exclude_object]

# Enable arcs support
[gcode_arcs]
resolution: 0.1
```

# Supports

**OrcaSlicer** is an open-source project, and we're deeply grateful to all our sponsors and backers.  
Their generous support helps fund filaments and other essential 3D printing materials for the project.  
Thank you! :)

## Sponsors

<table>
<tr>
<td>
<a href="https://qidi3d.com/" style="display:inline-block; border-radius:8px; background:#fff;">
  <img src="SoftFever_doc\sponsor_logos\QIDI.png" alt="QIDI" width="100" height="100">
</a>
</td>
<td>
<a href="https://bigtree-tech.com/" style="display:inline-block; border-radius:8px; background:#222;">
    <img src="SoftFever_doc\sponsor_logos\BigTreeTech.png" alt="BIGTREE TECH" width="100" height="100">
</a>
</td>
</tr>
</table>

## Backers:

**Ko-fi supporters** ☕: [Backers list](https://github.com/user-attachments/files/16147016/Supporters_638561417699952499.csv)

## Support the project

<a href="https://github.com/sponsors/SoftFever"><img src="https://img.shields.io/badge/GitHub%20Sponsors-30363D?style=flat&logo=GitHub-Sponsors&logoColor=EA4AAA" height="50"></a>  
<a href="https://ko-fi.com/G2G5IP3CP"><img src="https://img.shields.io/badge/Support_me_on_Ko--fi-FF5E5B?style=flat&logo=ko-fi&logoColor=white" height="50"></a>  
<a href="https://paypal.me/softfever3d"><img src="https://img.shields.io/badge/PayPal-003087?style=flat&logo=paypal&logoColor=fff" height="50"></a>

## Some Background

Open-source slicing has always been built on a tradition of collaboration and attribution. [Slic3r](https://github.com/Slic3r/Slic3r), created by Alessandro Ranellucci and the RepRap community, laid the foundation. [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) by Prusa Research built on Slic3r and acknowledged that heritage. [Bambu Studio](https://github.com/bambulab/BambuStudio) in turn forked from PrusaSlicer, and [SuperSlicer](https://github.com/supermerill/SuperSlicer) by @supermerill extended PrusaSlicer with community-driven enhancements. Each project carried the work of its predecessors forward, crediting those who came before.

OrcaSlicer began in that same spirit, drawing from BambuStudio, PrusaSlicer, and ideas inspired by CuraSlicer and SuperSlicer. But it has since grown far beyond its origins. Through relentless innovation — introducing advanced calibration tools, precise wall and seam control, tree supports, adaptive slicing, and hundreds of other features — OrcaSlicer has become the most widely used and actively developed open-source slicer in the 3D printing community. Many of its innovations have been adopted by other slicers, making it a driving force for the entire industry.

The OrcaSlicer logo was designed by community member [Justin Levine](https://github.com/jal-co).

# License

- **OrcaSlicer** is licensed under the GNU Affero General Public License, version 3.
- The **GNU Affero General Public License**, version 3 ensures that if you use any part of this software in any way (even behind a web server), your software must be released under the same license.
- OrcaSlicer includes a **pressure advance calibration pattern test** adapted from Andrew Ellis' generator, which is licensed under GNU General Public License, version 3. Ellis' generator is itself adapted from a generator developed by Sineos for Marlin, which is licensed under GNU General Public License, version 3.
- The **Bambu networking plugin** is based on non-free libraries from BambuLab. It is optional to OrcaSlicer and provides extended functionalities for Bambulab printer users.
