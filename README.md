# GradeBenchPhotography

**FOR THE LATEST RELEASE, PLEASE FIND IT UNDER TAGS > v(latest release)
**


GradeBench  
A free, local RAW color grading app for Windows. No generative AI: your photo is developed and adjusted with deterministic math and 3D LUTs, and it never leaves your computer.  
Features
Opens DNG, ARW, CR2, CR3, NEF, RAF, ORF, JPG and PNG (camera support depends on LibRaw) 
White balance, exposure, contrast, highlights, shadows, whites, blacks, vibrance, saturation
Shadow, midtone and highlight color wheels
.cube 3D LUTs, three included
Auto tone and color matching from a reference image
Before/after split view, RGB histogram, clipping warnings
Recipes saved next to your photo; export to JPEG or 16-bit TIFF


Install

Download GradeBench-Setup-0.1.0.exe and run it. No administrator rights or Python needed.

The installer is not code-signed, so Windows may warn you. Choose More info > Run anyway if you trust the download source.

Requires 64-bit Windows 10 or 11 with the Microsoft WebView2 Runtime (usually already installed).


Use

Click Open photo, then try Auto tone. Drag across the image to compare, or hold Space to see the original. Double-click a slider to reset it. To add LUTs, copy .cube files into the luts folder in the install directory and restart.



Known limits

Early release (0.1.2). Large files take a while to export. Exports do not carry over EXIF metadata or an embedded color profile (colors are sRGB).

Build from source

Install Python 3.13, then run Build Installer.bat. The installer appears in release/.



Copyright (c) 2026 Enigmaticenigma(Github Username). All Rights Reserved.

Permission is hereby granted to any person to download and run this software 
solely for personal or commercial photo-editing use. 

You may NOT copy, modify, merge, publish, distribute, sublicense, rebrand, 
or sell copies of this software or its source code without explicit written 
permission from the author.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.



You may find the files to download under Github: Tags > v0.1.0
