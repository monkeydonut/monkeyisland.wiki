Issue 1:  drives fall off of raid. 
Fix 1: reassmble raid
Steps:
1. mdadm --stop /dev/md0
2. mdadm --assemble --force /dev/md0 /dev/sdc /dev/sdd /dev/sde
