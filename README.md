🚀 Project NovaLand

Universal Android ROM Porting Framework

Bringing Android ROMs from different devices to legacy and modern hardware.

Project NovaLand is an experimental, modular Android ROM porting framework designed to assist developers in adapting ROMs from donor devices to target devices with different hardware configurations, partition layouts and Android architectures.

It aims to simplify ROM porting for both Treble and Pre-Treble devices, including legacy devices with integrated system and vendor components.

---

✨ Features

- ARM32 and ARM64 architecture analysis.
- Treble and Pre-Treble device support.
- Integrated and separated System/Vendor layouts.
- ROM extraction and filesystem analysis.
- Donor and target compatibility analysis.
- Android boot image inspection.
- Ramdisk analysis.
- Modular compatibility patching.
- Filesystem image handling.
- JSON compatibility reports.

📱 Architecture Support

Architecture| Description
ARM32| 32-bit ARM
ARM64| 64-bit ARM
AArch64| 64-bit ARM execution environment
armeabi-v7a| Android 32-bit ABI
arm64-v8a| Android 64-bit ABI

Architecture detection does not guarantee ROM compatibility.

🏗️ Treble & Pre-Treble

NovaLand is designed to analyze different Android partition architectures.

Configuration| Description
Treble| Framework and vendor separation
Pre-Treble| Legacy integrated architecture
System/Vendor| Separate partition images
Integrated Vendor| Vendor components inside System
Dynamic Partitions| Logical Android partitions

🛠️ Requirements

- Debian or another Linux distribution.
- Python 3.
- e2fsprogs.
- erofs-utils.
- Brotli.
- LZ4.
- Unzip.

📥 Installation

Update package repositories:

sudo apt update

Install dependencies:

sudo apt install python3 python3-venv python3-pip \
  e2fsprogs erofs-utils brotli lz4 unzip git

Extract the project:

unzip NovaLand.zip
cd NovaLand

🧪 Running Tests

Execute the automated test suite:

python3 -m unittest discover -s tests -v

Tests should be executed before attempting ROM analysis.

⚙️ ROM Analysis

NovaLand provides a donor/target analysis interface.

Example:

python3 novaland.py analyze \
  --donor doadora.zip \
  --target stock.zip \
  --target-boot boot.img

Arguments

Argument| Description
"--donor"| Donor ROM archive
"--target"| Target device Stock ROM
"--target-boot"| Original boot image from target device

The analysis process is intended to identify architectural, filesystem, partition and compatibility differences between the donor and target.

📂 Project Structure

NovaLand/
├── novaland.py
├── requirements.txt
├── README.md
├── config/
├── core/
├── adapters/
│   ├── treble/
│   ├── pre_treble/
│   ├── system_vendor/
│   ├── arm32/
│   └── arm64/
├── devices/
├── donors/
├── patches/
├── tests/
├── workspace/
└── output/

🧬 Development Roadmap

0.1 — Foundation

- [ ] CLI.
- [ ] ROM extraction.
- [ ] Architecture detection.
- [ ] Partition analysis.
- [ ] Device profiles.
- [ ] Donor/target comparison.
- [ ] JSON reports.

0.2 — Adaptation Engine

- [ ] Modular patch system.
- [ ] Init configuration analysis.
- [ ] Property adaptation.
- [ ] SELinux analysis.
- [ ] System/Vendor adaptation.

0.3 — Boot Integration

- [ ] Boot image inspection.
- [ ] Ramdisk extraction.
- [ ] Fstab analysis.
- [ ] Boot image reconstruction.

0.4 — Image Builder

- [ ] EXT4 support.
- [ ] EROFS support.
- [ ] Sparse image handling.
- [ ] Image reconstruction.

0.5 — Device Adaptation

- [ ] Treble adapters.
- [ ] Pre-Treble adapters.
- [ ] ARM32 adapters.
- [ ] ARM64 adapters.

1.0 — Initial Stable Release

- [ ] Automated compatibility workflow.
- [ ] Tested device profiles.
- [ ] Complete documentation.

🎯 Initial Target Device

Samsung Galaxy J2 Pro 2018

Property| Value
Model| SM-J250M
Codename| j2y18lte
SoC| Qualcomm Snapdragon 425
Platform| MSM8917
Architecture| ARM32
Treble| Non-Treble

The first experimental porting target is the Samsung Galaxy J2 Pro, with investigations into adapting ROMs from other manufacturers, including Xiaomi MIUI.

⚠️ Disclaimer

Project NovaLand is an experimental community development project.

- Not affiliated with Samsung, Google, Xiaomi or other manufacturers.
- Universal ROM compatibility is not guaranteed.
- Donor firmware components may have separate licensing restrictions.
- Always preserve original firmware backups.
- Do not flash untested images onto physical devices.

🤝 Contributions

Contributions, bug reports, device profiles, compatibility patches and documentation improvements are welcome.

📜 License

The original Project NovaLand source code is intended to use the GNU General Public License v3.0 (GPL-3.0).

Third-party components and proprietary firmware remain subject to their respective licenses.

---

<p align="center">Project NovaLand

Making Android ROM Porting More Accessible.

</p>
