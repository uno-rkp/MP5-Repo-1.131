# XPlanar Lego Minifigure Assembly & Vision System

TwinCAT 3 automation projects for a two-PLC Beckhoff XPlanar cell that transports, presses, inspects, and aligns Lego minifigures using GigE Vision and ADS-coordinated servo axes.

## Repository Structure

- [`XplanarAauHw/`](XplanarAauHw/) — **C6032 (Primary PLC)**
  - Beckhoff XPlanar mover control (`Plc1/01_Xplanar/`, `Plc1/POUs/MAIN.TcPOU`)
  - GigE Vision (`VCS2031-2000`) height/connection inspection (`Plc1/POUs/PressVision.TcPOU`)
  - Head orientation & HSV face alignment (`Plc1/POUs/HeadRotateVision.TcPOU`)
  - Vision task coordinator (`Plc1/POUs/Vison.TcPOU`, 3 ms `VisionTask`)
  - TwinSAFE EL6900 safety configuration (`Safety1/`)
- [`plzworknow/`](plzworknow/) — **CX9240 (Secondary Motion PLC)**
  - `PLC_TcMotion/POUs/MAIN.TcPOU`: NC motion control for **Motor 1** (vertical press with homing) and **Motor 2** (head rotation), communicating with the C6032 via ADS (`GVL_Press` and `GVL_Rot` on port `851`).
- [`docs/`](docs/) — Workflow diagrams:
  - [`docs/Pressvision.drawio`](docs/Pressvision.drawio) — GigE Vision height/connection verification (`PressVision`)
  - [`docs/HeadRotateVision.drawio`](docs/HeadRotateVision.drawio) — Head ROI & HSV face alignment (`HeadRotateVision`)
  - [`docs/PressFlow.drawio`](docs/PressFlow.drawio) — CX9240 homing, press & head-rotation motion control (`plzworknow`)

## System Overview

1. **Press Verification (`PressVision`)**: Captures a frame from the VCS2031-2000 camera, estimates background brightness from edge strips, applies an adaptive binary threshold, extracts contours, and checks whether the combined bounding-box height is within ±1% of the 1800 px target height (`bLegoConnected`).
2. **Head Orientation (`HeadRotateVision`)**: Reuses the clean RGB and binary frames from `PressVision`, locates the head inside a configured pixel ROI, segments dark facial features from the yellow head in HSV space, computes the cylindrical face angle from the center-of-mass offset, and outputs the required motor rotation angle (or a 120° blind-search step if the face is turned away).
3. **Press & Rotation Execution (`plzworknow`)**: Homes Motor 1 via `HomeSwitch1` (+50° backoff), then runs two parallel 100 ms ADS polling loops to execute press cycles (`-9700°` press, `-7000°` retract) and relative head-rotation moves on request from the C6032.

## Opening & Building

Vendor compiled libraries (`_Libraries/`) are intentionally excluded from this repository.

1. Install **Beckhoff TwinCAT 3** (3.1.4026+) along with the **TwinCAT Vision (`TF7xxx`)**, **XPlanar (`TF5890`)**, and **TwinSAFE** packages.
2. Open `XplanarAauHw/XplanarAauHw.sln` or `plzworknow/plzworknow.sln` in TwinCAT XAE.
3. Build the PLC project — TwinCAT resolves all `<PlaceholderReference>` libraries from your local installation.
4. Update the target AMS Net ID (`sXPlanarNetID` in `plzworknow/PLC_TcMotion/POUs/MAIN.TcPOU` and the solution Target Net IDs) if deploying to different hardware.

## Notes

- Portions of `XplanarAauHw` (`Plc1/01_Xplanar/` and the boilerplate header in `MAIN.TcPOU`) are based on Beckhoff TwinCAT example templates; original disclaimers have been preserved.
