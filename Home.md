How to investigate memory dumps. 

1. Open the Dump file in [WinDbg](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/debugger-download-tools). 

2.  Load SOS extension:  

For CLR below 4.0: .loadby sos mscorwks

For CLR 4.0:  .loadby sos clr

3. Download [SOSEX](http://www.stevestechspot.com/SOSEXV40NowAvailable.aspx) extension and load it:

.load c:\sosex

4. 
