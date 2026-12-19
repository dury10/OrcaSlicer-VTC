# Changelog — CN3D Predictive VTC

Development record for this experimental branch. Software tests, simulations, full application compilation and physical printer validation are distinct milestones.

## Alpha v0.3 — 2026-12-19

### Added
- Optional bounded temporary setpoint shaping for faster heating and cooling, with a planned release at a move boundary.
- Filament-specific transition profile: heating/cooling approach constants, validated release delay, temporary offset, tolerance and command interval.
- Offline transition fitting from calibration CSV data and synthetic C++/Python transition tests.
- Engineering progress, Windows installation/community testing and Klipper/Moonraker calibration guides.

### Behavior and safeguards
- Shaping is disabled by default; the v0.2 episode planner is retained unless a validated profile enables shaping.
- Candidate transitions are evaluated against predicted response and rejected if modeled delayed release violates the allowed band.
- Temporary targets stay within configured deviation, filament minimum and normal nozzle-temperature ceiling. Firmware PID remains in control; no direct heater-power commands or new blocking waits.

### Verification
- Synthetic 230→210 °C comparison: entry into the 1 °C target band at 6.7 s for conventional control versus 4.1 s for shaped control (~39% earlier); modeled minimum 210.22 °C. These are simulation results, not measured hotend performance.
- See [GitHub Actions](https://github.com/dury10/OrcaSlicer-VTC/actions) for full Windows build status. Real-hardware transition and print validation remain pending.

## Alpha v0.2 — 2026-12-18 (internal; public build skipped)

### Changed
- Adaptive partial compensation: evaluate smaller temperature reductions if the ideal reduction cannot fit the available thermal-response and recovery time.
- Nested low-flow episodes and terminal low-flow behavior revised to avoid unnecessary resets to nominal temperature.
- Predictive recovery and calibration-dependent feasibility retained; genuinely unhelpful short variations remain filtered.

### Verification
- Internal planner, mock-adapter and calibration math testing; replay of the supplied cone and Calicat G-code captures.
- G-code replay checks command targets and motion preservation, not actual melt temperature or surface finish.
- Proceeded directly to v0.3 for the next public experimental Windows build.

## Alpha v0.1 — initial experimental build

### Added
- Predictive volumetric-flow temperature mapping anchored to configured maximum filament flow and nominal nozzle temperature.
- Thermal lookahead, asymmetric response rates, threshold/dwell filtering and bounded, non-blocking temperature commands.
- Filament-specific settings, reviewed-source integration script, Klipper macro and Moonraker calibration runner.
- Initial Windows x64 portable compilation and project documentation.

### Findings
- Initial cone and variable-flow geometry G-code checks highlighted unexpected temperature restoration near the end and the need to improve behavior across sustained, nested and intra-layer flow changes.
- Initial tests used default parameters without hardware-specific thermal calibration. These findings motivated the adaptive and transition-shaping changes above.

## Known limitations

- Approximate nominal segment timing; not exact acceleration-aware firmware execution.
- Single logical tool support; incompatible commands may cause the planner to skip compensation.
- Temperature mapping, safe flow capability and thermal response must be validated independently.
- Surface-finish and layer-bond improvement remain goals, not established results.
