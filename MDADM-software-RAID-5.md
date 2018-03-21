Issue 1:  drives fall off of raid. 
Fix 1: reassmble raid
Steps:
1. mdadm --stop /dev/md0
2. mdadm --assemble --force /dev/md0 /dev/sdc /dev/sdd /dev/sde
3.  More details at https://superuser.com/questions/603481/how-do-i-reactivate-my-mdadm-raid5-array