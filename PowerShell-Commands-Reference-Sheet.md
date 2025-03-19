## PowerShell Commands 
This is a quick page listing commands for DBA's and general Windows related diagnostical information.

#### For Determining the Allocation Unit Size on a specified volume: 
Detailed Overview:  `fsutil fsinfo ntfsinfo C:\`\
AllocUnitSize View: `Get-Volume  | Format-List AllocationUnitSize, FileSystemLabel`\