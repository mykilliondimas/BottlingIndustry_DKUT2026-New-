# Bottling Industry Digital Twin - User Manual

## Download

1. Download the latest Windows app ZIP from the project's Google Drive distribution link: **[Google Drive download link — pending]**. The Drive file must be shared with you by the project owner; repository source-code downloads are not app installers.
2. Extract the entire ZIP to a folder you can write to, for example `Documents\BottlingProductionPlant`. Keep the extracted files together.
3. Double-click `BottlingProductionPlant.exe` to launch the app. Do not run it from inside the ZIP.

Windows may show a SmartScreen warning if the app is not signed with a certificate Windows trusts. Only continue if the Google Drive file came from the project owner and you trust its publisher.

## Requirements

- 64-bit Windows 10 or Windows 11 PC.
- Siemens PLCSIM Advanced and its required components, installed and licensed separately, for PLC-connected operation.
- Access to a virtual PLC instance configured for your own TIA Portal project.

**TIA Portal demonstration project:** Any TIA Portal project file supplied with a release is for demonstration only. Its contents may be revised with app updates; do not use it as your production project. Create and maintain your own TIA Portal project, configure it for your PLC and PLCSIM Advanced installation, and keep it outside the app's installation folder. Back up your project before updating the app.

The release ZIP includes the app's required PLCSimUnity helper files. Siemens PLCSIM Advanced itself is not included. Install and configure it using its authorized installer and documentation. Redistribution of third-party helper/runtime files must comply with their respective licenses.

## Start a simulation

1. Start the app. On desktop, open the dashboard's **PLC Connection** button to see helper, shared-memory, and PLC status.
2. The app starts its bundled `PLCSimUnity.exe` helper in the background. Use **Running instances** in the PLC Connection popup to select an available instance, then choose **Apply instance and reconnect**. If the helper does not expose an instance list, enter the exact instance name manually. The popup also previews the WinCC screen feed and indicates whether live frames are arriving.
3. Confirm your virtual CPU is powered on and in **RUN**. The app-launched helper's control-center and telemetry windows are hidden; a helper you started separately is not managed or hidden by the app.
4. For VR, the existing startup panel still checks PLC readiness before starting. Desktop can enter the scene without a PLC connection; PLC-connected operation requires the Siemens service and virtual PLC to be available.

If the helper cannot access shared memory, run the app and PLCSimUnity at the same Windows privilege level. Only try **Run as administrator** for both if normal launch does not work. If an instance cannot be selected, confirm it is running in PLCSIM Advanced and refresh/reopen the PLC Connection popup.

## Desktop controls

| Action | Control |
|---|---|
| Orbit the view | Hold and drag the right mouse button |
| Pan the view | Hold and drag the middle mouse button |
| Zoom | Mouse wheel |
| Move around | W/A/S/D or arrow keys |
| Move vertically | Q down, E up |
| Move faster | Hold Shift |
| Play or restart the production-plant animation | **Run Industry** button in the top-right scene toolbar |
| Upright a fallen bottle | Click **Pick up bottle** above it, or click the bottle |
| Move an upright bottle | Left-click and drag |
| Reset movable objects, scene bottles, camera, and stop/rewind the plant animation | **Reset Scene** button |
| Reset camera only | R |
| Toggle fullscreen | F or the **Fullscreen** button |
| Show or hide help | H or the **Help** button |
| Close settings / return from fullscreen | Esc |
| Switch between desktop and VR camera modes | On-screen mode button or F8; in VR, press X on the left controller |

**Run Industry** starts the production-plant animation and loops it continuously; clicking the button again restarts it. This visual animation is separate from PLC-connected operation: connecting to the PLC and running the virtual CPU are still required for PLC-driven simulation.

To operate the WinCC screen in VR, point either controller at the 3D HMI display and squeeze its trigger; releasing the trigger releases the press. On Windows, WinCC Runtime must be running and its window available for input forwarding.

To connect components, click a connector endpoint, then click the compatible endpoint. The connector snaps into place; clicking either end of a connected pair disconnects it. In VR, select one endpoint and then select the compatible endpoint. The app checks connector standard, keying, gender, and occupancy before connecting; incompatible attempts display feedback. Selecting a cable connector deploys its cable from the rack.

In VR, fallen bottles show a **PICK UP BOTTLE** prompt above them; select that prompt or grab the bottle to turn it upright. The desktop **Reset Scene** button stops the plant animation and returns it to its first frame, restores movable objects and all production-line bottles to their starting positions, then resets the desktop camera; **R** resets only the camera.

Use the top-right **Settings** button to adjust display mode and size, graphics quality, frame rate, and camera controls. Settings are saved on this Windows account. Close the app with its window close button or **Alt+F4**.

## Get a later release

Google Drive is the intended source for app ZIP downloads. The in-app updater has **not yet been switched**: the current implementation still checks GitHub Releases and would download updates from GitHub. Until a Drive-based version check and download have been configured and tested, get new versions manually from the project owner's Google Drive link above, close the app, extract the new ZIP to a writable folder, and launch the new executable. The Drive-based in-app update feature is pending the public Drive link and version/checksum manifest.

Keep the app in a folder your Windows account can write to, such as a folder under `Documents`; installing under `Program Files` can prevent updates or replacement. Keep the extracted files together and do not run the app from inside the ZIP.

## Troubleshooting

- **A startup check is red:** Follow the diagnostic hint displayed on the panel. Check that PLCSimUnity is running and connected, and that the configured virtual CPU is in RUN.
- **The app or helper is blocked:** Confirm the ZIP came from the project owner's Google Drive link. Windows may require you to approve the publisher or use an administrator account according to your organization's policy.
- **The screen is blank or performance is poor:** Open **Settings** and choose a lower graphics quality or display resolution.
- **The taskbar still shows an old icon:** Close the app, unpin the old shortcut, launch the new build, and pin the new shortcut.
- **More help:** Open an issue in the project's GitHub Issues page and include the app version and the startup-check message. Do not attach credentials, license keys, or private PLC configuration.

## Project and developer reference

This manual covers the Windows player. Developers working with the Unity source can use the [project architecture and source guide](PROJECT-ARCHITECTURE.md) for the repository tree, script/class responsibilities, key function map, Unity and realvirtual dependencies, and PLC/HMI/XR runtime flow. Open the project with the Unity version recorded in `ProjectSettings/ProjectVersion.txt`; the guide also explains which repository folders are Unity samples, vendor package code, and generated working data.

## Privacy and release contents

The release ZIP contains the built Windows player (with the desktop application icon embedded in the executable), a copy of the desktop icon artwork, its runtime data and required runtime dependencies, this manual, and the Project2 PLC demonstration project folder. It does not contain the Unity Editor project, scenes as editable project files, source-control metadata, or the developer's local Unity cache. Unity's compiled managed assemblies and application data are part of the player and may be inspectable with third-party tools; a build cannot guarantee that all implementation details are secret. Do not put passwords, API keys, private certificates, or other secrets in Unity assets or application configuration.
