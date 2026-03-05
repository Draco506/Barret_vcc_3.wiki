🕹️ Wiki: Operations & Usage Manual

Project: Apex-Climb / ASV-OS

User Access Level: Field Technician / Developer
Safety Status: 🚨 Standard Safety Protocols Apply
This page serves as the official guide for operating Aetheria Systems hardware and interacting with our core software suites in both simulated and real-world environments.

🚀 1. Powering On & Initialization

Before engaging any software, the Spider-Vane X1 must pass its physical boot sequence:
Hard Reset: Toggle the primary power switch located under the "Spine" chassis.
LED Status Check:

🔵 Solid Blue: System Ready.
🟡 Flashing Amber: Standby / Waiting for Command.
🔴 Pulse Red: Critical Hardware Fault (Check Troubleshooting).

Command Link: Establish a session via the Aetheria CLI:

bash
aetheria-cli connect --device spider-vane-042
Use code with caution.

🧗 2. Standard Locomotion (Apex-Climb)

To move the unit, you must specify a target coordinate or an autonomous "Routine."
Manual Traversal:

bash
# Move 5 meters upward along the vertical axis
apex-cli move --vector "+z" --distance 5m --speed slow
Use code with caution.

Surface Mapping:

Before a long-distance climb, run a surface scan to identify low-friction zones:

bash
apex-cli scan-surface --radius 10m --type ultrasonic
Use code with caution.

The "Gecko-Lock":

In the event of high winds, manually engage maximum adhesion:

bash
apex-cli set-grip --mode maximum --anchor true
Use code with caution.

📊 3. Data Collection & NDT

The primary use case for Aetheria units is Non-Destructive Testing (NDT).

Start Inspection:

asv-inspect start --routine blade-scan-alpha
Live Telemetry:
View the real-time structural heat map at http://localhost:3000/live-view.
Data Uplink:
Once the mission is complete, sync data to the Cloud-Link:

bash
asv-data sync --project turbine-farm-b --priority high
Use code with caution.

💻 4. Developer Usage (Simulation)

To test new code without risking a $250k robot, use the Aetheria Void environment:
Launch Sim: ros2 launch asv_simulation world:=offshore_rig
Inject Faults: Use the sim-tool to test how your code handles a motor failure:

bash
void-sim inject-fault --component leg_3 --type motor_stall
Use code with caution.

🛑 5. Emergency Shutdown

There are three ways to stop a unit immediately:
Software Kill: Ctrl+C in the CLI or the aetheria-cli emergency-stop command.
Physical E-Stop: Large red button on the Neuro-Link bridge.
Dead-Man Switch: If the heartbeat signal from your workstation is lost for >500ms, the robot will automatically engage "Mechanical Lock" and freeze in place.