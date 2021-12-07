# VI Analyzer Project Provider for NI LabVIEW

![](https://github.com/GreylockChris/VI_Analyzer_Project_Provider/tree/Develop/Greylock%20Technology/VI%20Analyzer%20Project%20Provider%20User%20Guide/VI%20Analyzer%20Project%20Provider%20User%20Guide.fld/Analyze_Logo_Large.jpg)

# Introduction

The VI Analyzer Project Provider is designed to make it easy to run VI Analyzer tests on one or more VIs from the LabVIEW Project window without having to launch the main VI Analyzer application. 

# Installation

You will be prompted to restart LabVIEW as part of the installation process. LabVIEW must be restarted following installation to make the Bookmark Project Provider available. 

![](https://github.com/GreylockChris/VI_Analyzer_Project_Provider/blob/main/Greylock%20Technology/VI%20Analyzer%20Project%20Provider%20User%20Guide/VI%20Analyzer%20Project%20Provider%20User%20Guide.fld/image002.jpg)

# Getting Started

Once installed, the VI Analyzer Project Provider can be invoked by selecting one of more VIs in the LabVIEW Project. This will allow the item right-click menu to be displayed through which a VI Analyzer Configuration file (hereafter CFG) can be selected.

To find out more about creating VI Analyzer CFG Files please refer to the VI Analyzer User Guide: [https://www.ni.com/pdf/manuals/373631d.pdf](https://www.ni.com/pdf/manuals/373631d.pdf)

![](https://github.com/GreylockChris/VI_Analyzer_Project_Provider/blob/Develop/Greylock%20Technology/VI%20Analyzer%20Project%20Provider%20User%20Guide/VI%20Analyzer%20Project%20Provider%20User%20Guide.fld/image003.png)

![](https://github.com/GreylockChris/VI_Analyzer_Project_Provider/blob/Develop/Greylock%20Technology/VI%20Analyzer%20Project%20Provider%20User%20Guide/VI%20Analyzer%20Project%20Provider%20User%20Guide.fld/image004.png)

Once one or more CFG files have been selected by this tool the right-click menu will modify itself to allow you to quickly select recently used files as well as choose a specific new file via a file dialog. 

![](https://github.com/GreylockChris/VI_Analyzer_Project_Provider/blob/Develop/Greylock%20Technology/VI%20Analyzer%20Project%20Provider%20User%20Guide/VI%20Analyzer%20Project%20Provider%20User%20Guide.fld/image005.png)

![](https://github.com/GreylockChris/VI_Analyzer_Project_Provider/blob/Develop/Greylock%20Technology/VI%20Analyzer%20Project%20Provider%20User%20Guide/VI%20Analyzer%20Project%20Provider%20User%20Guide.fld/image006.png)

To select one of the recently used files simply select the desired item from the list and click ‘Select’ or double click the item directly in the list. 

 

Once a CFG has been chosen, the VI(s) selected will be analysed and once complete the results will be displayed, depending on the CFG being used this may take several seconds. 

 

In addition, a small glyph will be displayed on the project item reflecting the result (Green = Pass, Red = Fail). This glyph will be removed once the project is closed and re-opened. 

![](https://github.com/GreylockChris/VI_Analyzer_Project_Provider/blob/Develop/Greylock%20Technology/VI%20Analyzer%20Project%20Provider%20User%20Guide/VI%20Analyzer%20Project%20Provider%20User%20Guide.fld/image007.png)

![](https://github.com/GreylockChris/VI_Analyzer_Project_Provider/blob/Develop/Greylock%20Technology/VI%20Analyzer%20Project%20Provider%20User%20Guide/VI%20Analyzer%20Project%20Provider%20User%20Guide.fld/image008.png)

# Video Example 

 

The following instructional video shows the VI Analyzer Project Provider in action: 

 

https://youtu.be/-Jvbw6TtJzw 

 

 

“We hope you enjoy using this and the many more tools and utilities we have planned at Greylock Technology” 

 

support@greylock-technology.com 

 

# Appendix A: 3rd party content 

 

The installation package for the VI Analyzer Project Provider contains a useful VI that holds execution until the VI Analyzer detailed results window has been closed. This VI; ‘Wait For VI Analyzer Results Window To Close.vi’ is in the public domain and can be found here: 

 

https://forums.ni.com/t5/VI-Analyzer-Enthusiasts/Wait-for-VI-Analyzer-Results-Window-to-Close/ta-p/3823200?profile.language=en 

 

# Appendix B: System Requirements 

 

The VI Analyzer project Provider is a LabVIEW add-on that has the following system requirements: 

 

Windows 7 (or later)  

LabVIEW 2015 (or later) 

 

*Please note this add-on is NOT verified as being compatible with LabVIEW for Mac OS or LabVIEW for Linux.  