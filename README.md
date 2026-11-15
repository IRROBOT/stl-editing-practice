# STL Editing Practice: Move and Resize a Hole

A complete mesh-editing exercise with starting and finished files and nine real editor screenshots. Fill an existing opening, cut a smaller opening at a new location, and preserve the plate's outside dimensions.

## Practice files

| File | What it contains |
| --- | --- |
| [stl-editing-source.stl](stl-editing-source.stl) | Starting mesh: 70 x 40 x 6 mm plate with a 10 mm hole at X=-18, Y=0. |
| [stl-editing-edited.stl](stl-editing-edited.stl) | Exported result: original hole filled and a 6 mm hole at X=18, Y=0. |
| [stl-editing-start.rd](stl-editing-start.rd) | Native starting project with the mesh already imported. Open it and begin at Step 02. |
| [stl-editing-finished.rd](stl-editing-finished.rd) | Completed native project retaining the editable modeling workflow. |

Download an individual file using its **Download raw file** control. Open RD files in Reactor 3D with **Project > Open Local Project**. Import STL files with **File > Import model** in Mesh Model mode. Use millimeters when importing the STL into another application; STL itself has no unit field.

The completed sample also includes a small engraved source-attribution mark on the top face. It is not a required step in the hole-editing exercise. These are modeling practice files, not a tested hardware fit or a physically printed part. The four model downloads are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

## Walkthrough

Edit an imported STL in Reactor 3D by filling its existing hole, cutting a smaller hole in a new position, and downloading the edited mesh without changing the plate's outside size.

Start with an empty **Mesh Model** project and a closed plate STL matching the table below. For the exact practice geometry, download [stl-editing-start.rd](stl-editing-start.rd), open it with **Project → Open Local Project**, and begin at Step 02; the STL has already been imported in that project. [stl-editing-finished.rd](stl-editing-finished.rd) provides the completed example.

| Starting state | Value |
| --- | --- |
| Plate width × depth × thickness | 70 × 40 × 6 mm |
| World X bounds | -35 to 35 mm |
| World Y bounds | -20 to 20 mm |
| Bottom / top Z | 0 / 6 mm |
| Existing through-hole | Diameter 10 mm, center X = -18 / Y = 0 |
| New through-hole target | Diameter 6 mm, center X = 18 / Y = 0 |

STL stores a triangle mesh rather than the original sketches and dimensions. This lesson adds and removes material with separate tool bodies; it does not recover the source feature history. The simple plate is a practice model for this editing technique.

## 01. Import an editable STL

In a new **Mesh Model** project, choose **File → Import model** and select your STL. Keep **Model editable** enabled and click **Import**. Select the imported entry in the Browser and set its **Name** to **Imported Plate**, pressing Enter to commit the name.

If you opened the starting RD practice project, its imported plate is already ready; continue with the next step.

![Import model dialog with Model editable enabled for the practice plate](step-01-import-model.jpg)

## 02. Check the starting size

Click the navigation cube's **Top** face, then use **Measure** to select the two outer vertices along the plate's long top edge. The practice plate reads **70.00 mm**; remove the measurement with **Delete** and return to **Select**.

The coordinates below assume the bounds in the starting-state table. For a different STL, establish its actual size, hole center and top/bottom positions before placing either cylinder; camera zoom does not change those dimensions.

![Measure shows the imported plate is 70.00 mm wide between its outer top vertices](step-02-check-size.jpg)

## 03. Create a plug for the old hole

Click **Create cylinder** and place it on empty grid beside the plate. Set **Name** to **Hole Plug** and press Enter, then enter these values in **Dimensions**.

| Parameter | Value |
| --- | --- |
| Radius | 5.2 mm |
| Height | 6 mm |

The old hole has a 5 mm radius; the extra 0.2 mm creates radial overlap with the surrounding material.

![Hole Plug cylinder with Radius 5.2 mm and Height 6 mm in the Parameter Palette](step-03-create-plug.jpg)

## 04. Place the plug inside the old hole

With **Hole Plug** selected, expand **Transform** and enter the world coordinates below. Keep all rotations at zero and **Scale Ratio** at 1.

| Parameter | Value |
| --- | --- |
| Pos X / Pos Y / Pos Z | -18 / 0 / 0 mm |
| Rot X / Rot Y / Rot Z | 0° / 0° / 0° |

The plug spans Z = 0–6, matching the plate's bottom and top, so it fills the bore without adding material above or below the plate.

![Hole Plug at world position X minus 18, Y zero, Z zero with zero rotations and scale one](step-04-place-plug.jpg)

## 05. Combine the plug with the plate

Select **Imported Plate** first, then hold **Ctrl** and select **Hole Plug** in the Browser. Click **Combine operation**, check **Imported Plate** as **Combine target 1** and **Hole Plug** as **Combine target 2**, and leave **Keep source parts** off.

Click **Confirm** and name the result **Filled Plate**. The old opening should disappear into one continuous top face.

![Combine panel with Imported Plate as target one, Hole Plug as target two, and Keep source parts off](step-05-fill-old-hole.jpg)

## 06. Create the new hole cutter

Click **Create cylinder** and place another cylinder on empty grid. Name it **New Hole Cutter**, press Enter, and set these **Dimensions**.

| Parameter | Value |
| --- | --- |
| Radius | 3 mm |
| Height | 8 mm |

This makes a 6 mm diameter opening; the extra cutter height lets it cross both faces of the 6 mm plate.

![New Hole Cutter cylinder with Radius 3 mm and Height 8 mm](step-06-create-cutter.jpg)

## 07. Position the new opening

Expand the cutter's **Transform** section and enter the world position below. Keep all rotations at zero and **Scale Ratio** at 1.

| Parameter | Value |
| --- | --- |
| Pos X / Pos Y / Pos Z | 18 / 0 / -1 mm |
| Rot X / Rot Y / Rot Z | 0° / 0° / 0° |

The cylinder now spans Z = -1–7, extending 1 mm beyond each plate face, with its center 36 mm along X from the old hole.

![New Hole Cutter at world X 18, Y zero and Z minus 1 with zero rotations and scale one](step-07-place-cutter.jpg)

## 08. Cut the smaller hole

Select **Filled Plate** first, then Ctrl-select **New Hole Cutter**. Click **Cut operation**, check **Filled Plate** as **Target part** and **New Hole Cutter** as the only **Tool part**, and keep **Keep source parts** off.

Click **Confirm** and name the result **Edited Plate**. The preview and result should show an open hole on the right, with the old left opening filled.

![Cut panel with Filled Plate as the target and New Hole Cutter as the selected tool](step-08-cut-new-hole.jpg)

## 09. Download the edited STL

Select **Edited Plate** and choose **File → Export STL**. Set **Currently selected models** and check the count is **1**; leave **Project precision** selected, then click **Download in browser** to save the STL.

Import the downloaded file into your slicer using millimeters and place the broad bottom face on the build plate. The exercise uses chosen modeling dimensions rather than a tested hardware clearance.

![STL export dialog with one currently selected model, Project precision and Download in browser available](step-09-export-stl.jpg)

## Finished result

The edited mesh is one plate with the original 70 × 40 × 6 mm envelope. Its old 10 mm hole is filled, and a 6 mm through-hole sits at X = 18 / Y = 0. The exported STL carries the resulting geometry; the RD practice projects retain the editable Reactor 3D workflow.

## Practical tips

Match a filling tool to the plate's exact thickness, but extend a cutting tool beyond both faces. That combination preserves the exterior while avoiding a cut that only touches a surface. When changing one hole in another STL, measure that local region and move or resize the tools; scaling the whole model would also change its other dimensions.

## Source and attribution

This resource accompanies the [original How to Edit STL Files tutorial](https://reactor3d.xyz/en/tutorials/how-to-edit-stl-files) by Reactor 3D. The prose was prepared with AI assistance from the recorded online modeling workflow; all nine instructional images are actual editor captures. No AI-generated cover image is included in this repository.
