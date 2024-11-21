```bash
127	λ ls /dev/disk12s1 
/dev/disk12s1
0	λ file /dev/disk12s1
/dev/disk12s1: block special (1/37)
0	λ diskutil unmountDisk /dev/disk12s1
Unmount of all volumes on disk12 was successful
0	λ sudo dd if=/Users/scales/Desktop/xxxxxx.iso of=/dev/rdisk12s1 status=progress bs=1m
# rdisk12s1 is faster than disk12s1 (because it's raw??)
```

