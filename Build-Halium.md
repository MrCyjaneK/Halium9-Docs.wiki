First of all, you need to initialize the environment

```source build/envsetup.sh```

Then you need to apply patches.

```hybris-patches/apply-patches.sh --mb```

You should not get any errors while executing these commands.

Then make your device tree inherit from halium.mk instead of full_base_* and remove Java-dependent parts (see https://github.com/ubports-on-fxtec-pro1/android_device_fxtec_pro1/commit/b71de9a1307b094263b6d640a6b87bac4ab8bb18, https://github.com/ubports-on-fxtec-pro1/proprietary_vendor_idealte/commit/65cfe7583aaa886709b6142d8b79c276a3028ad9 as an example)

And if your Android 9 device is system-as-root (A/B device), you will likely need this kernel change: https://github.com/sailfish-on-fxtecpro1/kernel-fxtec-pro1/commit/4995be221047acf5b40610e5c4eacf4b75434500. Otherwise kernel skips ramdisk and boots directly into /system partition.

After that, you need to give breakfast to your device

```breakfast [CODENAME]```

You should also push your changes to GitHub (TODO: Document how?)

Now you are ready to build halium-boot

```mka halium-boot```

Now you can install Ubuntu Touch (or other distros, idk I'm using UT)