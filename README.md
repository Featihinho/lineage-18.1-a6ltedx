<div align="center"><img src="./.github/m3/hero-v10.svg" width="100%" align="top" alt="LineageOS 18.1" /><img src="./.github/m3/sec-sources-v5.svg" width="100%" align="top" alt="Source Repositories" /><a href="https://github.com/Featihinho/android_kernel_samsung_exynos7870/tree/lineage-18.1-a6ltedx"><img src="./.github/m3/row-kernel-v8.svg" width="100%" align="top" alt="Kernel Source (GPLv2)" /></a><a href="https://github.com/Featihinho/android_device_samsung_a6ltedx/tree/lineage-18.1-a6ltedx"><img src="./.github/m3/row-device-v8.svg" width="100%" align="top" alt="Device Tree" /></a><a href="https://github.com/Featihinho/android_device_samsung_universal7870-common/tree/lineage-18.1-a6ltedx"><img src="./.github/m3/row-common-v8.svg" width="100%" align="top" alt="Common Device Tree" /></a><a href="https://github.com/Featihinho/android_vendor_samsung_a6ltedx/tree/lineage-18.1-a6ltedx"><img src="./.github/m3/row-vendor-v8.svg" width="100%" align="top" alt="Vendor Blobs" /></a><a href="https://github.com/Featihinho/android_vendor_samsung_universal7870-common/tree/lineage-18.1-a6ltedx"><img src="./.github/m3/row-common-vendor-v8.svg" width="100%" align="top" alt="Common Vendor Blobs" /></a><a href="./local_manifests/a6ltedx.xml"><img src="./.github/m3/row-manifest-v8.svg" width="100%" align="top" alt="Local Manifest" /></a><a href="./patches/"><img src="./.github/m3/row-patches-v8.svg" width="100%" align="top" alt="Source Patches" /></a><a href="./apply_patches.sh"><img src="./.github/m3/row-script-v8.svg" width="100%" align="top" alt="Patch Script" /></a></div>

<div align="center"><img src="./.github/m3/sec-build-v5.svg" width="100%" align="top" alt="Build Instructions" /></div>

#### 1. Initialize LineageOS Source
```bash
mkdir -p ~/lineage && cd ~/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-18.1 --git-lfs
```

#### 2. Configure Local Manifest & Sync Repositories
```bash
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/Featihinho/lineage-18.1-a6ltedx/main/local_manifests/a6ltedx.xml \
  -o .repo/local_manifests/a6ltedx.xml
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

#### 3. Apply Required Source Patches
```bash
git clone https://github.com/Featihinho/lineage-18.1-a6ltedx.git /tmp/lineage-18.1-a6ltedx
bash /tmp/lineage-18.1-a6ltedx/apply_patches.sh "$PWD"
```

#### 4. Start the Build
```bash
source build/envsetup.sh
lunch lineage_a6lte-userdebug
mka bacon
```
