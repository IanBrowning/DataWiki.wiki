## PowerShell Commands 
This is a quick page listing commands for DBA's and general Windows related diagnostical information. \


#### For Determining the Allocation Unit Size on a specified volume: 
Detailed Overview:  `fsutil fsinfo ntfsinfo C:\`\
AllocUnitSize View: `Get-Volume  | Format-List AllocationUnitSize, FileSystemLabel`\

When formatting a volume with the intent of use for MSSQL, it is imperative that the maximum Allocation Unit Size available is selected.

#### For Determining the Allocation Unit Size on a specified volume: 
Detailed Overview:  `fsutil fsinfo ntfsinfo C:\`\
AllocUnitSize View: `Get-Volume  | Format-List AllocationUnitSize, FileSystemLabel`\