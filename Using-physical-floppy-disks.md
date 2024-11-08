The main goal of this project is to write a new operating system for vintage hardware and for that we need a physical disk to boot. This is becoming increasingly difficult, since we are living in times in which disk drives are dying out anyway - and very few computers still have an interface for floppies. You will probably end up having to use an external USB floppy drive. The good thing is: These usually have their own controller that abstracts the low-level handling, so that a disk can be used as a block device (similar to a USB stick). The disadvantage is that we are dependent on the correct firmware implementation, as we want to copy the image exactly.

## Understanding floppies
We are talking about 3 1/2 inch floppy disks, which are common for an 80386 system. These disks are usually structured as follows: There are two sides that can be written to, so there are **2 heads**. The heads can reach **80 tracks** by moving radially towards and away from the center. By rotating the disk, **18 sectors of 512 bytes** each can be reached on each track.

80 tracks * 18 sectors * 512 bytes * 2 heads = 1.44 MiB or 1440 KiB
