Compensation files are used to correct for machine deviations.  
One or two axis can be used as input axes, and one axes is the output axes.  
The input axis can be the same as the output axis.  
Compensation files have the file extension .icf  

A compensation file can look like this. Comments ; should not be included in real file.
<pre>
ICF2             ;Version number of file format
1                ;Number of input axes
1                ;Number of output axes
11               ;Number of samples that will follow
0                ;Start position of input axes
50               ;Delta length (mm or deg) between samples
0.000    0.000   ;Sample 1 at position   0.000 mm from start position with deviation  0.000
50.000  -0.131   ;Sample 2 at position  50.000 mm from start position with deviation -0.131
100.000 -0.338   ;Sample 3 at position 150.000 mm from start position with deviation -0.338
150.000 -0.597
200.000 -0.928
250.000 -1.287
300.000 -0.719
350.000 -0.532
400.000 -0.451
450.000 -0.264
500.000  0.000   ;Sample 11 at position 500.000 mm from start position with deviation 0.000
</pre>





