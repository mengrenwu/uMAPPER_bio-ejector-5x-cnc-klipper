# Tang Lab Internal User Manual

This public draft helps Tang Lab members find and download files for the uMAPPER five-axis CNC system. Installation, calibration, and operating procedures are still in development.

## Find a CAD model

| Part | Where to look |
| --- | --- |
| 0.5 × 0.5 mm dicer and matching holder | [Dicer](../Hardware/CAD/Dicer/) contains both files. The holder filename includes `0.5x0.5mm`. |
| 8 × 8 arrays | [Dicer](../Hardware/CAD/Dicer/) contains the 1.5 × 1.5 mm and 2.5 × 2.5 mm versions. |
| Gasket molds | [Gasket mold](../Hardware/CAD/gasket%20mold/) contains `silicon mold v4.stl` and `silicon mold v5.stl`. |
| 96-well plate holder and additional dicer holder | [Holders](../Hardware/CAD/Holders/) |
| GT2 clamp, NEMA 17 motor mount plate, and XY interface | [Structural components](../Hardware/CAD/StructuralComponents/) |
| Linear stages | [Belt-driven stage](../Hardware/CAD/BeltDrivenLinearStages/) and [Z-axis stage](../Hardware/CAD/LeadScrewStages/) |

## Download the STL files

The repository stores STL models in Git Large File Storage (Git LFS). If you open an STL and see a few lines of text beginning with `version https://git-lfs.github.com/spec/v1`, you have a pointer file. Follow the [CAD download instructions](../Hardware/CAD/README.md#downloading-models) to retrieve the model.

When sharing a model with another lab member, include its full filename and revision so both of you can identify the same part.

## Find the configuration files

The five-axis configuration [printer.cfg](../Firmware/config/printer.cfg) includes [mainsail.cfg](../Firmware/config/mainsail.cfg). The [firmware guide](../Firmware/README.md) lists the separate example configurations and explains how the files relate to one another.
