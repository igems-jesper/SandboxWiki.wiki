## General
Compensation files are used to correct for machine deviations.  
One or two axis can be used as input axes, and up to three axes can be the output axes.  
The input axis can be the same as the output axis.  
Compensation files have the file extension .icf  
After a compensation file has been created it needs to be loaded in machine.ini file.  
.icf files should be placed in the same folder as machine.ini. (Usually something like: C:\ProgramData\IGEMSCNC)  

## Example
A compensation file can look like this. Comments ; is not included in real file.
<pre>
ICF2             ;Version number of file format
1                ;Number of input axes
1                ;Number of output axes
11               ;Number of samples that will follow
0                ;Start position of input axes
50               ;Delta length (mm or deg) between samples
0.000    0.000   ;Sample 1 at position   0.000 mm from start position output axes should compensate  0.000
50.000  -0.131   ;Sample 2 at position  50.000 mm from start position output axes should compensate -0.131
100.000 -0.338   ;Sample 3 at position 150.000 mm from start position output axes should compensate -0.338
150.000 -0.597
200.000 -0.928
250.000 -1.287
300.000 -0.719
350.000 -0.532
400.000 -0.451
450.000 -0.264
500.000  0.000   ;Sample 11 at position 500.000 mm from start position output axes should compensate 0.000
</pre>

## Loading of .icf files
In machine.ini file, in the [compensation] section. Specify one line per .icf file you want to load.  
* Start with input axis letter and input axis index. (Example: y0)  
* Add a '>'  
* Add the output axis letter and output axis index. (Example: x0)  
* Add a '='  
* Finish with the filename including extension. (Example: straightnessY.icf)  

Here's an example of a compensation section in machine.ini. This example loads two different compensation files. 
<pre>
[compensation]
a0,b0>x0,y0,y1,z0=rounder.icf
y0>x0=straightnessY.icf
</pre>





