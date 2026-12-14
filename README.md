# STL Editing Practice: Move and Resize a Hole

A complete mesh-editing exercise with starting and finished files and nine real editor screenshots. Fill an existing opening, cut a smaller opening at a new location, and preserve the plate's outside dimensions.

## Practice files

| File | What it contains |
| --- | --- |
| [stl-editing-source.stl](stl-editing-source.stl) | Starting mesh: 70 x 40 x 6 mm plate with a 10 mm hole at X=-18, Y=0. |
| [stl-editing-edited.stl](stl-editing-edited.stl) | Exported result: original hole filled and a 6 mm hole at X=18, Y=0. |
| [stl-editing-start.rd](stl-editing-start.rd) | Native starting project with the mesh already imported. Measure the imported plate before editing. |
| [stl-editing-finished.rd](stl-editing-finished.rd) | Completed native project retaining the editable modeling workflow. |

Download an individual file using its **Download raw file** control. Open RD files in Reactor 3D with **Project > Open Local Project**. Import STL files with **File > Import model** in Mesh Model mode. Use millimeters when importing the STL into another application; STL itself has no unit field.

The completed sample also includes a small engraved source-attribution mark on the top face. It is not a required step in the hole-editing exercise. These are modeling practice files, not a tested hardware fit or a physically printed part. The four model downloads are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

## Compare the two meshes

Open the source and edited STL files separately in the [online STL editor](https://web3dcad.com/en/online-stl-editor). Use the same origin for both. The hole center moves 36 mm along X while the plate width stays at 70 mm. If the outside edges also move, check whether you scaled the plate along with the opening.

## Finished result

The edited mesh is one plate with the original 70 × 40 × 6 mm envelope. Its old 10 mm hole is filled, and a 6 mm through-hole sits at X = 18 / Y = 0. The exported STL carries the resulting geometry; the RD practice projects retain the editable Reactor 3D workflow.

## Practical tips

Match a filling tool to the plate's exact thickness, but extend a cutting tool beyond both faces. That combination preserves the exterior while avoiding a cut that only touches a surface. When changing one hole in another STL, measure that local region and move or resize the tools; scaling the whole model would also change its other dimensions.

## Source and attribution

This resource accompanies the [original How to Edit STL Files tutorial](https://web3dcad.com/en/tutorials/how-to-edit-stl-files) by Reactor 3D. The prose was prepared with AI assistance from the recorded online modeling workflow; all nine instructional images are actual editor captures. No AI-generated cover image is included in this repository.
