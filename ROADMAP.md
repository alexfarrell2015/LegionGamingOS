Legion Gaming OS — Development Roadmap

Project Mission

Build an open-source ARM64 gaming operating system that transforms supported tablets into portable gaming consoles.

The project prioritizes native execution, a unified gaming experience, hardware optimization, and a modular architecture.

---

Phase 0 — Project Foundation

Status: In Progress

- [x] Create the public GitHub repository.
- [x] Establish the project vision and mission.
- [x] Publish the initial README.
- [ ] Define the technical architecture.
- [ ] Establish contribution guidelines.
- [ ] Create the development roadmap.
- [ ] Audit existing Linux support for Lenovo Legion Y700 Gen 5.
- [ ] Identify reusable upstream projects and their licenses.

Phase 1 — Hardware and Linux Foundation

Goal: Establish a reliable Linux foundation for the target device.

- Evaluate existing TB323FU Linux support.
- Audit kernel, device tree, firmware, and hardware drivers.
- Verify display, touchscreen, audio, Wi-Fi, Bluetooth, USB-C, and power management.
- Evaluate GPU acceleration and Vulkan support.
- Test thermal management and performance controls.
- Establish safe boot, recovery, and rollback procedures.
- Preserve the original Android installation during initial development.

Exit criteria: A documented and repeatable Linux boot and testing environment.

Phase 2 — Legion Gaming OS Core

Goal: Build the operating system foundation and user experience.

- Define the base Linux distribution.
- Establish system services and configuration management.
- Implement Gaming Mode and Desktop Mode.
- Design controller-first navigation.
- Implement seamless switching between operating modes.
- Establish system update and recovery mechanisms.

Exit criteria: A stable bootable system with functional Gaming Mode and Desktop Mode prototypes.

Phase 3 — Legion Game Center

Goal: Create one unified gaming library.

- Game discovery and import.
- Game installation and removal.
- Automatic game identification.
- Game cards, artwork, metadata, and categories.
- Per-game settings.
- Save management and backups.
- Runtime selection based on compatibility information.

Exit criteria: Users can manage and launch supported games from one interface.

Phase 4 — Gaming Runtime

Goal: Build a modular execution environment.

Research, integrate, and test:

- Native Linux ARM64 games.
- macOS ARM64 compatibility through Machlator.
- x86-64 compatibility through suitable translation and compatibility layers.
- Nintendo Switch 1 compatibility solutions.
- Nintendo Switch 2 compatibility research.
- Remote gaming through streaming technologies.

Each runtime must be independently tested and integrated only when technically viable.

Exit criteria: At least one additional non-native gaming environment successfully integrated into Legion Game Center.

Phase 5 — Legion Performance Manager

Goal: Provide centralized hardware and game optimization.

- Eco, Balanced, and Turbo profiles.
- Per-game performance profiles.
- CPU and GPU power management.
- Frame-rate targets and frame pacing.
- Resolution and graphics configuration.
- Thermal monitoring and safety limits.
- Cooling accessory integration where supported.

Exit criteria: Reliable per-game performance configuration with measurable results.

Phase 6 — Compatibility Database

Goal: Build a community-driven game compatibility platform.

- Game and version identification.
- Device and hardware information.
- Runtime and driver versions.
- Tested graphics settings.
- FPS and performance measurements.
- Compatibility ratings.
- Community submissions and verification.

Compatibility levels:

- Experimental
- Community Verified
- Team Verified
- Recommended

Exit criteria: A functioning compatibility database with validated game profiles.

Phase 7 — OTA Updates and Recovery

Goal: Make the operating system maintainable and reliable.

- Signed update packages.
- Integrity verification.
- System and component updates.
- Recovery mechanisms.
- Rollback support.
- Version management.

Exit criteria: A tested update and recovery workflow.

Phase 8 — Community Beta

Goal: Prepare the project for external testing.

- Publish installation documentation.
- Establish bug reporting templates.
- Recruit testers.
- Collect hardware and game compatibility reports.
- Improve stability and performance.
- Publish beta releases.

Exit criteria: A reproducible installation and testing process for external users.

Phase 9 — Expansion

Goal: Expand beyond the initial target device.

- Support additional Legion Y700 generations.
- Evaluate other ARM64 gaming tablets.
- Develop hardware abstraction layers.
- Improve runtime compatibility.
- Expand community contributions.

Exit criteria: A documented process for bringing up additional supported devices.

---

Development Principles

1. Prioritize native ARM64 execution.
2. Reuse mature upstream projects whenever possible.
3. Avoid unnecessary rewrites.
4. Keep hardware-specific components modular.
5. Never sacrifice device safety for performance.
6. Verify compatibility through real hardware testing.
7. Do not advertise experimental features as stable.
8. Keep the system open, documented, and maintainable.

---

Current Priority

Phase 0 — Project Foundation

The immediate focus is technical research, architecture definition, and preparation of the development environment.

The project will progress through verified milestones rather than unsupported feature promises.

---

Legion Gaming OS — Bringing PC gaming ambitions to ARM64 devices.
