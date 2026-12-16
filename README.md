<h1>
  <img src="Docs/Images/logo.png" alt="Leaf Analyzer logo" height="90" style="vertical-align: middle;"> 
</h1>


**Leaf Analyzer** is an open-source GUI tool for automated measurement of leaf traits—area, dimensions, perimeter, count, green index, and percent damage (e.g., herbivory/disease). The application is implemented in MATLAB and distributed as a standalone program (no MATLAB license required). Installers are available for Windows, Linux, and macOS.

## Important update — 16 December 2026
The web version of Leaf Analyzer is now available, with a range of new features. No installation or sign-up is required: open it on your computer or phone and start analysing your images. [Try web version](https://squashking.github.io/Leaf-Analyzer-Web/)

A detailed description is available in our article in Plant Phenomics:
[Leaf Analyzer: A Fully Automated and Open-Source Tool for High-Throughput Leaf Trait Measurement](https://authors.elsevier.com/sd/article/S2643-6515(25)00151-7).

If you have any issues using the software, please feel free to raise them in the [Issues page](https://github.com/squashking/Leaf-Analyzer/issues) or report them to tao.hu@anu.edu.au.


## Latest updates

**2026/12/16** -- :fire::fire: Leaf Analyzer web version now availabe [No installation/signup required](https://squashking.github.io/Leaf-Analyzer-Web/).

**2026/09/18** -- :fire::fire: Leaf Analyzer v2.7.0: [New pattern support and better MacOs experience](https://github.com/squashking/Leaf-Analyzer/releases/tag/v2.7.0).

**2026/05/19** -- :fire::fire: Leaf Analyzer online pattern overlay tool is available, for images taken without our pattern, see [Sec. 1.4](#14-if-your-images-were-taken-without-the-Leaf-Analyzer-pattern)(https://techlauncher-leafanalyzer.github.io/AprilTag-Overlay-Tool/).

**2026/05/05** -- :fire::fire: Leaf Analyzer online pattern generator is available, [click to customize your own pattern](https://techlauncher-leafanalyzer.github.io/Leaf-Analyzer-Pattern-Generation/).

**2026/02/13** -- :fire::fire: Leaf Analyzer v2.6.0: [New Green Leaf Index (GLI) Trait Measurement + Per-Leaf Exports to Spreadsheet](https://github.com/squashking/Leaf-Analyzer/releases/tag/v2.6.0).

**2025/12/12** -- :fire::fire: Leaf Analyzer v2.5.0: First public release

## Example applications

<table>
  <tr>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_3812.JPG"  width="100%"><br>
      (a)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_3812_areas.png"  width="100%"><br>
      (b)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_3812_perimeters.png"  width="100%"><br>
      (c)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_3812_dimensions.png"  width="100%"><br>
      (d)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_3812_gli.png"  width="100%"><br>
      (e)
    </td>
  </tr>
</table>
<em align="left">Figure 1. Destructive leaf morphological trait measurement: (a) Original RGB image; (b) Per-leaf area; (c) Per-leaf perimeter; (d) Per-leaf dimensions; (e) Per-leaf green index.</em><br>

<table>
  <tr>
    <td align="center"  width="20%">
      <img src="Docs/Images/Arabidopsis_soil.png"  width="100%"><br>
      (a)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Arabidopsis_soil_masked_RGB.png"  width="100%"><br>
      (b)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Arabidopsis_soil_single.png"  width="100%"><br>
      (c)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Arabidopsis_soil_single_Watershed.png"  width="100%"><br>
      (d)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Arabidopsis_soil_single_areas.png"  width="100%"><br>
      (e)
    </td>
  </tr>
</table>
<em align="left">Figure 2. Non-destructive leaf morphological trait measurement for Arabidopsis grown in pots (see Sec. 2.5 for more details): (a) Original RGB image of Arabidopsis grown in a tray; (b) Leaf segmentation results; (c) Original RGB image of Arabidopsis grown in a pot; (d) Watershed leaf segmentation; (e) Per-leaf area.</em><br>

<table>
  <tr>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230811_165626_237.jpg"  width="100%"><br>
      (a)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230811_165741_510.jpg"  width="100%"><br>
      (b)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230817_142312_435.jpg"  width="100%"><br>
      (c)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230817_142836_789.jpg"  width="100%"><br>
      (d)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230817_143923_801.jpg"  width="100%"><br>
      (e)
    </td>
  </tr>
  <tr>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230811_165626_237_RGB_masked.png"  width="100%"><br>
      (f)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230811_165741_510_masked_RGB.png"  width="100%"><br>
      (g)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230817_142312_435_RGB_masked.png"  width="100%"><br>
      (h)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230817_142836_789_RGB_masked.png"  width="100%"><br>
      (i)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_20230817_143923_801_RGB_masked.png"  width="100%"><br>
      (j)
    </td>
  </tr>

  <tr>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5173.jpeg"  width="100%"><br>
      (k)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5176.jpeg"  width="100%"><br>
      (l)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5180.jpeg"  width="100%"><br>
      (m)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5193.jpeg"  width="100%"><br>
      (n)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5196.jpeg"  width="100%"><br>
      (o)
    </td>
  </tr>
  <tr>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5173_masked_RGB.png"  width="100%"><br>
      (p)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5176_masked_RGB.png"  width="100%"><br>
      (q)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5180_masked_RGB.png"  width="100%"><br>
      (r)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5193_masked_RGB.png"  width="100%"><br>
      (s)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Non-destructive/IMG_5196_masked_RGB.png"  width="100%"><br>
      (t)
    </td>
  </tr>
</table>
<em align="left">Figure 3. Non-destructive leaf area measurement in action. First row (a-e): original images captured with a pattern board. Second row(m-o): leaf segmentation results corresponding to first row images. Third row(k-o): original images taken with a pattern board (with plastic cover). Fourth row(p-t): leaf segmentation results corresponding to third row images.</em><br>

<p >
  <img align="center" src="Docs/Images/More_applications.png" alt="Leaf Analyzer UI" width="700">
  <br>
  <em align="left">Figure 4. More applications of Leaf Analyzer. (a-b): Petri dish plant leaf area measurement. (c-d): Petri dish seed germination monitoring, (e-f): 48-well plate hydroponic plant leaf area measurement. (g-h): nondestructive leaf area and dimensions measurement. (i-j): Silhouette leaf area measurement. (k-l): Seed counting. (m): An example root phenotyping pipeline using Leaf Analyzer.</em>
</p>


<p align="center">
  <img src="Docs/Images/UI_Screenshot.png" alt="Leaf Analyzer UI" width="700">
  <br>
  <em>Figure 5. Leaf Analyzer UI.</em>
</p>

## 1. Getting started
### 1.1. Downloading and installing Leaf Analyzer
Download the latest release from [Releases](https://github.com/squashking/Leaf-Analyzer/releases)  and install the software according to the instructions:

<table border="1" cellspacing="0" cellpadding="6">
  <tr><th>Operation System</th><th>Installation</th><th>Launching</th></tr>
  <tr><td>Windows</td><td>Double click: LeafAnalyzerInstaller2.7_Windows.exe</td><td>Open via Start Menu → Leaf Analyzer (or the desktop shortcut, if created).</td></tr>
  <tr><td>Linux</td><td>sudo ./ LeafAnalyzerInstaller2.7_Linux.install</td><td>➢ cd /usr/Leaf_Analyzer/application <br>
➢ ./run_Leaf_Analyzer.sh /usr/local/MATLAB/MATLAB_Runtime/R2025a/</td></tr>
  <tr><td>Mac OS</td><td>1. First download the right Mac version according to your processor (Intel or Apple Silicon). 
  <br>2. Unzip LeafAnalyzerInstaller2.7_Mac.zip. 
  <br>3. Run the following command from the direcotry of the unzipped installer:
  xattr -d com.apple.quarantine LeafAnalyzerMacOS_AppleSilicon_Installer2.7_web.app
<br>4. Then Control-click the unzipped installer file
(LeafAnalyzerInstaller2.7_Mac.app) → Open</td>
<td>Open via Applications → APPN → Leaf Analyzer (or Spotlight). <br>
</td>
</tr>
</table>

Alternatively, if you have MATLAB R2025 installed, you can run Leaf Analyzer directly from the source code. Simply double-click Leaf_analyzer.mlapp to launch the application. Before running Leaf Analyzer, make sure the following MATLAB toolboxes are installed: Bioinformatics Toolbox, Computer Vision Toolbox, Deep Learning Toolbox, Image Processing Toolbox, Statistics and Machine Learning Toolbox.    

### 1.2. Test Leaf Analyzer with images
Leaf Analyzer requires images captured with the Leaf Analyzer calibration pattern. For quick testing, use the datasets in [Datasets](Datasets/). 

To try your own images, first capture them with the pattern (see next section). See [Capture images with the Leaf Analyzer pattern](#13-capture-images-with-the-leaf-analyzer-pattern) 

### 1.3. Capture images with the Leaf Analyzer pattern
You can customize your own pattern to a suitable size using our [online pattern generator](https://techlauncher-leafanalyzer.github.io/Leaf-Analyzer-Pattern-Generation/). Please make sure to print the generated PDF file at 100% scale for accuracy – you can check the pattern dimensions by comparing the actual measurements with a ruler and the numbers written on the top right corner of the PDF file. At the top of each PDF (to the right of the logo), you’ll see labels like 120×120–15 mm, which follow the format *pattern width* × *pattern height* – *AprilTag side length*. The [Patterns](Patterns/) folder contains some older version PDF pattern files (A4–A1). If you use those older version pattern files, you'll need to manually enter the pattern parameters in Settings → Pattern (Fig. 6b). If your pattern is generated by our online pattern generator, the pattern parameters should be automatically read by the software.

<ul>
  <li>Print PDFs at 100% scale on a standard office printer.</li>
  <li>Check the pattern dimensions with a ruler after it's printed.</li>
  <li>In Leaf Analyzer, enter the exact pattern dimensions in Settings → Pattern.</li>
</ul>

> **Note:** 
1). Leaves must be placed within the Region of Interest (Fig. 6a). Any objects beyond the cut-off line will be disregarded.
2). If you add text labels to the image, place them only in the reserved text region (Fig. 6a). The text must also be within 3 cm of the top border of the ROI. Currently, the text recognition model supports digits (0–9), letters (a–z, A–Z), and three special characters: dash(-), underscore(_), and dot(.). 

<table>
  <tr>
    <td align="center"><img src="Docs/Images/Leaf_Analyzer_Pattern_illustration.png" alt="Leaf Analyzer pattern details" width=300 height=350></td>
    <td align="center"><img src="Docs/Images/Pattern_tab.png" alt="Pattern dimensions setting" width=300 height=350></td>
  </tr>
</table>
<p align="center"><em>Figure 6. (a) Pattern specifications. (b) Pattern tab on the Settings panel.</em></p>



### 1.4 If your images were taken without the Leaf Analyzer pattern

If your images don’t include the Leaf Analyzer calibration pattern but have a **white (or light) background** and an **independent scale reference** (e.g., a ruler), you can follow the steps:

   - Overlay the Leaf Analyzer pattern onto the image using our online tool (https://techlauncher-leafanalyzer.github.io/AprilTag-Overlay-Tool/).
   - Run Leaf Analyzer to measure traits in **pixels**. (Settings → Output → Units → pixel.)
   - Convert to metric units using a known-length object in the image (by multiplying a constant factor in the output spreadsheet file).

> **Tip:** The scale factor of area-based traits is the square of the factor for length-based traits.



### 1.5. Video Tutorials
Leaf morphological trait measurement demo
 [Youtube link](https://youtu.be/liucWnU8v48) or [Youku link](https://v.youku.com/v_show/id_XNjQ5NzA1Mzg1Ng==.html)

 Leaf damage assessment demo
 [Youtube link](https://youtu.be/od3qdbkg00o) or [Youku link](https://v.youku.com/v_show/id_XNjQ4ODk2MDUxMg==.html)


## 2. Tweak default settings (if needed)

The default settings work in most cases. In the scenarios below, you may wish to adjust them.

### 2.1 Adjust the min leaf area threshold

Leaf Analyzer applies a minimum leaf area threshold to speed up processing and suppress background noise (e.g., dirt). By default, this threshold is 5% of the largest leaf area in the image. If some small leaves are not segmented because they are much smaller than the largest leaf (Fig. 7b), lower the threshold to include them (e.g., 1%; Fig. 7c).

Where: Settings → Advanced → Min leaf area.

<table>
  <tr>
    <td align="center"><img src="Docs/Images/Tweak_min_area_RGB.jpg" alt="Tweak_min_area_RGB" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Tweak_min_area_mask_org.png" alt="Tweak_min_area_RGB - original results" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Tweak_min_area_mask_updated.png" alt="Tweak_min_area_RGB - updated results" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Settings_min_area.png" alt="Set min area threshold" width=400 height=250></td>
  </tr>
</table>
<p align="left"><em>Figure 7. (a) Original RGB image with large size variation among leaves. (b) Two very small leaves are missed with the default Min leaf area threshold. (c) All leaves are segmented after lowering the threshold to 1%. (d) Location of the Min leaf area control in the Settings panel.</em></p>

### 2.2 Toggle Fill holes
By default, Leaf Analyzer performs hole filling during post-processing to improve object completeness. This could end up with undesired results (Fig. 8b). If so, disable the option to preserve internal holes (Fig. 8c).

Where: Settings → Advanced → Fill holes (check/uncheck).

<table>
  <tr>
    <td align="center"><img src="Docs/Images/Fill_holes_RGB.jpg" alt="Fill_holes_RGB" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Fill_holes_mask_org.png" alt="Fill_holes - original results" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Fill_holes_mask_updated.png" alt="Fill holes - updated results" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Setting_fill_holes.png" alt="Fill holes button" width=400 height=250></td>
  </tr>
</table>
<p align="left"><em>Figure 8. (a) Leaf with holes/punches. (b) With Fill holes enabled (default), holes are filled. (c) Unchecking Fill holes preserves them, yielding the desired segmentation. (d) Location of the Fill holes toggle in the Settings panel. </em></p>

### 2.3 Incorporate additional features for segmentation
The proposed LBS feature in the paper works well for leaf segmentation in most cases. However, in some challenging situations, more features may need to be added to improve the segmentation. For example, when leaves have strong reflection, you may need to incorporate texture features; when dark leaves are imaged under uneven lighting, you can add the Dark Green Color Index (DGCI) feature.

Where: Settings → Clustering → check/uncheck additional features.

<table>
  <tr>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_5407.jpeg"  width="100%"><br>
      (a)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_5407_mask.png"  width="100%"><br>
      (b)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_5407_mask_DGCI.png"  width="100%"><br>
      (c)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/IMG_5407_mask_DGCI_LoG.png"  width="100%"><br>
      (d)
    </td>
    <td align="center"  width="20%">
      <img src="Docs/Images/Additional_features.png"  width="100%"><br>
      (e)
    </td>
  </tr>
</table>
<em align="left">Figure 9. Dark leaves under uneven lighting — (a) input image; (b) LBS segmentation binary mask with loss of peripheral leaf area; (c) LBS+DGCI segmentation binary mask; (d) LBS+DGCI+LoG segmentation binary mask, with further enhanced boundary completeness; red boxes indicate segmentation errors. (e) Location of the additional features in the Settings panel. </em><br>



### 2.4 Enable Perspective correction

Perspective correction is off by default. If images were captured at a skewed angle (not normal to the pattern plane), enabling this option can improve geometric accuracy (Fig. 10c).

Where: Settings → Advanced → Perspective correction.

<table>
  <tr>
    <td align="center"><img src="Datasets/Petiole-Pro-comparision/LA_Petiole_Acc.jpeg" alt="Fill_holes_RGB" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Perspective_correction_masked_RGB.png" alt="Fill_holes - original results" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Perspective_correction_masked_RGB_updated.png" alt="Fill holes - updated results" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Perspective_correction.png" alt="Fill holes button" width=400 height=250></td>
  </tr>
</table>
<p align="left"><em>Figure 10. (a) Image captured at an oblique angle. (b) Segmentation using default settings (perspective correction off). (c) Segmentation with Perspective correction enabled. (d) Location of the Perspective correction control in the Settings panel. </em></p>

### 2.5 Switch to Thresholding method for segmentation

The default automatic **Clustering** method assumes that the ROI contains only the objects of interest against a white or light background. If the ROI includes unwanted objects or non-background colors (e.g., soil, pots/containers, or other clutter), you should switch to the **Thresholding** method, which applies HSV-based thresholding. The default thresholds are tuned for green colors, so if your leaves are green, this method should work out of the box (Fig. 11). If leaves are touching and you need per-leaf traits, enable Watershed in the settings and adjust the watershed minima threshold if needed (Fig. 11c). 

Where: Settings → Advanced → Watershed.

<table>
  <tr>
    <td align="center"><img src="Docs/Images/Arabidopsis_soil_single.png" alt="Arabidopsis grown in pot" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Settings_Thresholding.png" alt="Thresholding Settings" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/Select_region.png" alt="Settings - watershed" width=400 height=250></td>
    <td align="center"><img src="Docs/Images/HSV-histogram.png" alt="Arabidopsis per leaf area" width=400 height=250></td>    
  </tr>
</table>
<p align="left"><em>Figure 11. (a) RGB image of Arabidopsis grown in a pot. (b) Location of the thresholding settings in the Settings panel. (c) Draw a polygon region of interest. (d) Per-channel histogram of the drawn region of interest. </em></p>

If the default HSV thresholds do not work well, you can manually adjust the three channels (Hue, Saturation, Value) (Fig. 11). To estimate suitable value ranges for your object of interest, click **Select Region** (Fig. 11b) and draw a polygon region (Fig. 11c) to display the HSV histograms for the selected area (Fig. 11d). These histograms can guide threshold tuning for more accurate segmentation. You can also click **Save Settings** to store your thresholds for future use; next time, simply click **Load Settings** to restore the saved thresholds.

**Note:** If the leaves and the Leaf Analyzer pattern are not on the same plane (e.g., a potted plant as in Fig. 11a), trait measurements should be **calibrated** by multiplying a constant factor `C`. The calibration steps are simple (see Appendix A of our paper for details):

1) Place a planar calibration target (e.g., a colored geometric shape) with known true area `A_ref` on the **same plane as the plant**.  
2) Measure its area in Leaf Analyzer to obtain `A_I,ref`.  
3) Compute the calibration constant:  
   `C = A_ref / A_I,ref`

Once `C` is known, calibrate subsequent measurements as follows:

- **Length-based traits** (e.g., length, width, perimeter):  
  `L_C = L_I * sqrt(C)`  
  where `L_I` is the value reported by Leaf Analyzer and `L_C` is the calibrated value.

- **Area-based traits** (e.g., leaf area):  
  `A_C = A_I * C`  
  where `A_I` is the value reported by Leaf Analyzer and `A_C` is the calibrated value.

If the relative displacement and orientation between the camera and the plant are kept fixed (e.g., using a tripod and a consistent setup), then `C` remains constant and the calibration only needs to be performed once.




Citation
---------------
If you find Leaf Analyzer useful in your research, please star :star: this repository and consider citing :pencil::
```
@article{LeafAnalyzer,
title = {Leaf Analyzer: A fully automated and open-source tool for high-throughput leaf trait measurement},
journal = {Plant Phenomics},
volume = {8},
number = {1},
pages = {100145},
year = {2026},
issn = {2643-6515},
doi = {https://doi.org/10.1016/j.plaphe.2025.100145},
url = {https://www.sciencedirect.com/science/article/pii/S2643651525001517},
author = {Tao Hu and Richard Poire and Danielle Way}
}  
```
Or
```
Tao Hu, Richard Poire, Danielle Way, Leaf Analyzer: A fully automated and open-source tool for high-throughput leaf trait measurement, Plant Phenomics, Volume 8, Issue 1, 2026, 100145, ISSN 2643-6515, https://doi.org/10.1016/j.plaphe.2025.100145. (https://www.sciencedirect.com/science/article/pii/S2643651525001517)
```