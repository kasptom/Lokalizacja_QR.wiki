### To clone your SD card:
#### 1. Check the name of the SD card storage:
```
sudo fdisk -l
```
#### 2. Remember to unmount the SD card
```
sudo umount /dev/mmcblk0
```

#### 3. Create an `*.iso` image:
```
sudo dd if=/dev/mmcblk0 of=qrpanda.img bs=4M
```

#### 4. Save the image on another SD card (unmount it):
```
sudo dd if=qrpanda.img of=/dev/mmcblk0 bs=4M
```
