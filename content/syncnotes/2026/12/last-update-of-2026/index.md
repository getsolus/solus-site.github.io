---
authors:
- image: https://avatars.githubusercontent.com/u/5157277?v=4
  link: https://github.com/EbonJaeger
  name: Evan Maddock
tags:
- dux-desktop
- niri
- sync
date: '2026-12-30'
title: 'Last Update of 2026'
url: '/:year/:month/last-update-of-2026'
---

Heya folks! It's sync day, and that means it's time for the weekly Solus roundup! This is the last sync of 2026. It's been one heck of a year, and we are grateful for everyone who has stuck around for another year. Thank you, and happy holidays to you all!

## Highlights

{{< callout type="important" >}}

**LTS kernel users:** Our LTS kernel will be moving to the 7.3 series in the mid-to-near future! When that happens, the NVIDIA 470 driver will be deprecated. Now is the time to begin planning for that upgrade.

{{</ callout >}}

### Niri

The Niri scrolling Wayland compositor has been updated to version 26.12. This is a pretty major update for the compositor, bringing many months of new features, fixes, and improvements. Check out the full release announcement [here](https://github.com/niri-wm/niri/releases/tag/v26.12).

### Dux Desktop

The Dux team has released a new point release to the 2.2 series. This is mostly a bugfix release, but there are a few extra goodies in there, as well, including some improved support for the [Umbriel](https://noctalia.dev/umbriel) compositor done by our good friend ReillyBrogan. Check out the release notes for the shell [here](https://github.com/duxlabs-dev/dux-shell/releases/tag/v2.2.2).

### Cryptomator

The Cryptomator package has been deprecated from the repository. Upstream requires the latest JDK, and we only package the last one or two LTS versions. This is a problem for us, because the version we are on has known security vulnerabilities, and we can't upgrade the package to a newer version because of the JDK requirement. So, we had to deprecate the package.

### UZDoom

[UZDoom](https://github.com/UZDoom/UZDoom), a community fork of the long running GZDoom sourceport/engine for Doom Engine games, has been added to the repository. It replaces the preceding GZDoom project after some struggles between the developers of the GZDoom project and the community. If you had GZDoom installed, it will be automatically replaced by UZDoom.

## Security updates

As usual, there are a bunch of security updates this week. Make sure you install all available updates for all the latest security fixes.

{{< details title="Packages" closed="true" >}}

- **containerd** was updated to **2.4.4-82** ([@Jaredy899](https://github.com/getsolus/packages/commit/6847c7031090af45861e65a5b6fb594e9156e718)). Includes security fixes for [CVE-2026-156993](https://nvd.nist.gov/vuln/detail/CVE-2026-156993), [CVE-2026-53490](https://nvd.nist.gov/vuln/detail/CVE-2026-53490), [CVE-2026-156994](https://nvd.nist.gov/vuln/detail/CVE-2026-156994).
- **freerdp** was updated to **3.35.1-65** ([@EbonJaeger](https://github.com/getsolus/packages/commit/7f97e22ecc6c79e25ade0d6a559e0c3322be72c9)). Includes security fixes for [GHSA-j42h-58pj-5pfj](https://github.com/advisories/GHSA-j42h-58pj-5pfj).
- **glances** was updated to **5.0.1-69** ([@clintre](https://github.com/getsolus/packages/commit/b67b6f57bab9f732e9252b703d29125f9de8fe8c)). Includes security fixes for [GHSA-h4jw-v5r2-v63f](https://github.com/advisories/GHSA-h4jw-v5r2-v63f), [GHSA-vg86-hh3p-88wj](https://github.com/advisories/GHSA-vg86-hh3p-88wj), [GHSA-r8cv-8799-x5hw](https://github.com/advisories/GHSA-r8cv-8799-x5hw).
- **glib2** was updated to **2.90.3-134** ([@malfisya](https://github.com/getsolus/packages/commit/7dcff9b05722382ef13795da051f6bff1ae50815)). Includes security fixes for [CVE-2026-86469](https://nvd.nist.gov/vuln/detail/CVE-2026-86469), [CVE-2026-140063](https://nvd.nist.gov/vuln/detail/CVE-2026-140063).
- **glibc** was updated to **2.44-150** ([@EbonJaeger](https://github.com/getsolus/packages/commit/02e5de3169776b3acb540a13774f750362532eb0)). Includes security fixes for [CVE-2026-148716](https://nvd.nist.gov/vuln/detail/CVE-2026-148716), [CVE-2026-146837](https://nvd.nist.gov/vuln/detail/CVE-2026-146837).
- **glow** was updated to **3.1.1-10** ([@EbonJaeger](https://github.com/getsolus/packages/commit/b99a803426e7d2a5b169729e758a422858a7f981)). Includes security fixes for [GHSA-7r69-2j7x-frmh](https://github.com/advisories/GHSA-7r69-2j7x-frmh).
- **iperf** was updated to **3.22.2-11** ([@clintre](https://github.com/getsolus/packages/commit/cbb7140ba47b4557913b8bd9aa669e6992bb9337)). Includes security fixes for [CVE-2026-148288](https://nvd.nist.gov/vuln/detail/CVE-2026-148288).
- **onionshare** was updated to **2.7.3-20** ([@clintre](https://github.com/getsolus/packages/commit/bb20edd7501a3aa6bd7d0079ee202dc66bdc7638)). Includes security fixes for [CVE-2026-54706](https://nvd.nist.gov/vuln/detail/CVE-2026-54706), [CVE-2026-54707](https://nvd.nist.gov/vuln/detail/CVE-2026-54707), [GHSA-vc3q-8pwp-9hw6](https://github.com/advisories/GHSA-vc3q-8pwp-9hw6), [GHSA-c2xx-7wjr-f25x](https://github.com/advisories/GHSA-c2xx-7wjr-f25x), [GHSA-2pj7-hh2q-hjrh](https://github.com/advisories/GHSA-2pj7-hh2q-hjrh).
- **onionshare-cli** was updated to **2.7.3-11** ([@clintre](https://github.com/getsolus/packages/commit/043ee03bcb0f1e964d6d27d1e371c94b334a05e3)). Includes security fixes for [CVE-2026-54706](https://nvd.nist.gov/vuln/detail/CVE-2026-54706), [CVE-2026-54707](https://nvd.nist.gov/vuln/detail/CVE-2026-54707), [GHSA-vc3q-8pwp-9hw6](https://github.com/advisories/GHSA-vc3q-8pwp-9hw6), [GHSA-c2xx-7wjr-f25x](https://github.com/advisories/GHSA-c2xx-7wjr-f25x), [GHSA-2pj7-hh2q-hjrh](https://github.com/advisories/GHSA-2pj7-hh2q-hjrh).
- **perl-datetime** was updated to **1.69-16** ([@clintre](https://github.com/getsolus/packages/commit/a56574cbad65f1ee425619601bdef997a5053479)). Includes security fixes for [CVE-2026-161367](https://nvd.nist.gov/vuln/detail/CVE-2026-161367), [CVE-2026-161368](https://nvd.nist.gov/vuln/detail/CVE-2026-161368).
- **rsync** was updated to **3.5.3-27** ([@clintre](https://github.com/getsolus/packages/commit/9ab79d4229273562145a35b5fe5d70c84f091ace)). Includes security fixes for [CVE-2026-155835](https://nvd.nist.gov/vuln/detail/CVE-2026-155835), [CVE-2026-155834](https://nvd.nist.gov/vuln/detail/CVE-2026-155834).
- **sccache** was updated to **0.23.0-16** ([@EbonJaeger](https://github.com/getsolus/packages/commit/5539a2b66ae459b2cec68d6a2559b2a467bd048b)). Includes security fixes for [GHSA-4j3p-mjmx-fxr3](https://github.com/advisories/GHSA-4j3p-mjmx-fxr3), [GHSA-h76w-3vf2-9wj8](https://github.com/advisories/GHSA-h76w-3vf2-9wj8), [GHSA-gq5p-45qq-p4vc](https://github.com/advisories/GHSA-gq5p-45qq-p4vc), [GHSA-4pfj-gm88-pm86](https://github.com/advisories/GHSA-4pfj-gm88-pm86), [GHSA-v7c6-32gx-rg97](https://github.com/advisories/GHSA-v7c6-32gx-rg97), [GHSA-725j-wqx9-2f49](https://github.com/advisories/GHSA-725j-wqx9-2f49), [GHSA-839r-fj4j-3rg9](https://github.com/advisories/GHSA-839r-fj4j-3rg9), [GHSA-gx43-8h3r-rhc6](https://github.com/advisories/GHSA-gx43-8h3r-rhc6), [GHSA-cqf9-6pjx-xhg5](https://github.com/advisories/GHSA-cqf9-6pjx-xhg5), [GHSA-v3mw-hjch-8hrc](https://github.com/advisories/GHSA-v3mw-hjch-8hrc).
- **vim** was updated to **9.2.1611-183** ([@clintre](https://github.com/getsolus/packages/commit/06870cccfa05e47294bb7edae3cece734b2720ab)). Includes security fixes for [CVE-2026-160590](https://nvd.nist.gov/vuln/detail/CVE-2026-160590), [CVE-2026-160641](https://nvd.nist.gov/vuln/detail/CVE-2026-160641), [CVE-2026-160592](https://nvd.nist.gov/vuln/detail/CVE-2026-160592), [CVE-2026-160593](https://nvd.nist.gov/vuln/detail/CVE-2026-160593), [CVE-2026-160591](https://nvd.nist.gov/vuln/detail/CVE-2026-160591), [CVE-2026-160589](https://nvd.nist.gov/vuln/detail/CVE-2026-160589).
- **wireshark** was updated to **5.0.1-111** ([@silkeh](https://github.com/getsolus/packages/commit/138fc8e010a10b45b9e4b5c15f133d2583171e56)). Includes security fixes for [CVE-2026-152844](https://nvd.nist.gov/vuln/detail/CVE-2026-152844), [CVE-2026-152842](https://nvd.nist.gov/vuln/detail/CVE-2026-152842), [CVE-2026-152832](https://nvd.nist.gov/vuln/detail/CVE-2026-152832), [CVE-2026-152834](https://nvd.nist.gov/vuln/detail/CVE-2026-152834), [CVE-2026-152838](https://nvd.nist.gov/vuln/detail/CVE-2026-152838), [CVE-2026-152839](https://nvd.nist.gov/vuln/detail/CVE-2026-152839), [CVE-2026-152840](https://nvd.nist.gov/vuln/detail/CVE-2026-152840), [CVE-2026-152833](https://nvd.nist.gov/vuln/detail/CVE-2026-152833), [CVE-2026-152841](https://nvd.nist.gov/vuln/detail/CVE-2026-152841), [CVE-2026-152845](https://nvd.nist.gov/vuln/detail/CVE-2026-152845), [CVE-2026-153957](https://nvd.nist.gov/vuln/detail/CVE-2026-153957), [CVE-2026-152836](https://nvd.nist.gov/vuln/detail/CVE-2026-152836), [CVE-2026-152835](https://nvd.nist.gov/vuln/detail/CVE-2026-152835), [CVE-2026-152837](https://nvd.nist.gov/vuln/detail/CVE-2026-152837), [CVE-2026-152831](https://nvd.nist.gov/vuln/detail/CVE-2026-152831), [CVE-2026-152843](https://nvd.nist.gov/vuln/detail/CVE-2026-152843), [CVE-2026-152830](https://nvd.nist.gov/vuln/detail/CVE-2026-152830).

{{</ details >}}

## General updates

{{< details title="Packages" closed="true" >}}

- **7zip** was updated to **26.07-7** ([@clintre](https://github.com/getsolus/packages/commit/7f3f30f40bc35b5af832e5dd5a879f05150b727b)).
- **android-tools** was updated to **37.0.1-33** ([@MountainDave27](https://github.com/getsolus/packages/commit/6c9d60bd80479c354afce48c553130c73152d72f)).
- **antidote** was updated to **2.4.0-7** ([@clintre](https://github.com/getsolus/packages/commit/64629fdb955c7a11e980303933b12848c7701516)).
- **aquamarine** was updated to **0.12.1-29** ([@EbonJaeger](https://github.com/getsolus/packages/commit/935fbd7a0ba359ee3d0084822511b19d7666e5ca)).
- **autoconf-archive** was updated to **2026.12.26-10** ([@EbonJaeger](https://github.com/getsolus/packages/commit/404af4490dbeb1e9a2ec9638087f7b9a724599ff)).
- **autofs** was updated to **5.2.1-15** ([@clintre](https://github.com/getsolus/packages/commit/bce8d5a5ccadc12b0cf55ac5dc08553b7b677ff7)).
- **bash-completion** was updated to **2.19.0-30** ([@clintre](https://github.com/getsolus/packages/commit/656d4861e583c30538bfcad5d9b4cd75f9dc76a6)).
- **bcachefs-tools** was updated to **1.40.2-6** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e301b3081e100cad358d6751964c4147202cef58)).
- **beets** was updated to **2.15.0-23** ([@clintre](https://github.com/getsolus/packages/commit/9e1581626bb03e6435195faa22cac6256e50d91d)).
- **bitwarden-cli** was updated to **2026.11.2-37** ([@silkeh](https://github.com/getsolus/packages/commit/ec1d2da244de31c8ce9dd3360e9b95aa42eab02f)).
- **bottom** was updated to **0.16.0-43** ([@EbonJaeger](https://github.com/getsolus/packages/commit/23f6e327eeacc7e5faf7da5e3816dcf7ee24ca53)).
- **cmus** was updated to **2.13.1-28** ([@clintre](https://github.com/getsolus/packages/commit/d27a7688b005de6ef53f3ae98289278da13ee1f0)).
- **containerd** was updated to **2.4.4-82** ([@Jaredy899](https://github.com/getsolus/packages/commit/6847c7031090af45861e65a5b6fb594e9156e718)). Includes security fixes for [CVE-2026-156994](https://nvd.nist.gov/vuln/detail/CVE-2026-156994), [CVE-2026-53490](https://nvd.nist.gov/vuln/detail/CVE-2026-53490), [CVE-2026-156993](https://nvd.nist.gov/vuln/detail/CVE-2026-156993).
- **coreutils** was updated to **9.13-47** ([@clintre](https://github.com/getsolus/packages/commit/8cc376eefb8316c740f0cbfd8518b645d6fc6d45)).
- **cowsql** was updated to **1.15.10-4** ([@EbonJaeger](https://github.com/getsolus/packages/commit/5925a556118ca2dc9edd284d0839e3373ce74244)).
- **cppcheck** was updated to **2.23.1-38** ([@silkeh](https://github.com/getsolus/packages/commit/d01cfb014dcfd4b50b09a4800d90bb8b24408c57)).
- **cpptrace** was updated to **1.0.4-2** ([@EbonJaeger](https://github.com/getsolus/packages/commit/44d6ea70b8cfd8a5090c67b75be9f9b694e3469d)).
- **dav1d** was updated to **1.6.0-34** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ea32fdd6e72e28ec0227e522800facaf5e5ff18f)).
- **dcraw** was updated to **9.28.0-9** ([@EbonJaeger](https://github.com/getsolus/packages/commit/5c196b38b489d1e4c69d3786e82848b65dd76c2d)).
- **ddgr** was updated to **2.3-15** ([@davidjharder](https://github.com/getsolus/packages/commit/28b115b60e10e35ae0c1d55bdea0d3e0a296f15d)).
- **deadbeef** was updated to **1.10.4-60** ([@clintre](https://github.com/getsolus/packages/commit/a964c25acbffc200049e460f5e288a4c8ea7cac0)).
- **deja-dup** was updated to **50.3-42** ([@malfisya](https://github.com/getsolus/packages/commit/be0bb048c308ca90a8d8be1a69bafa8124fe9e52)).
- **digikam** was updated to **9.2.0-77** ([@EbonJaeger](https://github.com/getsolus/packages/commit/17a6739b61e9740023b3a088f310c24d481f18ae)).
- **dolphin-emu** was updated to **2612-98** ([@malfisya](https://github.com/getsolus/packages/commit/0483060928df15481faec152687a8b46dd491a3f)).
- **dotnet** was updated to **10.0.11-17** ([@EbonJaeger](https://github.com/getsolus/packages/commit/26756452f2564736b31bae8e16feaaaf96645858), [@EbonJaeger](https://github.com/getsolus/packages/commit/21fdaca77a43408389e17394d97622c21066e0f3)).
- **drm_info** was updated to **2.10.0-4** ([@EbonJaeger](https://github.com/getsolus/packages/commit/67f3a256965105ac8d889180de7beb89f3ea6627)).
- **dux-calendar** was updated to **2.2.2-16** ([@EbonJaeger](https://github.com/getsolus/packages/commit/93987780c81fa064efe50bcf4ae4f9dd452f27c9)).
- **dux-edit** was updated to **2.2.2-3** ([@EbonJaeger](https://github.com/getsolus/packages/commit/b17fed2cef4c4037f60d4a436f68b7dfc1f4f52f)).
- **dux-files** was updated to **2.2.2-7** ([@EbonJaeger](https://github.com/getsolus/packages/commit/7b796518a339b9b22942a6f5d03f1dd8e82b4c2c)).
- **dux-gop** was updated to **2.2.2-10** ([@EbonJaeger](https://github.com/getsolus/packages/commit/6fbdc1975fde3be53fcb09058c6b804fec897437)).
- **dux-greeter** was updated to **2.2.2-3** ([@EbonJaeger](https://github.com/getsolus/packages/commit/14c5fd765908f8dfbb0ddd684ead2c5320ac8cd1)).
- **dux-icons** was updated to **2.2.2-2** ([@EbonJaeger](https://github.com/getsolus/packages/commit/700dbf361e54d2d6360829bc88ca07ab9daa8567)).
- **dux-qt-runtime** was updated to **0.4.93-7** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f14f486507b6f4edd5383054baeb9d18d2b20169), [@EbonJaeger](https://github.com/getsolus/packages/commit/a5c85ba68b7b84c5a180a7d89351ed1bb026ee75), [@EbonJaeger](https://github.com/getsolus/packages/commit/696cf4fd8a98823fdb10ece9c2b0ac447226a10c)).
- **dux-search** was updated to **2.2.2-9** ([@EbonJaeger](https://github.com/getsolus/packages/commit/d88a13ce1e7acb6fb0df1e809487d9b756843ff6)).
- **dux-shell** was updated to **2.2.2-19** ([@EbonJaeger](https://github.com/getsolus/packages/commit/61eedd0f961f2b14a77b95b27c7cb9b8c89686b7)).
- **efl** was updated to **1.28.1-42** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ed49e3e967b39232f3ccbb39ecf352f6c580f9fe)).
- **element** was updated to **1.12.38-223** ([@silkeh](https://github.com/getsolus/packages/commit/470d5105365a7e321f7dd8e8bbd596fa1ac5a3c7)).
- **etlegacy** was updated to **2.86.2-10** ([@clintre](https://github.com/getsolus/packages/commit/23bbfb4d6e493281d8c0572f50bf87626c137cf3)).
- **evince** was updated to **48.7-75** ([@malfisya](https://github.com/getsolus/packages/commit/7fda88329f70f6b9234c40e7fb7890e14c7cc13c)).
- **fast-float** was updated to **9.0.2-4** ([@EbonJaeger](https://github.com/getsolus/packages/commit/bb5b5e43738841eb86f65054cbea5366f7d05d96)).
- **fastfetch** was updated to **2.73.1-87** ([@Jaredy899](https://github.com/getsolus/packages/commit/6a2e760e1c8fee10975647e84cd2b17823cf6074)).
- **faugus-launcher** was updated to **2.7.2-29** ([@malfisya](https://github.com/getsolus/packages/commit/767b64c4da40a1dd0b8e6772e266e6a775e88e34)).
- **ffmpeg** was updated to **9.0.2-189** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c2ecc69d001ee4ec751a65ad868a68fb188f5dca)).
- **flacon** was updated to **13.0.2-17** ([@sebo505](https://github.com/getsolus/packages/commit/02efe4f4beb9fe2b50ea79e01833ab05a6a88ca0)).
- **fontconfig** was updated to **2.19.0-59** ([@EbonJaeger](https://github.com/getsolus/packages/commit/8c8191bcd4cb091263b32038077f8c805e5722c3)).
- **freeimage** was updated to **3.18.0-18** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4b3dd42ed494a02e532fb75bf68b5e52b1c74ec8)).
- **freerdp** was updated to **3.35.1-65** ([@EbonJaeger](https://github.com/getsolus/packages/commit/7f97e22ecc6c79e25ade0d6a559e0c3322be72c9)). Includes security fixes for [GHSA-j42h-58pj-5pfj](https://github.com/advisories/GHSA-j42h-58pj-5pfj).
- **fzf** was updated to **0.77.0-62** ([@malfisya](https://github.com/getsolus/packages/commit/7e679dd76b9d05295cf7dbd98ea9e2bf4a399787)).
- **gcr-4** was updated to **4.4.1-14** ([@MountainDave27](https://github.com/getsolus/packages/commit/d676f1a8576d3b34cfd62f3126111cdf4e2d2ef2)).
- **geary** was updated to **51.0-55** ([@EbonJaeger](https://github.com/getsolus/packages/commit/6eec321089f9993ad21776415c8714115f4deff6)).
- **gegl** was updated to **0.4.70-70** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3c76eb039dc231d4310a68511e2a77b8d9f00f12)).
- **geonkick** was updated to **3.9.3-31** ([@malfisya](https://github.com/getsolus/packages/commit/2399b62d1ee222cb884ee009f820a47136fa93f5)).
- **glab** was updated to **1.141.0-47** ([@silkeh](https://github.com/getsolus/packages/commit/5e0973d9832f77d4d7b00acd20ed8e0634b9b572)).
- **glances** was updated to **5.0.1-69** ([@clintre](https://github.com/getsolus/packages/commit/b67b6f57bab9f732e9252b703d29125f9de8fe8c)). Includes security fixes for [GHSA-r8cv-8799-x5hw](https://github.com/advisories/GHSA-r8cv-8799-x5hw), [GHSA-vg86-hh3p-88wj](https://github.com/advisories/GHSA-vg86-hh3p-88wj), [GHSA-h4jw-v5r2-v63f](https://github.com/advisories/GHSA-h4jw-v5r2-v63f).
- **glib2** was updated to **2.90.3-134** ([@malfisya](https://github.com/getsolus/packages/commit/7dcff9b05722382ef13795da051f6bff1ae50815)). Includes security fixes for [CVE-2026-140063](https://nvd.nist.gov/vuln/detail/CVE-2026-140063), [CVE-2026-86469](https://nvd.nist.gov/vuln/detail/CVE-2026-86469).
- **glibc** was updated to **2.44-150** ([@EbonJaeger](https://github.com/getsolus/packages/commit/02e5de3169776b3acb540a13774f750362532eb0)). Includes security fixes for [CVE-2026-146837](https://nvd.nist.gov/vuln/detail/CVE-2026-146837), [CVE-2026-148716](https://nvd.nist.gov/vuln/detail/CVE-2026-148716).
- **glow** was updated to **3.1.1-10** ([@EbonJaeger](https://github.com/getsolus/packages/commit/b99a803426e7d2a5b169729e758a422858a7f981)). Includes security fixes for [GHSA-7r69-2j7x-frmh](https://github.com/advisories/GHSA-7r69-2j7x-frmh).
- **gnome-nibbles** was updated to **4.6.3-25** ([@malfisya](https://github.com/getsolus/packages/commit/713c9f54927c4bd3e9a19a9bdcbf66f042624570)).
- **gnumeric** was updated to **1.12.63-53** ([@malfisya](https://github.com/getsolus/packages/commit/c49df695d763b1d92780fd78d27eb4915c389109)).
- **gopass** was updated to **1.18.3-49** ([@silkeh](https://github.com/getsolus/packages/commit/3947ca411706bfd39d227890da7b78a4c95abab6)).
- **gopls** was updated to **0.25.0-13** ([@silkeh](https://github.com/getsolus/packages/commit/ab74b2a1ee8fe0080a3e0a3ce2a3c7d5b23efed4)).
- **gperftools** was updated to **2.18.1-9** ([@EbonJaeger](https://github.com/getsolus/packages/commit/acd16f754ba57a365fbc930949ba98be754b3a45)).
- **gstreamer** was updated to **1.28.10-155** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ba388392d0863b126a6c30b713755fcdadb26854)).
- **gvfs** was updated to **1.62.0-122** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f5d6e5f8055b773925b343decc7ea0989f249bf6)).
- **gwenhywfar** was updated to **5.14.6-20** ([@malfisya](https://github.com/getsolus/packages/commit/fcd9c60ff587a5c39ddd60030951e7cfc2d458de)).
- **hardinfo2** was updated to **2.3.7-4** ([@clintre](https://github.com/getsolus/packages/commit/828e94869ef19ce6e0bb58c4d49ba1f08a6b1c00)).
- **headset-control** was updated to **4.4.0-12** ([@silkeh](https://github.com/getsolus/packages/commit/f4205a429a42584b4913bb32e014300b57f02313)).
- **heaptrack** was updated to **1.5.0-9** ([@EbonJaeger](https://github.com/getsolus/packages/commit/bcd275b7d9c6ac2178093860a6bc08e50707479c)).
- **helixnotes** was updated to **1.4.0-14** ([@clintre](https://github.com/getsolus/packages/commit/d0344143805e0ad6389555c51562e36052970a15)).
- **hugo** was updated to **0.173.1-238** ([@davidjharder](https://github.com/getsolus/packages/commit/8f13cca8574e29c7ca30604375054da290efc832)).
- **ideviceinstaller** was updated to **1.1.1-9** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4044fd73a7262da8aee44a07ad6ce7c3085f5ee8)).
- **ifuse** was updated to **1.1.4-11** ([@EbonJaeger](https://github.com/getsolus/packages/commit/54d8e435e91afd6b685e5fc71a9a45faf5158a72)).
- **intel-gpu-tools** was updated to **2.7-21** ([@EbonJaeger](https://github.com/getsolus/packages/commit/da1de10287fe71c2b74f404274ca0c6d1ddab4ba)).
- **iperf** was updated to **3.22.2-11** ([@clintre](https://github.com/getsolus/packages/commit/cbb7140ba47b4557913b8bd9aa669e6992bb9337)). Includes security fixes for [CVE-2026-148288](https://nvd.nist.gov/vuln/detail/CVE-2026-148288).
- **iproute2** was updated to **7.4.0-41** ([@silkeh](https://github.com/getsolus/packages/commit/5d1c3b9fb38913bcaa4b5da091eeb5326ec76fb2)).
- **isl** was updated to **0.28.1-11** ([@EbonJaeger](https://github.com/getsolus/packages/commit/cff6831a033a1f7203d726f06635d531dc3e3ffc)).
- **jasper** was updated to **4.3.0-20** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9ad9ab19faad994ebcced48faea3a1c248db4e67)).
- **jxrlib** was updated to **1.5.0-7** ([@EbonJaeger](https://github.com/getsolus/packages/commit/26672422316158da8be9a535d1eb82a110663d35)).
- **kf6-kimageformats** was updated to **6.33.0-51** ([@EbonJaeger](https://github.com/getsolus/packages/commit/0acad0b56a2b1b12699943265e7022491866b866)).
- **kf6-solid** was updated to **6.33.0-44** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e0a6c7c089264d9a3fbe0fb24910cfab0d57e8d3)).
- **kio-extras** was updated to **26.08.3-170** ([@EbonJaeger](https://github.com/getsolus/packages/commit/06d51590092fdd76be801db18b4a4534f0d0661e)).
- **ktextaddons** was updated to **2.3.1-14** ([@HarveyDevel](https://github.com/getsolus/packages/commit/e6fb015a3ba7e986253ea12d878744edcf6abebb)).
- **kwin** was updated to **6.8.4-204** ([@EbonJaeger](https://github.com/getsolus/packages/commit/6ee3b32059386101b122ee6f62489852ce6c78a5)).
- **labwc** was updated to **0.20.4-22** ([@EbonJaeger](https://github.com/getsolus/packages/commit/40221cff04880b90002e6e3d61fa5eb496cb4704)).
- **lact** was updated to **0.10.2-21** ([@clintre](https://github.com/getsolus/packages/commit/3045a655d8022f7d2f7c13735a5768c1dbd19b09), [@EbonJaeger](https://github.com/getsolus/packages/commit/cf7b0907cec351188d9d2b893d83f7ddb9692038)).
- **lazygit** was updated to **0.69.0-71** ([@davidjharder](https://github.com/getsolus/packages/commit/8dd2736e87c9d32fd3622b21f4bb1f071ed5cec0)).
- **lenovo-legion-linux** was updated to **0.1.11-78** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c8fdbe76d166e7939dc2b1a44828d4efa029c744)).
- **libdisplay-info** was updated to **0.4.0-4** ([@HarveyDevel](https://github.com/getsolus/packages/commit/3ddbfa8feee00b8451ddf35a219d276a704415dc)).
- **libdovi** was updated to **3.5.0-7** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e415d80b91f405447dcaffc444818a8a8bda7ae5)).
- **libgoffice** was updated to **0.10.63-36** ([@malfisya](https://github.com/getsolus/packages/commit/09c1e801085bf579d509d33c25b1a88ac23228df)).
- **libgsf** was updated to **1.14.62-22** ([@malfisya](https://github.com/getsolus/packages/commit/db692452c8df70a65eb1f7f17305503054959088)).
- **libideviceactivation** was updated to **1.1.1-10** ([@EbonJaeger](https://github.com/getsolus/packages/commit/b5e8b0501c5d2459c11c48671f6a2cc2d1b3a5c2)).
- **libimobiledevice** was updated to **1.4.0-16** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e5222bf0be9ae293c7ccf0f87454c1d0339b5058)).
- **libimobiledevice-glue** was updated to **1.3.3-3** ([@EbonJaeger](https://github.com/getsolus/packages/commit/a7f5554417ac9a3ad59b9612263b2a0445781b4f)).
- **libksba** was updated to **1.9.3-16** ([@EbonJaeger](https://github.com/getsolus/packages/commit/dbf1b28cf12a1a82544e2ca6692dfe8a94f763cf)).
- **libnvme** was updated to **1.17.1-21** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f5e88e2646aa0dee02dd9afd3591eee677594bac)).
- **libplacebo** was updated to **7.387.0-34** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2c5d0b743d0042bf19a52b673716cffc29bbe352)).
- **libplist** was updated to **2.9.1-12** ([@EbonJaeger](https://github.com/getsolus/packages/commit/32759a3177e531b2979e87b0026c52e75846e384)).
- **libraw** was updated to **0.22.2-24** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3796af417982e56ef83ade3cdd32bced42e23641)).
- **libslirp** was updated to **4.9.9-10** ([@malfisya](https://github.com/getsolus/packages/commit/1f5d33f93cddc1c7d22ffefe23a0884f3a1db861)).
- **libtatsu** was updated to **1.2.0-3** ([@EbonJaeger](https://github.com/getsolus/packages/commit/74adf3d53f0a232e9b666c0aeedaf618b8ff7da2)).
- **libunwind** was updated to **1.10.0-13** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e16e944fd3182cdf8ed296253ea9814f8c720fc1)).
- **liburing** was updated to **2.16-6** ([@EbonJaeger](https://github.com/getsolus/packages/commit/a8c3825db9b749705f9d9e971a47dc2059b90b0c)).
- **libusbmuxd** was updated to **2.0.2-8** ([@EbonJaeger](https://github.com/getsolus/packages/commit/173b91aeeb61ed041a2add28c38ce10d5868ae83)).
- **libvpl** was updated to **2.18.0-7** ([@EbonJaeger](https://github.com/getsolus/packages/commit/6f9c841b15ae9b414d20f03b286470ca4b6e6c9b)).
- **libxfce4windowing** was updated to **4.20.7-12** ([@EbonJaeger](https://github.com/getsolus/packages/commit/8105e18646989b5122bc7af1a443ad7ff575997e)).
- **liferea** was updated to **2.0.4-41** ([@clintre](https://github.com/getsolus/packages/commit/cb7f7ca45dc60d17599b5aa2f6d3c6dfaf9fc0e6)).
- **ltrace** was updated to **0.7.3-6** ([@EbonJaeger](https://github.com/getsolus/packages/commit/d956268e97ee1ecc54b9452de73a74eaf0ecc6b3)).
- **lz4** was updated to **1.12.0-24** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2da2424f32c1b12c6bae32fab6cd6de0f134b1dc)).
- **marksman** was updated to **2026.01.28-7** ([@EbonJaeger](https://github.com/getsolus/packages/commit/50ab1334cf58d016de1dbf1da4af1bb999b4b47f)).
- **mesalib** was updated to **26.3.3-319** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9a8d8669df8fc9fc8b54e498e927220eb4b54d62)).
- **mgba** was updated to **0.11.0-61** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2be8c6f723adee8a3fb88a31d9c257ff54b0de2b)).
- **mir** was updated to **2.32.0-21** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4bcb060dc3b0601ca3b4962dd1143b69f44ed667)).
- **mpv** was updated to **0.42.0-139** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c33eb3576903827af6a7f44e1c5b30f628553e69), [@HarveyDevel](https://github.com/getsolus/packages/commit/8f671987dfa769f581c640af41f1c333e479c990)).
- **msedit** was updated to **2.1.0-6** ([@Jaredy899](https://github.com/getsolus/packages/commit/4b52d75d49214cc8307e2dd1d631e4f8a6a6c2ba)).
- **mutt** was updated to **2.5.0-40** ([@clintre](https://github.com/getsolus/packages/commit/5c2f9d3cc58a14ff7fda981c133b074d2604457b)).
- **mutter** was updated to **51.2-154** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3e44d8f7018c9ee3249f6d3dbb48ae88cbcab830)).
- **ncurses** was updated to **6.6.20261226-50** ([@thanhv1](https://github.com/getsolus/packages/commit/0df1b9fde729c8a6ca4165b6e9e467c9a846c3eb)).
- **nextcloud-client** was updated to **35.0.7-102** ([@silkeh](https://github.com/getsolus/packages/commit/482de6282d8744eedaa62975fc6bcf07c3d2a84b)).
- **ngtcp2** was updated to **1.27.1-4** ([@EbonJaeger](https://github.com/getsolus/packages/commit/74c61700fa8413156804706cf5df3b2fd8d9f89b)).
- **niri** was updated to **26.12-8** ([@EbonJaeger](https://github.com/getsolus/packages/commit/1f13f6df1d46773e252b49b08b58ff7c3a79c344), [@EbonJaeger](https://github.com/getsolus/packages/commit/885be3f65bc4cd91892998ed9044a97471c5a883)).
- **onionshare** was updated to **2.7.3-20** ([@clintre](https://github.com/getsolus/packages/commit/bb20edd7501a3aa6bd7d0079ee202dc66bdc7638)). Includes security fixes for [CVE-2026-54707](https://nvd.nist.gov/vuln/detail/CVE-2026-54707), [CVE-2026-54706](https://nvd.nist.gov/vuln/detail/CVE-2026-54706), [GHSA-2pj7-hh2q-hjrh](https://github.com/advisories/GHSA-2pj7-hh2q-hjrh), [GHSA-vc3q-8pwp-9hw6](https://github.com/advisories/GHSA-vc3q-8pwp-9hw6), [GHSA-c2xx-7wjr-f25x](https://github.com/advisories/GHSA-c2xx-7wjr-f25x).
- **onionshare-cli** was updated to **2.7.3-11** ([@clintre](https://github.com/getsolus/packages/commit/043ee03bcb0f1e964d6d27d1e371c94b334a05e3)). Includes security fixes for [CVE-2026-54707](https://nvd.nist.gov/vuln/detail/CVE-2026-54707), [CVE-2026-54706](https://nvd.nist.gov/vuln/detail/CVE-2026-54706), [GHSA-2pj7-hh2q-hjrh](https://github.com/advisories/GHSA-2pj7-hh2q-hjrh), [GHSA-vc3q-8pwp-9hw6](https://github.com/advisories/GHSA-vc3q-8pwp-9hw6), [GHSA-c2xx-7wjr-f25x](https://github.com/advisories/GHSA-c2xx-7wjr-f25x).
- **openssh** was updated to **10.7_p2-74** ([@EbonJaeger](https://github.com/getsolus/packages/commit/54cbd1f809dbf0fc588312574f269114cd528bb5), [@EbonJaeger](https://github.com/getsolus/packages/commit/7ed658a6d6edd799bba7dd58ab9c1dfc04eae4d9), [@EbonJaeger](https://github.com/getsolus/packages/commit/4f8db98e6d678c630429e6fd607409b37e108a87)).
- **openttd** was updated to **16.0-50** ([@Staudey](https://github.com/getsolus/packages/commit/22c48938e66ffc1872ac7c29c177dbbf902e4420)).
- **pandoc** was updated to **3.15-18** ([@EbonJaeger](https://github.com/getsolus/packages/commit/331ce355c87cf03f77b623a99484962741cc763a)).
- **perl-datetime** was updated to **1.69-16** ([@clintre](https://github.com/getsolus/packages/commit/a56574cbad65f1ee425619601bdef997a5053479)). Includes security fixes for [CVE-2026-161367](https://nvd.nist.gov/vuln/detail/CVE-2026-161367), [CVE-2026-161368](https://nvd.nist.gov/vuln/detail/CVE-2026-161368).
- **perl-datetime-locale** was updated to **1.47-15** ([@clintre](https://github.com/getsolus/packages/commit/0ca74458318c80273554081036ccaab728e6b042)).
- **perl-io-socket-ssl** was updated to **2.100-20** ([@clintre](https://github.com/getsolus/packages/commit/ea3b647b597a04b5eedc06576c3ac141cff6419a)).
- **pnpm** was updated to **12.31.0-8** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e985f1e5506734858e42a6de2ffe4510d09fd008)).
- **ppsspp** was updated to **2.0.2-50** ([@malfisya](https://github.com/getsolus/packages/commit/6db8785f4b8a628330d2ca3aa6c7a3db79578d7a)).
- **puddletag** was updated to **3.0.0-11** ([@clintre](https://github.com/getsolus/packages/commit/1df3d2465e47feb7a2b0945d0ac69cf7f5560440)).
- **python-bcrypt** was updated to **5.1.0-20** ([@clintre](https://github.com/getsolus/packages/commit/ad6384eaa8a44847852b7e04ab5b0411212ae386)).
- **python-bottle** was updated to **0.13.5-17** ([@clintre](https://github.com/getsolus/packages/commit/23643535f6376885f993728365adebea74e18abb)).
- **python-bottleneck** was updated to **1.6.1-18** ([@clintre](https://github.com/getsolus/packages/commit/bbd4221ad73a26eb4aaad41bec05d51961fa320e)).
- **python-cloudpickle** was updated to **3.1.3-20** ([@clintre](https://github.com/getsolus/packages/commit/837190317f697c5aeb6de257114bd51bbe7a415c)).
- **python-contourpy** was updated to **1.4.0-10** ([@clintre](https://github.com/getsolus/packages/commit/24d83b7349fd1f8d88de3bab469aa6d6b0e513f8)).
- **python-maturin** was updated to **1.17.1-73** ([@Staudey](https://github.com/getsolus/packages/commit/4bd72861910c938193ac5a0ab22cf072e8bd2d0f)).
- **python-types-pyyaml** was updated to **6.0.12.20261229-14** ([@silkeh](https://github.com/getsolus/packages/commit/7aa846b46f1ea9945fbc8980a643944a1a7e78d9)).
- **qbittorrent** was updated to **5.3.2-119** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2121f8823e250e6ebcc3ed47a863afcf4b09a6fe)).
- **qt5-imageformats** was updated to **5.15.18-33** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4319ace26488f14ac57cda7dff265ee0d1cbddb8)).
- **qt6-imageformats** was updated to **6.12.1-27** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4fa7a5c5798fa495db65c3b00cc975aeb02638eb)).
- **rsync** was updated to **3.5.3-27** ([@clintre](https://github.com/getsolus/packages/commit/9ab79d4229273562145a35b5fe5d70c84f091ace)). Includes security fixes for [CVE-2026-155834](https://nvd.nist.gov/vuln/detail/CVE-2026-155834), [CVE-2026-155835](https://nvd.nist.gov/vuln/detail/CVE-2026-155835).
- **rymdport** was updated to **3.9.0-17** ([@davidjharder](https://github.com/getsolus/packages/commit/4abbe6934810a5cfaf8294ea3d391c0bf35bde37)).
- **s-tui** was updated to **1.5.1-13** ([@malfisya](https://github.com/getsolus/packages/commit/afa3643dd90cd406a83f3528da05eb9421a071a7)).
- **sccache** was updated to **0.23.0-16** ([@EbonJaeger](https://github.com/getsolus/packages/commit/5539a2b66ae459b2cec68d6a2559b2a467bd048b)). Includes security fixes for [GHSA-cqf9-6pjx-xhg5](https://github.com/advisories/GHSA-cqf9-6pjx-xhg5), [GHSA-4pfj-gm88-pm86](https://github.com/advisories/GHSA-4pfj-gm88-pm86), [GHSA-gx43-8h3r-rhc6](https://github.com/advisories/GHSA-gx43-8h3r-rhc6), [GHSA-4j3p-mjmx-fxr3](https://github.com/advisories/GHSA-4j3p-mjmx-fxr3), [GHSA-v3mw-hjch-8hrc](https://github.com/advisories/GHSA-v3mw-hjch-8hrc), [GHSA-839r-fj4j-3rg9](https://github.com/advisories/GHSA-839r-fj4j-3rg9), [GHSA-gq5p-45qq-p4vc](https://github.com/advisories/GHSA-gq5p-45qq-p4vc), [GHSA-725j-wqx9-2f49](https://github.com/advisories/GHSA-725j-wqx9-2f49), [GHSA-v7c6-32gx-rg97](https://github.com/advisories/GHSA-v7c6-32gx-rg97), [GHSA-h76w-3vf2-9wj8](https://github.com/advisories/GHSA-h76w-3vf2-9wj8).
- **solseek** was updated to **1.6.7-63** ([@clintre](https://github.com/getsolus/packages/commit/0424c3a3b8e66cc32d6b1afc8267dd4bd1296200), [@clintre](https://github.com/getsolus/packages/commit/d8ee8643397de433ee4a0143b664670feed24c88)).
- **sox_ng** was updated to **14.9.0.2-36** ([@clintre](https://github.com/getsolus/packages/commit/596993156b9ff06fa4daf48f548d66a7dbea8f24)).
- **strace** was updated to **7.1-18** ([@EbonJaeger](https://github.com/getsolus/packages/commit/aff29444c2aafaaa64884ace730276cd57cd4687)).
- **streamlink** was updated to **8.7.0-80** ([@HarveyDevel](https://github.com/getsolus/packages/commit/4f84851e1085037e03201101834bf734de9e1401)).
- **stress-ng** was updated to **0.22.03-23** ([@clintre](https://github.com/getsolus/packages/commit/38184a0cd173a3192e7438708131b1963e7244e4)).
- **subnetcalc** was updated to **3.0.2-12** ([@silkeh](https://github.com/getsolus/packages/commit/4f024158e371b10e8d75aa725c903b273c81657c)).
- **sysprof** was updated to **51.0-22** ([@EbonJaeger](https://github.com/getsolus/packages/commit/340ebf4aad4070c976000d05f11eb6cc92dac0f0)).
- **tabularis** was updated to **0.39.0-22** ([@clintre](https://github.com/getsolus/packages/commit/d1f345581cdad068e9846bca512bb87a61360bd6)).
- **tlp** was updated to **1.11.0-26** ([@clintre](https://github.com/getsolus/packages/commit/f61779686acb98cdf6ddfe8f0f2ad2edc15184f3)).
- **umbriel** was updated to **1.1.0-2** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3302eea19bc59fff2255856726d5b57342a4906e)).
- **upower** was updated to **1.91.6-36** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3c181623133eb15266d0a9a42d700e13df07736e)).
- **usbmuxd** was updated to **1.1.1.99-12** ([@EbonJaeger](https://github.com/getsolus/packages/commit/1507bbf3d665b3d5f8fa508c95d8a920acb34b5b)).
- **uzdoom** was updated to **5.0.4-1** ([@malfisya](https://github.com/getsolus/packages/commit/2fc3947fc0a1e8d437fd76dda3340eec9bcb675c)).
- **vapoursynth** was updated to **83-52** ([@EbonJaeger](https://github.com/getsolus/packages/commit/5dd17f807dfb50430ff824bb54ad9ba30b532834)).
- **vim** was updated to **9.2.1611-183** ([@clintre](https://github.com/getsolus/packages/commit/06870cccfa05e47294bb7edae3cece734b2720ab)). Includes security fixes for [CVE-2026-160592](https://nvd.nist.gov/vuln/detail/CVE-2026-160592), [CVE-2026-160590](https://nvd.nist.gov/vuln/detail/CVE-2026-160590), [CVE-2026-160589](https://nvd.nist.gov/vuln/detail/CVE-2026-160589), [CVE-2026-160591](https://nvd.nist.gov/vuln/detail/CVE-2026-160591), [CVE-2026-160641](https://nvd.nist.gov/vuln/detail/CVE-2026-160641), [CVE-2026-160593](https://nvd.nist.gov/vuln/detail/CVE-2026-160593).
- **vivaldi-stable** was updated to **8.3.4191.69-394** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ba14579d8eb89c0c0195ed4190a0ceba7d8982dc)).
- **vorta** was updated to **0.12.3-39** ([@clintre](https://github.com/getsolus/packages/commit/8903f0365c52c05fddbee9dffc0227a489ff28db)).
- **waypipe** was updated to **0.11.4-8** ([@davidjharder](https://github.com/getsolus/packages/commit/ef067bc2d79181be78fe5fc9c0b8e376133ced7f)).
- **weasis** was updated to **4.8.2-6** ([@Bartmargos](https://github.com/getsolus/packages/commit/cd71eae4f0e26e2d8041db029ece88ac94cb8ab4)).
- **weston** was updated to **16.0.2-40** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c498caa609b93cf8a0def148ad9b6e51ee729ca5)).
- **wireshark** was updated to **5.0.1-111** ([@silkeh](https://github.com/getsolus/packages/commit/138fc8e010a10b45b9e4b5c15f133d2583171e56)). Includes security fixes for [CVE-2026-152844](https://nvd.nist.gov/vuln/detail/CVE-2026-152844), [CVE-2026-152834](https://nvd.nist.gov/vuln/detail/CVE-2026-152834), [CVE-2026-152838](https://nvd.nist.gov/vuln/detail/CVE-2026-152838), [CVE-2026-152842](https://nvd.nist.gov/vuln/detail/CVE-2026-152842), [CVE-2026-152839](https://nvd.nist.gov/vuln/detail/CVE-2026-152839), [CVE-2026-152845](https://nvd.nist.gov/vuln/detail/CVE-2026-152845), [CVE-2026-152832](https://nvd.nist.gov/vuln/detail/CVE-2026-152832), [CVE-2026-152840](https://nvd.nist.gov/vuln/detail/CVE-2026-152840), [CVE-2026-152841](https://nvd.nist.gov/vuln/detail/CVE-2026-152841), [CVE-2026-152836](https://nvd.nist.gov/vuln/detail/CVE-2026-152836), [CVE-2026-152843](https://nvd.nist.gov/vuln/detail/CVE-2026-152843), [CVE-2026-152831](https://nvd.nist.gov/vuln/detail/CVE-2026-152831), [CVE-2026-152837](https://nvd.nist.gov/vuln/detail/CVE-2026-152837), [CVE-2026-153957](https://nvd.nist.gov/vuln/detail/CVE-2026-153957), [CVE-2026-152833](https://nvd.nist.gov/vuln/detail/CVE-2026-152833), [CVE-2026-152830](https://nvd.nist.gov/vuln/detail/CVE-2026-152830), [CVE-2026-152835](https://nvd.nist.gov/vuln/detail/CVE-2026-152835).
- **wlroots** was updated to **0.20.3-31** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9e0c0eaf0dd14f465d54f5dfdd59b32a285fbabb)).
- **wxmaxima** was updated to **26.12.2-45** ([@malfisya](https://github.com/getsolus/packages/commit/a285438fc3eebeafcd15425beb38efcc298381bb)).
- **xfce4-calculator-plugin** was updated to **0.8.1-2** ([@Bartmargos](https://github.com/getsolus/packages/commit/d426b4a77b8c5805545266b8e5be4c2a13b46edf)).
- **xfce4-eyes-plugin** was updated to **4.7.1-2** ([@Bartmargos](https://github.com/getsolus/packages/commit/bc4b637d2d98b9c32cab3c322c02576d55a01b01)).
- **xfce4-mount-plugin** was updated to **1.2.1-2** ([@Bartmargos](https://github.com/getsolus/packages/commit/145b314e057cd743becfbefe6c9dd0ef96271533)).
- **xfce4-notes-plugin** was updated to **1.12.1-2** ([@Bartmargos](https://github.com/getsolus/packages/commit/37040064bd353a155386fbbea906013729d63515)).
- **xfce4-timer-plugin** was updated to **1.8.1-2** ([@Bartmargos](https://github.com/getsolus/packages/commit/ad7843f0f19ce8cd846402650cac87e1f9c5e459)).
- **xorg-server** was updated to **21.1.26-116** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f58be4ef58dda4617d8abb891d2e7a9bb4297e55)).
- **yquake2** was updated to **8.81-30** ([@malfisya](https://github.com/getsolus/packages/commit/7f7805747380976e87a3d4cb02fefc5c683b7bc6)).
- **zathura** was updated to **2026.12.22-35** ([@malfisya](https://github.com/getsolus/packages/commit/9b8d86c2e60376343f40dbbaae4d3672113d3403)).
- **zmusic** was updated to **1.3.0-14** ([@malfisya](https://github.com/getsolus/packages/commit/93f75a6e36e18894aa4b3ccc372785308059d059)).
- **zxing-cpp** was updated to **3.2.3-12** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4f7ced07ecb523530f61cb4f5a655cb8cfc123f0)).

{{</ details >}}

## Closing

Come to our forum to discuss this week's updates. The link is in the navigation bar at the top of the site.

For the list of currently known issues, see the [dedicated thread](https://discuss.getsol.us/d/12616-known-issues-49) for it. If you begin experiencing a bug, please look for an issue on [our issue tracker](https://github.com/getsolus/packages/issues), and open a new one if one does not exist.

That’s all for this week, folks! We'll be here same time, same place next week for another roundup of the news!
