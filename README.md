# CycloProp-S2-v4.0 (Rev B) — Stage 2 ParaView VTK/VTU Archive

**Competition:** PUSHPAK Grand Challenge 2026 (Techfest, IIT Bombay) — Stage 2  
**Team:** `TM-FBEE2AA4508` (Indian Institute of Technology Ropar)  
**Configuration Freeze:** `CycloProp-S2-v4.0 (Rev B)`

This repository hosts all raw 3D ParaView `.vtk`, `.vtu`, and `.vtp` solver outputs and verification data referenced in:
- **Report 1:** `01_CycloProp_Stage2_Official_Design_Report_3D_TM-FBEE2AA4508.pdf` (Sections 5, 7, 8, and 10)
- **Report 2:** `02_CycloProp_Stage2_MultiPhysics_Verification_and_VTK_Report_TM-FBEE2AA4508.pdf` (Sections 2–6 and Section 8 Table 11)

> **Note:** Large `.vtu` volume files are stored via Git LFS (`git lfs pull` after cloning, or click any file on GitHub and choose *Download raw file*).

## Archive Structure

### `01_OpenFOAM_3D_CFD/` — OpenFOAM v2406 3D Overset URANS (`overPimpleDyMFoam`)
| Dataset ID | Folder / File | Description | Report Reference |
|---|---|---|---|
| VTK-01F | `V4_3D_OpenFOAM_Fine_4Blade_Surface_2685RPM.vtk` | Fine 2.16M-cell (4.31M eq.) 4-blade surface pressure (`12.60 N`) | Report 1 Sec. 5; Report 2 Sec. 2.2 (Fig. 3) |
| VTK-01 | `V4_3D_MEDIUM_2685RPM_00002880/` | Medium 1.21M-cell (2.41M eq.) 3D hover volume + blades (`12.28 N`) | Report 1 Sec. 5; Report 2 Sec. 2.2 (Fig. 4) |
| VTK-02 | `V4_3D_COARSE_2685RPM_00002880/` | Coarse 456k-cell (911k eq.) 3D hover rigid reference (`12.79 N`) | Report 1 Sec. 5; Report 2 Sec. 2.3 (Fig. 5) |
| VTK-03 | `V4_3D_FSI_DEFORMED_2685RPM_00002880/` | Bowed-blade 3D FSI (`1.33 mm` bow, `12.67 N`, `-0.95%` shift) | Report 1 Sec. 5 & 7; Report 2 Sec. 2.4 (Fig. 6) |
| VTK-04 | `V4_3D_VECTOR_0DEG_2685RPM_00002880/` | 90° horizontal thrust-vector slew (`12.75 N`, `89.9°` turn) | Report 1 Sec. 5 & 6; Report 2 Sec. 3.1 (Fig. 8) |
| VTK-05 | `V4_3D_BURST_2820RPM_00002880/` | 105% overspeed burst at 2,820 RPM (`14.12 N`, `+10.38%`) | Report 1 Sec. 5; Report 2 Sec. 3.2 (Fig. 9) |
| VTK-06 | `V4_3D_GUST_8MPS_OBLIQUE_00003060/` | Full-span 8.0 m/s @ 30° oblique gust (`13.71 N`, `0.447 N·m`) | Report 1 Sec. 5 & 7; Report 2 Sec. 3.3 (Fig. 10) |
| VTK-07 | `UMD13_3D_VALIDATION_2600RPM_00002880/` | UMD-13 wind-tunnel benchmark (`4.49 N` 3D vs. `3.68 N` exp.) | Report 1 Sec. 5; Report 2 Sec. 2.5 (Fig. 7) |
| Fine Gap | `V4_3D_SPIDER_BOSS_FINE_2685RPM/` | 9.88M-cell (`19.76M` eq.) 1.0 mm spider-gap logs (`2.89 W` boss drag) | Report 2 Sec. 3.4 (Fig. 11) |

### `02_GPU_3D_Wake_and_Thermal_CHT/` — 96 GB GPU 3D LES Wake & 600 s Thermal CHT
| Dataset ID | File | Description | Report Reference |
|---|---|---|---|
| VTK-09 | `GPU_G1_QuadCycloUAV_Hover_3D.vtk` | 8.03M-voxel quad-UAV hover wake (`49.27 N` net, `T/W = 1.73`) | Report 1 Sec. 5; Report 2 Sec. 4.1 (Fig. 12) |
| VTK-10 | `GPU_G1_QuadCycloUAV_8mpsGust_ZeroTilt_3D.vtk` | 8.03M-voxel 8.0 m/s crosswind at `0.0°` body tilt | Report 1 Sec. 5; Report 2 Sec. 4.2 (Fig. 13) |
| VTK-11 | `GPU_G3_Motor_ESC_3D_Thermal_600s.vtk` | 600 s 3D CHT motor/ESC thermal soak (`105.2 °C` coil, `44.8 °C` ESC) | Report 1 Sec. 8; Report 2 Sec. 4.3 (Fig. 14) |

### `03_2D_NavierStokes_and_FreeWake/` — 2D Sliding-Mesh NS & 3D Biot–Savart Wake
| Dataset ID | File | Description | Report Reference |
|---|---|---|---|
| VTK-12 | `Flight_2D_NavierStokes_4Blade_Rotor_2685RPM.vtk` | 2D body-fitted sliding-mesh NS (`-3.46%` UMD-13 error) | Report 1 Sec. 5; Report 2 Sec. 5.1 (Fig. 16) |
| VTK-13 | `V4_Aero_Wake_2685RPM_Velocity_and_Vorticity.vtk` | 3D Biot–Savart free-wake & `5.40 m/s` cooling outwash | Report 2 Sec. 5.2 (Fig. 17) |

### `04_Structural_3D_TET10_FEA_and_Blade_FSI/` — Curved-TET10 M3 FEA & Blade FSI
| Dataset ID | File | Description | Report Reference |
|---|---|---|---|
| VTK-14 | `V4_Blade_SolidCore_NACA0015_C46_3D_Deflection_Stress.vtk` | Solid-core NACA 0015 blade (`55.2 MPa` skin, `1.34 mm` bow, spar `SF = 12.05`) | Report 1 Sec. 7; Report 2 Sec. 6.1 (Fig. 19) |
| VTK-15 | `V4_FEA_01_CounterBored_Ti6Al4V_Blade_Trunnion_M3.vtk` | Ti-6Al-4V trunnion (`59.7 MPa` gov., `SF = 14.73`, `GCI = 0.64%`) | Report 1 Sec. 7; Report 2 Sec. 6.2 (Fig. 20) |
| VTK-16 | `V4_FEA_02_DoubleShear_7075_Pitch_Arm_M3.vtk` | 7075-T6 double-shear pitch arm (`8.35 MPa`, `SF = 60.25`) | Report 1 Sec. 7; Report 2 Sec. 6.3 (Fig. 21) |
| VTK-17 | `V4_FEA_03_Hollow_7075_Main_Shaft_M3.vtk` | Hollow Ø10×8 mm 7075 shaft (`27.9 MPa` gust, `SF = 18.01`) | Report 1 Sec. 7; Report 2 Sec. 6.4 (Fig. 22) |
| VTK-18 | `V4_FEA_04_TrueDoubleShear_7075_Control_Ring_M3.vtk` | Symmetric 7075 control ring (`7.31 MPa`, `SF = 68.82`) | Report 1 Sec. 7; Report 2 Sec. 6.5 (Fig. 23) |
| VTK-19 | `V4_FEA_05_CFRP_Spider_BoltedCollet_M3.vtk` | 1.80 mm 9-ply CFRP spider (`9.20 MPa`, `SF = 52.73`, CLPT `43.35`) | Report 1 Sec. 7; Report 2 Sec. 6.6 (Fig. 24) |
| VTK-20 | `V4_FEA_06_Flat_CFRP_DriveTruss_AirframeLug_M3.vtk` | 1.80 mm CFRP X-drive truss (`12.8 MPa`, `SF = 26.74`, CLPT `4.99`) | Report 1 Sec. 7; Report 2 Sec. 6.7 (Fig. 25) |
