# BRIX Grade

Free script for DaVinci Resolve Studio on Mac. It gets a timeline ready for grading: a node tree on every clip, groups, and a look on the groups. You do the grading.

**[Download BRIX Grade 0.3 for Mac](https://github.com/SirBrixian/brix-grade-download/releases/download/v0.3/BRIX_Grade_v0.3_MAC.dmg)**

**[Download only the node trees](https://github.com/SirBrixian/brix-grade-download/releases/download/v0.3/BRIX_node_trees.zip)** (two .drx files, for putting on by hand)

The whole grading guide, with nine short films: [brixvisual.dk/workflow/grading](https://brixvisual.dk/workflow/grading)

## What it does

Open a timeline and press **Set up color**.

- Every clip gets the node tree, 15 nodes with names.
- Sony X-OCN clips are set to Camera metadata, so ISO and white balance come from the file.
- The clips are put in groups, for example one for each camera.
- The look is put on Group Post-Clip, so one change reaches the whole group.

It also shows clips that are shot in log when Resolve does not know it. For Sony MP4 files it reads the log setting in the file and tells you which Input Color Space to choose. It does not change it for you.

## Your work is safe

- Clips with a grade are left alone. If you tick the box, the new tree goes in a new color version, and the old grade is still there.
- Your project settings are not changed. The window tells you if something is different from the workflow.
- Try it on a copy of your timeline first.

## Use your own node trees

Change the tree on a clip and press **Save node tree**. It is saved as the next version, and the script uses it from then on. **Save look** does the same for the look. The older one moves to a folder called `_arkiv`. Nothing is overwritten.

## What you need

- A Mac with DaVinci Resolve Studio 21.2 or newer. Tested in 21.2.2 on macOS 15.1. The free version is not supported
- A project with these settings: DaVinci YRGB Color Managed, Automatic color management off, HDR DaVinci Wide Gamut Intermediate, output Rec.709 (Scene)

## Good to know

- The LUT, film look, grain, glow and noise reduction are in the trees, but turned off.
- The Kodak 2383 LUT asks for Cineon Log. If you turn it on, set Output Gamma in G03 CST_OUT to Cineon Film Log. Set it back to Gamma 2.4 when the LUT is off.
- Tested with Sony FX5 X-OCN, Sony FX3 and A9 III MP4, and Canon C50 and C300 Mark III.
- Not tested with cloud projects or long timelines.
- For files that are not Sony MP4, it can only say Check Input Color Space.

## Install

1. Open the dmg and double-click Install BRIX Grade. Resolve can stay open.
2. If your Mac blocks it, click Done. Then open System Settings, Privacy & Security, scroll down and click Open Anyway. Your Mac may ask for your password. This happens because the tool is not notarized by Apple.
3. In Resolve, choose Workspace, Scripts, BRIX Grade. If it is not there, quit Resolve and open it again.

To uninstall, open the dmg and double-click Uninstall BRIX Grade.

---

This repository only holds the download. Made by [Brix Visual Studio](https://brixvisual.dk). Not affiliated with or endorsed by Blackmagic Design or Sony.
