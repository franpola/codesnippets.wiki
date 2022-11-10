## Listing files ordered by size

gci -r | sort -descending -property length | select -first 10 name, length

## Display size in gb 

gci -r | sort -descending -property length | select -first 10 name, @{Name="Gigabytes";Expression={[Math]::round($_.length / 1GB, 2)}}