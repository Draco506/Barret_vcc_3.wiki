🛠️ Global Installation Guide

Primary Maintainer: [@SystemAdmin]

Applies to: All Aetheria Systems Software Suites
Latest Revision: March 2024

This guide provides the standard procedures for installing Aetheria software across development workstations, local simulation environments, and physical hardware nodes.

📋 1. Environment Preparation

Before installing any specific project (like Apex-Climb or ASV-OS), your environment must be "Aetheria-Ready."
Universal Toolchain: Ensure you have the aetheria-cli installed:

bash
curl -sSL https://get.aetheria.systems | sh
Use code with caution.

Docker Registry: Authenticate with our private container registry:
bash
aetheria-cli auth login --registry hub.aetheria.systems
Use code with caution.

📦 2. Standard Software Installation

Most Aetheria projects follow a unified build pattern. Use the following workflow for a clean setup:
Clone with Submodules: Our repos are modular. Never skip the --recursive flag.

bash
git clone --recursive https://github.com[PROJECT_NAME].git
Use code with caution.

Dependency Synchronization:

bash
cd [PROJECT_NAME]
aetheria-cli sync-deps
Use code with caution.

Build Execution:
bash
colcon build --merge-install --cmake-args -DPLATFORM=X1_GEN2
Use code with caution.

🤖 3. Hardware-Side Installation

For deploying code directly to a Spider-Vane X1 unit:
Step A: Tethering: Connect via the Neuro-Link bridge or encrypted Wi-Fi (SSID: AETHERIA_FIELD_EXT).
Step B: The Flash Protocol:
Put the robot in Standby Mode (Leds flashing Amber).
Execute: aetheria-deploy flash --target robot_id_042.
Step C: Integrity Check: The system will automatically run a checksum against the safety_kernel. If this fails, the robot will lock all magnetic joints for safety.

🧪 4. Simulation Installation
If you are testing without physical hardware, you must install the Aetheria Void physics engine:
Download the void-engine-assets (approx. 12GB).
Install the Gazebo Ignition plugin for Aetheria.
Run void-launch --world offshore_rig_v3.

⚠️ Installation Safety Rules
Never install unverified third-party libraries on a production robot.
Always back up the calibration.json file before flashing new firmware.
Always perform a "Dry Run" in the simulation before pushing code to a robot at height.
