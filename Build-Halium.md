First of all, you need to initialize the environment

```source build/envsetup.sh```

Then you need to apply patches.

```hybris-patches/apply-patches.sh --mb```

You should not get any errors while executing these commands.

Then make your device tree inherit from halium.mk instead of full_base_* and remove Java-dependent parts (see https://github.com/ubports-on-fxtec-pro1/android_device_fxtec_pro1/commit/b71de9a1307b094263b6d640a6b87bac4ab8bb18, https://github.com/ubports-on-fxtec-pro1/proprietary_vendor_idealte/commit/65cfe7583aaa886709b6142d8b79c276a3028ad9 as an example)

And if your Android 9 device is system-as-root (A/B device), you will likely need this kernel change: https://github.com/sailfish-on-fxtecpro1/kernel-fxtec-pro1/commit/4995be221047acf5b40610e5c4eacf4b75434500. Otherwise kernel skips ramdisk and boots directly into /system partition.

# fixup-mountpoints

Make sure that you have android 9, and boot your device into bootloader, and set the active slot to A, then boot to TWRP, open file BUILDDIR/hybris/hybris-boot/fixup-mountpoints in a text editor and type `adb shell` in your terminal.

Then create the skeleton for your device in fixup-mountpoints, right before the `*)`:

```
    "[codename]")
    sed -i \
        [replacements, one per line]
        "$@"
    ;;
```

Replacement looks like `-e 's block/bootdevice/by-name/LTALabel mmcblk0p7 ' \`

Then go to `adb shell` and type [the following command](https://oldpc.mrcyjanek.net/files/:D/%2FDocuments%2FSnippets%2Fhalium+fixup.txt) to get a list of all replacements (note that you may need to adjust `cd` or `grep` section)

```
cd /dev/block/bootdevice/by-name && \
for i in *;
do
    echo "            -e 's `pwd`/$i `readlink -f $i | sed -En 's/\/dev\/block\///p'` ' \\";
done | \
grep -E "system|userdata|modem|dsp|persist|bluetooth"
```

Then update fixup-mountpoints file and build.

# Build

After that, you need to give breakfast to your device

```breakfast [CODENAME]```

You should also push your changes to GitHub (TODO: Document how?)

Now you are ready to build halium-boot

Fix kernel config ```./halium/halium-boot/check-kernel-config path/to/config -w```

```mka mkbootimg```

```
export USE_HOST_LEX=yes
mka halium-boot
```

Now you can install Ubuntu Touch (or other distros, idk I'm using UT)