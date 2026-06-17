
## Deleted
I’ll give it the pattern `[a-fA-F0-9]{32}`, which should find a 32-character hex string. It works:

```
root@raspberrypi:/# grep -aPo '[a-fA-F0-9]{32}' /dev/sdb
3d3e483143ff12ec505d026fa13e020b
```

Knowing that the flag is a string, I can also use `strings`:

```
root@raspberrypi:/# strings /dev/sdb -n 32
3d3e483143ff12ec505d026fa13e020b
Damnit! Sorry man I accidentally deleted your files off the USB stick.
Do you know if there is any way to get them back?
```

## Hidden

It turns out that the file is there, it’s just hidden. If I re-run `Get-ChildItem` (or `gci` or `ls`) with the `-Force` flag, it shows up:

```
gci -force
```
