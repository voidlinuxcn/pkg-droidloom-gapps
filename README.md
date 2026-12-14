# Droidloom GApps for Void Linux

Optional Google apps (Play Store / GMS) add-on for Droidloom, repackaged locally from upstream Droidloom releases for glibc `x86_64` and `aarch64`. Because the upstream archive contains proprietary Google APKs, this repository distributes only the Void XBPS recipe (`restricted=yes`) and is not published to public binary mirrors.

## Local Build & Install

From a directory containing your official `void-packages` checkout:

```sh
git clone https://github.com/voidlinuxcn/pkg-droidloom-gapps.git
cp -a pkg-droidloom-gapps/srcpkgs/droidloom-gapps void-packages/srcpkgs/
cd void-packages
printf '%s\n' 'XBPS_ALLOW_RESTRICTED=yes' >> etc/conf
./xbps-src pkg droidloom-gapps
sudo xbps-install -R "$PWD/hostdir/binpkgs/nonfree" droidloom-gapps
```

Or install directly with `vcn` from `voidlinuxcn/source-packages`.
