This page provides guidance on data recovery of mainly sbx containers using a combination of tools(including osbx) in different situations.

Please note that this page is written to the best of the author's or contributors' knowledge, who may not be data recovery professionals, thus please only treat this as a general guidance.

You should favour assessments/opinions from experts of said field over this Wiki.

All commands here assume you have are logged in as root, prepend sudo if you are on systems with restricted root access(e.g. Ubuntu).

# **If your data is absolutely irreplaceable, seek professional help**
Anything you do yourself is likely to worsen the situation, it is mostly the case that you try to get as much data out as possible before everything completely fails.

## Precautions for all cases
You **should avoid** hooking the device onto systems which are configured to automatically mount the file system, especially ones that also try to fix the file system.

You **should avoid** any read or write operations as much as you can.

## Deteriorating storage device hardware (e.g. HDD, SSD, USB thumb drive, SD card)
Osbx rescue mode only does a linear scanning of the file/device, thus you **MUST AVOID** using osbx rescue directly on your device, as this is likely to reduce the amount of data you can recover from an already failing storage device.

Algorithms used in the specialised tools such as ddrescue aim to extract as much data at sector level as possible with the possibility of bad sectors in mind.

In case of device already starting to fail, use tools specifically designed to maximise recovery of raw disk data first(e.g. ddrescue) to retrieve a (partial) disk mirror image in form of an image file(usually stored using the .img extension).

In the following example, we will assume the failing device is recognised as /dev/sdb by the system.

We will use ddrescue in this example, you may use other tools of similar purposes.
```
# ddrescue /dev/sdb disk.img logfile
```

This yields disk.img which contains the (partial) mirror image of the disk(or storage device).

Then you can just start osbx rescue mode

```
# mkdir rescued_data
# osbx rescue disk.img rescued_data osbx_logfile
```

All found sbx container data will be stored in rescued_data folder, and the filename will be the UID of the container.

You then may decode them one by one using osbx to retrieve your file

```
# osbx decode rescued_data/SOMEUID
```

## Unintentional reformatting
Given that the partition is not mounted, and the hardware is in good condition.

Then you can choose to use osbx to rescue directly from the device.

We will assume the system recognises the disk as /dev/sdb.

```
# mkdir rescued_data
# osbx rescue /dev/sdb rescued_data osbx_logfile
```

Then you can decode the data

```
# osbx decode rescued_data/SOMEUID
```