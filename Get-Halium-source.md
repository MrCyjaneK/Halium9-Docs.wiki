Now that you have a target device selected and your build device ready, it’s time to get the sources for your target together. Let’s begin by initializing your source tree.

# Initialize and download the source tree

Make yourself a new directory to put your Halium source in:

```mkdir ~/halium && cd ~/halium```

This directory will be called BUILDDIR in the remaining part of the guide, when necessary, to avoid confusion.

Now you need to initialize Halium-9.0 source 

```repo init -u https://github.com/Halium/android -b halium-9.0 --depth=1```

After that, you are ready to sync your repo

```repo sync -c -j 16```

If your connection is slow, or you don't want to overload your disk and CPU usage, you can reduce `-j 16` to something smaller. This part may take a lot of time if you have [IPoAC](https://en.wikipedia.org/wiki/IP_over_Avian_Carriers) network, so based on your connection speed, go and make a cup of tea, something to eat or take a nap.

You can pause syncing by hitting `Control + C` and resume it by executing that command again.

If porting has failed at some point, don't worry you can do `repo sync -l` to reset its state.

# Adding your device-specific source

If you are going to make some mistakes, you will do them now. So read carefully what I've typed.

It is recommended to fork all repos into an organization on Microsoft's GitHub (take [ubports-oneplus6](github.com/ubports-oneplus6/) as an example), so others will be able to help you.

Now find your device source on [LineageOS](github.com/lineageos) GitHub, it will be named `android_device_[MANUFACTURER]_[CODENAME]`, now fork that repo to your GitHub organization, and open file named lineage.dependencies, its content will look like this:

```

[
  {
    "repository": "android_device_[MANUFACTURER]_common",
    "target_path": "device/[MANUFACTURER]/common"
  },
  {
    "repository": "android_device_[MANUFACTURER]_sdm845-common",
    "target_path": "device/[MANUFACTURER]/sdm845-common"
  }
]
```

Now go to LineageOS organization again and look for repos with names that you can find in the repository key (android_device...) and fork them to your organization.

Then there's a harder part, you need to find the vendor for your device, it will be named something like `vendor_[MANUFACTURER]_sdm845_****`, you need to find it on GitHub or ask for help in @Halium on telegram.

After you for all these repos, open your organization on GitHub and create a new file in BUILDDIR/halium/devices/manifests/[MANUFACTURER]_[CODENAME].xml

```
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
    <project path="android/kernel/[MANUFACTURER]/sdm845" name="ubports-[CODENAME]/android_kernel_[MANUFACTURER]_sdm845" revision="halium-9.0" />
</manifest>
```

* The path is created from GitHub repo name, with _ replaced into /
* Name is the link to your GitHub repo without https://github.com/ (TODO: Document remotes)
* Revision is git branch, most likely one of Halium-9.0, Pie, lineage-16.0 it should match your android version.

create `<project .../>` entry for every repository in your organization. ([Take this as a good example](https://oldpc.mrcyjanek.net/git/ubports-oneplus6/documentation/src/branch/master/oneplus_fajita.xml))

After you are done, set up your device source by using following command:

```./halium/devices/setup [CODENAME]```

It may take some time because it's doing `repo sync` with your device-specific sources.

Now you can build halium-boot