This page provides guidance on data recovery of mainly sbx containers using a combination of tools(including osbx) in different situations.

Please note that this page is written to the best of the author's or contributors' knowledge, who may not be data recovery professionals, thus please only treat this as a general guidance.

You should favour assessments/opinions from experts of said field over this Wiki.

## Precautions for all cases
You **should avoid** hooking the device onto systems which are configured to automatically mount the file system, especially ones that also try to fix the file system.

You **should avoid** any read or write operations as much as you can.

## Deteriorating storage device hardware (HDD, SSD, USB thumb drive)
Osbx rescue mode only does a linear scanning of the file/device, thus you **MUST AVOID** using osbx rescue directly on your device, as this is likely to reduce the amount of data you can recover from an already failing storage device.

Algorithms used in the specialised tools such as ddrescue aim to extract as much data at sector level as possible with the possibility of bad sectors in mind.

In case of device already starting to fail, use tools specifically designed to maximise recovery of raw disk data first(e.g. ddrescue) to retrieve a (partial) disk mirror image in form of an image file(usually stored using the .img extension).

In the following example, we will assume the failing device is recognised as /dev/sdb by the system.
#### First step - recovery raw image
We will use ddrescue in this example, you may use other tools of similar purposes.
```
sudo 
```