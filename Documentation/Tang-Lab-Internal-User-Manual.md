# Tang Lab Internal User Manual

![Tang Lab CNC platforms. V1 is the original five-axis CNC in the tissue room. The upgraded five-axis V2 and the three-axis V3 E-Claw are in the main lab (Room 210).](images/cnc-platforms-v1-v3.png)

[CNC V1](#cnc-v1) · [CNC V2](#cnc-v2) · [CNC V3](#cnc-v3) · [CNC V4](#cnc-v4)

This draft introduces the uMAPPER CNC platforms used in Tang Lab. Operating instructions for each version are in preparation.

<details>
<summary><strong>Reference — CAD models, STL downloads, and configuration files</strong></summary>

The files below are grouped by component. A revision number in a part filename identifies the part revision. It does not establish compatibility with a particular CNC version.

**Find a CAD model**

| Part | Where to look |
| --- | --- |
| 0.5 × 0.5 mm dicer and matching holder | [Dicer](../Hardware/CAD/Dicer/) contains both files. The holder filename includes `0.5x0.5mm`. |
| 8 × 8 arrays | [Dicer](../Hardware/CAD/Dicer/) contains the 1.5 × 1.5 mm and 2.5 × 2.5 mm versions. |
| Gasket molds | [Gasket mold](../Hardware/CAD/gasket%20mold/) contains `silicon mold v4.stl` and `silicon mold v5.stl`. |
| 96-well plate holder and additional dicer holder | [Holders](../Hardware/CAD/Holders/) |
| GT2 clamp, NEMA 17 motor mount plate, and XY interface | [Structural components](../Hardware/CAD/StructuralComponents/) |
| Linear stages | [Belt-driven stage](../Hardware/CAD/BeltDrivenLinearStages/) and [Z-axis stage](../Hardware/CAD/LeadScrewStages/) |

**Download the STL files**

The repository stores STL models in Git Large File Storage (Git LFS). If you open an STL and see a few lines of text beginning with `version https://git-lfs.github.com/spec/v1`, you have a pointer file. Follow the [CAD download instructions](../Hardware/CAD/README.md#downloading-models) to retrieve the model.

When sharing a model with another lab member, include its full filename and revision so both of you can identify the same part.

**Find the configuration files**

The five-axis configuration [printer.cfg](../Firmware/config/printer.cfg) includes [mainsail.cfg](../Firmware/config/mainsail.cfg). The [firmware guide](../Firmware/README.md) lists the separate example configurations and explains how the files relate to one another.

</details>

## CNC V1

[CNC V1 image folder](images/cnc-v1/)

## CNC V2

[CNC V2 image folder](images/cnc-v2/)

## CNC V3

[CNC V3 image folder](images/cnc-v3/)

## CNC V4

[CNC V4 image folder](images/cnc-v4/)
