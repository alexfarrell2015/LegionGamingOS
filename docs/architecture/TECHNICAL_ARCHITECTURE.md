Legion Gaming OS — Technical Architecture

Document version: 0.1
Status: Initial Architecture Proposal
Target device: Lenovo Legion Y700 Gen 5 (TB323FU)
Platform: ARM64 / Qualcomm Snapdragon 8 Elite Gen 5

---

1. Architectural Vision

Legion Gaming OS is designed as a modular ARM64 gaming operating system.

The system will combine a Linux foundation, a console-oriented gaming interface, a desktop environment, a unified game library, multiple gaming runtimes, and centralized hardware performance management.

The architecture follows one fundamental principle:

One operating system. One game library. Multiple gaming platforms.

Complex execution technologies should remain hidden behind a unified user experience.

Users should not need to understand compatibility layers, graphics translation, drivers, or runtime configuration to launch a supported game.

2. High-Level System Architecture

The system is divided into seven major layers.

1. Hardware and Firmware Layer
2. Linux Kernel and Driver Layer
3. Operating System Services
4. Legion System Interface
5. Gaming Runtime Layer
6. Legion Game Center
7. User Experience Layer

Each layer must have clearly defined responsibilities and interfaces.

3. Hardware and Firmware Layer

Initial target hardware:

- Lenovo Legion Y700 Gen 5.
- Qualcomm Snapdragon 8 Elite Gen 5.
- ARM64 CPU architecture.
- Qualcomm Adreno GPU.
- Integrated display and touchscreen.
- Integrated audio, wireless connectivity, and power management.

Hardware-specific functionality must be separated from the general operating system architecture.

Future device support should be implemented through dedicated hardware support packages rather than rewriting the entire operating system.

4. Linux Kernel and Driver Layer

The initial development strategy is to reuse existing Linux support for the target device.

The project will evaluate and build upon:

- Mainline Linux kernel support.
- Device trees and hardware descriptions.
- Qualcomm platform drivers.
- Adreno GPU support.
- Mesa and Turnip graphics drivers.
- Vulkan support.
- Audio and wireless drivers.
- Power management and thermal controls.

The existing community project "tb323fu-linux" is a primary research candidate for the initial hardware foundation.

Its code, patches, documentation, and licenses must be audited before integration.

The project should avoid unnecessary kernel forks and prefer upstream-compatible improvements.

5. Operating System Foundation

The operating system foundation must provide:

- ARM64 userspace.
- Package management.
- System services.
- Device management.
- Networking.
- Audio services.
- Display management.
- Storage management.
- User permissions.
- System updates.
- Recovery mechanisms.

The final base distribution has not yet been selected.

Candidate distributions will be evaluated according to hardware compatibility, package availability, maintenance, performance, and integration requirements.

6. Legion System Interface

The Legion System Interface will act as the central communication layer between the user interface and system services.

Its responsibilities include:

- Reading hardware information.
- Managing system profiles.
- Communicating with performance services.
- Launching and monitoring games.
- Managing installed runtimes.
- Accessing compatibility profiles.
- Reporting system status.
- Coordinating system updates.

The interface should expose documented APIs and avoid direct hardware control from the user interface.

Privileged operations must use controlled system services with explicit permissions.

7. User Experience Layer

The operating system will provide two primary environments.

7.1 Gaming Mode

A controller-friendly interface inspired by SteamOS.

Core functionality:

- Unified game library.
- Game artwork and metadata.
- Game installation and updates.
- Quick launch.
- Performance profiles.
- Controller navigation.
- Download management.
- System settings.
- Compatibility information.

Gaming Mode should prioritize fast navigation, minimal interaction, and low background resource consumption.

7.2 Desktop Mode

A full desktop environment.

The initial candidate is KDE Plasma.

Core functionality:

- Desktop and window management.
- File manager.
- Web browser.
- Terminal.
- Package management.
- External display support.
- External storage.
- Keyboard and mouse support.
- Desktop applications.

Switching between Gaming Mode and Desktop Mode should not require a full system reboot.

8. Legion Game Center

Legion Game Center is the unified gaming library and management application.

It must remain independent of individual gaming runtimes.

Its responsibilities include:

- Importing games.
- Installing and removing games.
- Game identification.
- Metadata and artwork.
- Game launch configuration.
- Runtime selection.
- Compatibility checks.
- Per-game settings.
- Save management.
- Backup management.
- Update management.

Every game should have one unified game card regardless of its execution environment.

Runtime information may be displayed as secondary technical metadata.

The user should not be required to manually select a runtime in normal operation.

9. Gaming Runtime Architecture

Gaming runtimes must be modular.

Each runtime will communicate with Legion Game Center through a common integration interface.

Potential runtime categories:

9.1 Native Linux ARM64

Priority execution environment.

Games compiled for Linux ARM64 should run directly through the native operating system wherever possible.

9.2 macOS ARM64

Machlator is an experimental research candidate.

It aims to provide an environment for executing compatible macOS ARM64 applications on Linux ARM64.

Its integration requires testing on the target hardware.

Intel-only macOS applications are outside the initial target.

9.3 x86-64 Compatibility

Research candidates include:

- FEX.
- Wine.
- Proton.
- DXVK.
- VKD3D-Proton.
- Mesa and Vulkan.

The exact combination will depend on application architecture, graphics APIs, dependencies, and hardware capabilities.

No universal x86-64 game compatibility is assumed.

9.4 Nintendo Switch 1

Research will focus on technically viable native execution, compatibility implementations, and recompilation approaches.

The architecture must account for Horizon OS services, graphics translation, and the Nintendo NVN graphics environment.

9.5 Nintendo Switch 2

A separate research track.

Switch 2 support must not be assumed to share the same compatibility level or implementation strategy as Switch 1.

9.6 Remote Gaming

Potential technologies:

- Steam Remote Play.
- Sunshine.
- Moonlight.

Remote gaming will allow the tablet to act as a streaming client for games running on another computer.

Remote gaming must be presented as a separate execution category within the unified library.

10. Legion Performance Manager

A centralized hardware and gaming performance service.

Planned capabilities:

- Eco mode.
- Balanced mode.
- Turbo mode.
- Per-game profiles.
- CPU performance management.
- GPU performance management.
- FPS targets.
- Resolution configuration.
- Frame pacing.
- Thermal monitoring.
- Cooling accessory integration where supported.

All hardware controls must respect firmware, driver, and thermal safety limitations.

Performance configurations must be tested on real hardware.

11. Legion Compatibility Database

A shared database of game compatibility information.

Each profile should include:

- Game identifier.
- Game version.
- Device model.
- Runtime.
- Runtime version.
- Kernel version.
- Graphics driver version.
- Resolution.
- Graphics settings.
- Performance results.
- Known issues.
- Testing information.

Compatibility levels:

1. Experimental
2. Community Verified
3. Team Verified
4. Recommended

Profiles must be versioned and validated before application.

Community profiles must not execute arbitrary scripts with unrestricted system privileges.

12. System Updates and Recovery

The update architecture must support:

- Operating system updates.
- Kernel and driver updates.
- Legion application updates.
- Runtime updates.
- Compatibility database updates.
- Integrity verification.
- Signed release packages.
- Recovery and rollback.

An interrupted update must not leave the device in an unrecoverable state.

A/B updates or another reliable rollback mechanism should be evaluated.

13. Security and Reliability

The system must follow these principles:

- Least-privilege permissions.
- Verified update packages.
- Clear separation of system and user data.
- Controlled privileged services.
- Runtime isolation where practical.
- Safe handling of imported game files.
- Recovery procedures.
- No execution of untrusted community scripts without explicit validation.

14. Development Strategy

Development will proceed incrementally.

Initial priorities:

1. Audit existing TB323FU Linux support.
2. Establish a reproducible Linux development and testing environment.
3. Verify GPU acceleration and Vulkan.
4. Define the operating system foundation.
5. Build the first Legion Gaming Mode prototype.
6. Implement the initial Legion System Interface.
7. Develop the unified game library.
8. Integrate and validate gaming runtimes.

The project must prioritize working hardware-tested milestones over feature quantity.

15. Architectural Status

The architecture described in this document is a proposal.

It does not represent completed functionality or guaranteed compatibility.

Technology choices may change as research and hardware testing provide new evidence.

All major architectural decisions should be documented and reviewed.

---

Legion Gaming OS

Bringing PC gaming ambitions to ARM64 devices.
