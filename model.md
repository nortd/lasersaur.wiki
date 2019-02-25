CAD Model Files
=====================

[Home](Home) |


Lasersaur CAD Models
-------------------

The Lasersaur CAD model is published here in 3DM (Rhino version 4), FCStd (FreeCAD v0.14+) and STEP (open standard). We use Rhino 5 for all modelling but [FreeCAD](http://freecadweb.org/) works fine as a viewer during the assembly process. Since the UI of FreeCAD is still in its early development check out this [Survival Guide](freecad_guide) to get through some initial roughness.

If you need the model in other formats, FreeCAD can import/export IGES, STEP, VRML, and STL. Especially IGES and STEP is reported to work well due to the proven OpenCascade kernel. It takes about 15min to download FreeCAD and export to any of these formats.

<table>
<tr><td>
<img src="http://farm9.staticflickr.com/8142/7139599325_1b7036b97e_m.jpg">
</td><td>
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.03.3dm">Model v14.03 (Rhino)</a>
</td><td>
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.03.FCStd">Model v14.03 (FreeCAD)</a>
</td><td>
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.03-step.zip">Model v14.03 (STEP)</a>
</td></tr>
</table>


Looking for older files:
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.03-rc1.3dm">Model v14.03-rc (Rhino)</a>
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.03-rc1.FCStd">Model v14.03-rc1 (FreeCAD)</a>
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.03-rc1-step.zip">Model v14.03-rc1 (STEP)</a>
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.01b.3dm">Model v14.01b (Rhino)</a>,
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.01b.FCStd">Model v14.01b (FreeCAD)</a>,
<a href="http://file.lasersaur.com/model/model-lasersaur-v14.01b-step.zip">Model v14.01b (STEP)</a>,
<a href="http://file.lasersaur.com/model/model-lasersaur-v13.04.zip">Lasersaur v13.04 CAD models</a>,
<a href="https://github.com/nortd/lasersaur/raw/master/docs/model/model-lasersaur-v1208f.FCStd">Lasersaur v12.08f CAD (FreeCAD)</a>


MechParts
-------------------------------

The following job files can be used to manufacture the MechParts. We also provide a .ems file that can be used directly with [emachineshop.com](https://www.emachineshop.com/). You open this with their free CAD app, quote, and order directly with it. Material is 6mm aluminum (6mm acrylic has been reported to work too). Units are millimeters (mm).

<table>
<tr><td>
<img src="http://farm4.staticflickr.com/3677/12558566005_2402debb95_m.jpg">
</td><td>
<a href="http://file.lasersaur.com/job-files/MechParts-v14.03.dxf">MechParts v14.03 (dxf)</a>
</td>
</tr>
<tr><td>
<img src="http://farm4.staticflickr.com/3677/12558566005_2402debb95_m.jpg">
</td><td>
<a href="https://github.com/nortd/lasersaur/raw/master/docs/jobfiles/MechParts-v14.03.ems">MechParts v14.03 (ems)</a>
</td>
</tr>
</table>

Looking for older files:
<a href="http://file.lasersaur.com/job-files/MechParts-v14.01.dxf">MechParts v14.01b job files</a>,
<a href="https://github.com/nortd/lasersaur/raw/master/docs/jobfiles/MechParts-v13.04.dxf">MechParts v13.04 job files</a>


Mount Panels
-------------------------------
The Lasersaur has five acrylic panels: one entry panel and four panels for seperating the laser from the main compartment. Additionally there are four small pieces to cove the cable feed-through holes.

Material is 3mm acrylic. NOTE: Double-check for inadvertent scaling in your SVG program.

<table>
<tr><td>
<img src="img/job-mount-panels-v17.03b.png">
</td><td>
<a href="http://file.lasersaur.com/job-files/job-mount-panels-v17.03b.svg">Mount Panels v17.03b</a>
</td>
</tr>
</table>

Looking for older files:
<a href="http://file.lasersaur.com/job-files/job-mount-panels-v14.03.zip">Mount Panels v14.03</a>



DriveBoard
----------
Lasersaur uses the [Driveboard Element](driveboard) for control. The [design files](https://github.com/nortd/driveboard/tree/master/DriveboardUSB) are located in their own Github project.

To build one of these you need to order the board by sending the gerber files to a PCB factory and hand-solder it. All the components are on the v17.03 BOM designated as "electronics/driveboard". The SMD component soldering takes a bit of experience but is quite easy due to the usage of fairly big packages. In case you have never done this you can probably pull it off by watching some "smd soldering tutorial" videos on youtube.

The case can be ordered from [protocase.com](https://www.protocase.com/) or otherwise manufactured from sheet aluminum.

<table>
<tr><td>
<img src="img/DriveboardUSB_3D_small.jpg" width="320px">
</td><td>
<a href="https://github.com/nortd/driveboard/raw/master/DriveboardUSB/gerber/DriveboardUSB-v17.03.zip">Gerber for Driveboard PCB v17.03</a>
</td>
</tr>
<tr><td>
<img src="img/protocase.png" width="320px">
</td><td>
<a href="https://github.com/nortd/driveboard/raw/master/DriveboardUSB/case_protocase/approved_files/driveboardUSB_case_final%20Rev1%20(.051%20Aluminum%20-%20No%20finish%20-%20No%20Silkscreen)%20-%20DIMENSIONED.pdf">Case for Driveboard v17.03</a>
</td>
</tr>
</table>

BOM for mass assembly: <a href="https://github.com/nortd/driveboard/raw/master/DriveboardUSB/DriveboardUSB_BOM.xls">BOM for Driveboard v17.03</a>

Looking for older files: <a href="http://file.lasersaur.com/job-files/LasaurShield_12_02c.zip" class="il">LasaurShield v12.02c</a>, <a href="http://file.lasersaur.com/driveboard/DriveBoard-v14.03.zip" class="il">DriveBoard PCB v14.03</a>



Nozzle
-------

The nozzle of the nozzle assembly is a custom aluminum part. The part can be machined on a lathe based on the following dxf or ordered from [emachineshop.com](https://www.emachineshop.com/) with the following .ems file. This file loads into their free CAD app and can be quoted and order with it.

The part is made from aluminum on a lathe and has a tapped M5 hole on the side. The nozzle tip is then friction-fit with the Thorlabs lens tube. We use a strong vise for the mating process.

<table>
<tr><td>
<img src="https://farm4.staticflickr.com/3896/14842337551_772c50b6ea_m.jpg">
</td><td>
<a href="http://file.lasersaur.com/job-files/job-nozzle-14.03.dxf" class="il">Nozzle v14.03 (dxf)</a>
</td>
</tr>
<tr><td>
<img src="https://farm4.staticflickr.com/3896/14842337551_772c50b6ea_m.jpg">
</td><td>
<a href="https://github.com/nortd/lasersaur/raw/master/docs/jobfiles/job-nozzle-14.03.ems" class="il">Nozzle v14.03 (ems)</a>
</td>
</tr>
</table>



40W Laser Tube Mounts (optional)
--------------------------------

These mounts work with laser tubes of 50mm diameter. Most Chinese 40W tubes can be mounted with these. Cut from 6mm acrylic or aluminium.

<table>
<tr><td>
<a href="http://file.lasersaur.com/job-files/laser-mounts-40W.dxf">laser-mounts-40W.dxf</a>
</td>
</tr>
</table>



Third-Party Manuals
-------------------

- Coletech
  - [Power Supplies, standard series](http://dl.dropbox.com/u/9430160/lasersaur/coletech-power-supplies.pdf)
  - [Power Supply 100W, long-life series](http://dl.dropbox.com/u/9430160/lasersaur/coletech-power-supply-100W.pdf)
  - [Laser Tube 100W, long-life series](http://dl.dropbox.com/u/9430160/lasersaur/coletech-laser-100W.pdf)
  - [Laser Tube 100W schematics, long-life series](http://dl.dropbox.com/u/9430160/lasersaur/coletech-laser-schematic-100W.pdf)
  - [CW-3000 Water Chiller](http://dl.dropbox.com/u/9430160/lasersaur/cw-3000.pdf)
- Other
  - [Lasers](http://file.lasersaur.com/docs-thirdparty/Lasers.pdf)
  - [Fastener Design Manual by NASA](http://file.lasersaur.com/docs-thirdparty/Fastener_Design_Manual.pdf)
  - [The World of Timing Belts](http://file.lasersaur.com/docs-thirdparty/The_World_of_Timing_Belts.pdf)
  - [Airtec MS-20-310-412 Solenoid Valve](http://dl.dropbox.com/u/9430160/lasersaur/airtec-MS-20.pdf)
