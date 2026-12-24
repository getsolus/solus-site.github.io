---
authors:
- image: https://avatars.githubusercontent.com/u/5157277?v=4
  link: https://github.com/EbonJaeger
  name: Evan Maddock
tags:
- sync
- kernel
- security
date: '2026-12-23'
title: 'Week 52, 2026 Updates'
url: '/:year/:month/week-52-2026-updates'
---

Heya folks! It's sync day, and that means it's time for the weekly Solus roundup! The sync is a little early this week so that most of the team can spend time away from computer on Christmas, which would be our normal sync day. Merry Christmas to all who celebrate it!

## Highlights

### Kernels

The kernels have been updated this week. A few times, actually, but who's counting? The stable branch is now at version [7.3.11](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.11), and the LTS branch is now at version [6.18.71](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.18.71).

### Linux Studio Plugins

Our `lsp-plugins` package has been updated to [1.2.38](https://github.com/lsp-plugins/lsp-plugins/releases/tag/1.2.38). As a part of this update, we've split the package up in accordence to other distributions like aerynOS and Arch. That way, you only have to install what you actually need. The base package now only contains the license files for the project.

{{< callout type="warning" >}}
  EasyEffects users may find that some of their effects no longer work because LSP Plugins is not installed. This may be due to a problem in `eopkg`. Run the following to work around the issue:
  
  ```bash
  sudo eopkg install --reinstall lsp-plugins-lv2
  ```
{{</ callout >}}

### OpenCV

The OpenCV package has been updated to version 5.1.0. Their [5.0 release](https://opencv.org/opencv-5/) is a major modernization of the library, bringing a new DNN engine, stronger ONNX support, hardware acceleration improvements, and much more. As a result of this update, a couple of packages have been deprecated. RetroShare no longer builds against OpenCV as of version 5, and hasn't seen a release since 2023. It is available on FlatHub as a flatpak for anyone wanting it. The `eviacam` package has also been deprecated, as it hasn't seen action upstream since the early 2020's.

Our Nomacs package has OpenCV support disabled until the next stable release, which adds support for OpenCV 5. This update is expected in the near future, at which point support will be enabled in our package again.

## Security updates

Even though this is a slightly shorter sync cycle for us, there are still a number of security updates. Make sure you install all available updates for the latest vulnerability fixes.

{{< details title="Packages" closed="true" >}}

- **emacs** was updated to **31.1-52** ([@clintre](https://github.com/getsolus/packages/commit/06d459930578b576e969810b1d1dd38542e311da)). Includes security fixes for [CVE-2026-155801](https://nvd.nist.gov/vuln/detail/CVE-2026-155801), [CVE-2026-155802](https://nvd.nist.gov/vuln/detail/CVE-2026-155802).
- **kerberos** was updated to **1.22.5-26** ([@clintre](https://github.com/getsolus/packages/commit/da6e4e2885e96fee11d1a6621c6a9acb7be3abf6)). Includes security fixes for [CVE-2026-155441](https://nvd.nist.gov/vuln/detail/CVE-2026-155441).
- **libcbor** was updated to **0.15.2-10** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9334d2f5c1d5b1108fb8e41920122647ebcb52d5)). Includes security fixes for [GHSA-jjp4-73pq-ppx9](https://github.com/advisories/GHSA-jjp4-73pq-ppx9).
- **libcupsfilters** was updated to **2.1.2-11** ([@davidjharder](https://github.com/getsolus/packages/commit/aa39033e39c29fddaf66be1c95b00a7abd81fdff)). Includes security fixes for [CVE-2026-64611](https://nvd.nist.gov/vuln/detail/CVE-2026-64611), [CVE-2025-64503](https://nvd.nist.gov/vuln/detail/CVE-2025-64503), [CVE-2026-64612](https://nvd.nist.gov/vuln/detail/CVE-2026-64612).
- **perl-net-ssleay** was updated to **2.00-20** ([@clintre](https://github.com/getsolus/packages/commit/5fbe82871a87ed7a56b2702cc9feae2c9a426d09)). Includes security fixes for [CVE-2026-92292](https://nvd.nist.gov/vuln/detail/CVE-2026-92292).
- **qpdf** was updated to **12.4.4-31** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ff0529fb5f5ecb2d6376708a6cd99e341dcd414b)). Includes security fixes for [GHSA-m6gh-7c39-8qc3](https://github.com/advisories/GHSA-m6gh-7c39-8qc3), [GHSA-47qh-g4mq-h42h](https://github.com/advisories/GHSA-47qh-g4mq-h42h), [GHSA-5fxp-mr4w-mq79](https://github.com/advisories/GHSA-5fxp-mr4w-mq79), [GHSA-qm2v-vcc2-w352](https://github.com/advisories/GHSA-qm2v-vcc2-w352), [GHSA-xp7q-h22f-3xq8](https://github.com/advisories/GHSA-xp7q-h22f-3xq8), [GHSA-rqp2-c7cw-rpm7](https://github.com/advisories/GHSA-rqp2-c7cw-rpm7), [GHSA-3pf6-p758-8f9x](https://github.com/advisories/GHSA-3pf6-p758-8f9x), [GHSA-3v42-h8mj-8q3h](https://github.com/advisories/GHSA-3v42-h8mj-8q3h), [GHSA-944v-4qhg-2g4m](https://github.com/advisories/GHSA-944v-4qhg-2g4m).
- **samba** was updated to **4.23.15-119** ([@HarveyDevel](https://github.com/getsolus/packages/commit/fad937a7b9ec2b7a9b4bd51c312fa3f23921a0dd)). Includes security fixes for [CVE-2026-135115](https://nvd.nist.gov/vuln/detail/CVE-2026-135115), [CVE-2026-142146](https://nvd.nist.gov/vuln/detail/CVE-2026-142146), [CVE-2026-154252](https://nvd.nist.gov/vuln/detail/CVE-2026-154252), [CVE-2026-142144](https://nvd.nist.gov/vuln/detail/CVE-2026-142144), [CVE-2026-125636](https://nvd.nist.gov/vuln/detail/CVE-2026-125636), [CVE-2026-135113](https://nvd.nist.gov/vuln/detail/CVE-2026-135113), [CVE-2026-135112](https://nvd.nist.gov/vuln/detail/CVE-2026-135112), [CVE-2026-151236](https://nvd.nist.gov/vuln/detail/CVE-2026-151236), [CVE-2026-154253](https://nvd.nist.gov/vuln/detail/CVE-2026-154253), [CVE-2026-125632](https://nvd.nist.gov/vuln/detail/CVE-2026-125632), [CVE-2026-142149](https://nvd.nist.gov/vuln/detail/CVE-2026-142149), [CVE-2026-142147](https://nvd.nist.gov/vuln/detail/CVE-2026-142147), [CVE-2026-142145](https://nvd.nist.gov/vuln/detail/CVE-2026-142145), [CVE-2026-120375](https://nvd.nist.gov/vuln/detail/CVE-2026-120375), [CVE-2026-154254](https://nvd.nist.gov/vuln/detail/CVE-2026-154254).
- **starship** was updated to **1.28.1-33** ([@EbonJaeger](https://github.com/getsolus/packages/commit/d827600cbb93de9054923cbd272d4acdca11f2ae)). Includes security fixes for [GHSA-m9f3-8c77-j6v5](https://github.com/advisories/GHSA-m9f3-8c77-j6v5), [GHSA-2jjw-h2m9-gg6v](https://github.com/advisories/GHSA-2jjw-h2m9-gg6v).

{{</ details >}}

## All updates

{{< details title="Packages" closed="true" >}}

- **0ad** was updated to **0.28.0-65** ([@davidjharder](https://github.com/getsolus/packages/commit/b571f723ce25222abd2cf9435f89a684b967ca71)).
- **acpica-unix** was updated to **20261217-16** ([@EbonJaeger](https://github.com/getsolus/packages/commit/0759f2b49e55c1f6522f61e1ab124f17494d1975)).
- **aerion** was updated to **0.3.7-8** ([@Jaredy899](https://github.com/getsolus/packages/commit/f5b4226f67a61bd022a3abe56950ce12cb8a7131)).
- **asio** was updated to **1.40.0-6** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e37f317a4999d3c5954c2350d5fbc074828bf49c)).
- **bbswitch** was updated to **0.8-425** ([@HarveyDevel](https://github.com/getsolus/packages/commit/11ce9452ab8a828281767fdea16bb4a17229af04), [@HarveyDevel](https://github.com/getsolus/packages/commit/905961b21e3c8be20e4005842db71cc001bf242b), [@HarveyDevel](https://github.com/getsolus/packages/commit/c930ac9ece501b2a2d68ad9c6f441099ffa47d22)).
- **brave** was updated to **1.101.68-314** ([@HarveyDevel](https://github.com/getsolus/packages/commit/a3c735ccbf181bcd21ee266295031f6842ec27eb)).
- **broadcom-sta** was updated to **6.30.223.271-496** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c18f96f49588068ffeed8ec6829592d45dc230d7), [@HarveyDevel](https://github.com/getsolus/packages/commit/6ddaded01a615a666a21b1bbdee8f0f829be5fb1), [@HarveyDevel](https://github.com/getsolus/packages/commit/f83c3ea5e276181e632ded77a6fed58067516773)).
- **budgie-control-center** was updated to **2.1.3-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ff0a7c962a970dcd18727b3cb93662221753505f)).
- **cool-retro-term** was updated to **2.0.0.99-11** ([@davidjharder](https://github.com/getsolus/packages/commit/9d6701e0211684db6adb66cfb08280dc9ea2b35e)).
- **croc** was updated to **11.7.5-22** ([@davidjharder](https://github.com/getsolus/packages/commit/a2615360fa90989eb48126133e534e6e15bdbb82)).
- **cups** was updated to **2.4.21-47** ([@davidjharder](https://github.com/getsolus/packages/commit/0738fd79d6761ff1566251ec2fe181a574016f14)).
- **deno** was updated to **2.9.10-65** ([@HarveyDevel](https://github.com/getsolus/packages/commit/6f36352978042782095fa6cd6d550a0baa9a935f)).
- **devhelp** was updated to **43.0-37** ([@davidjharder](https://github.com/getsolus/packages/commit/019f80ad130ab04e75d4470665d9b52e3e99129a)).
- **digikam** was updated to **9.2.0-76** ([@EbonJaeger](https://github.com/getsolus/packages/commit/bb18ca84194c93f1963bdbba87390ab97eb06915)).
- **discord** was updated to **1.0.177-199** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f624895e4543dd0a5ece95ef6de7dd500a2a2211)).
- **easyeffects** was updated to **8.3.3-35** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4828c9a29383e2b44d8e6b3e9b37833ee24b68e4)).
- **emacs** was updated to **31.1-52** ([@clintre](https://github.com/getsolus/packages/commit/06d459930578b576e969810b1d1dd38542e311da)). Includes security fixes for [CVE-2026-155801](https://nvd.nist.gov/vuln/detail/CVE-2026-155801), [CVE-2026-155802](https://nvd.nist.gov/vuln/detail/CVE-2026-155802).
- **fast-float** was updated to **9.0.1-3** ([@EbonJaeger](https://github.com/getsolus/packages/commit/70df9ab08ef74a403c05c822fdde53fb8e463860)).
- **faugus-launcher** was updated to **2.7.0-28** ([@Jaredy899](https://github.com/getsolus/packages/commit/8ff1265232d977eea5c034823f5928fd10c605d0), [@malfisya](https://github.com/getsolus/packages/commit/323ef275fe74b9d0d11e7515be59b3f4914b796a)).
- **ffmpeg** was updated to **9.0.2-188** ([@HarveyDevel](https://github.com/getsolus/packages/commit/adad362ac11b59328580950ec7befbf101fac786)).
- **firefox** was updated to **162.0.2-441** ([@HarveyDevel](https://github.com/getsolus/packages/commit/658fe9359dd5686fedec06ef23f97462c84c2513)).
- **firefox-langpacks** was updated to **162.0.2-60** ([@HarveyDevel](https://github.com/getsolus/packages/commit/24f86807e94249d2e6e9000f8958e8fc254768cc)).
- **fish** was updated to **4.10.0-54** ([@HarveyDevel](https://github.com/getsolus/packages/commit/02999385fe6bb62503f8620ed344ac397488757b)).
- **focus-timer** was updated to **1.1.7-3** ([@malfisya](https://github.com/getsolus/packages/commit/dd3fb440f249cdaf1d7047376092fcb2480cad12)).
- **foot** was updated to **1.29.0-4** ([@EbonJaeger](https://github.com/getsolus/packages/commit/815a87dd1de450818499a57501997bcb8ed96f97)).
- **fsearch** was updated to **0.3.3-18** ([@sebo505](https://github.com/getsolus/packages/commit/50918abd96e6e9872e5214aa2d61a7c832ed86d2)).
- **gammaray** was updated to **3.5.0-28** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9134b4ab93a7e87548141ef4226bbdd4acdc0685)).
- **gcc-13** was updated to **13.5-2** ([@davidjharder](https://github.com/getsolus/packages/commit/69b6ee635b2e869fda040efa5f04486e597abd49)).
- **gedit** was updated to **51.1-67** ([@davidjharder](https://github.com/getsolus/packages/commit/f8b79b2d730b477fa483695fa9c7235d7d8560a2)).
- **git** was updated to **2.98.0-147** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c7483c99b62e47c7c42469741dd8323681a349ad)).
- **gmic** was updated to **4.0.7-68** ([@EbonJaeger](https://github.com/getsolus/packages/commit/68c7ef711d3f281271170b72e4ee1394a16870cf)).
- **gmmlib** was updated to **22.11.0-26** ([@EbonJaeger](https://github.com/getsolus/packages/commit/1ee82ab6b272a203a17151ea56b5a771ee1a7e4e)).
- **gnome-control-center** was updated to **51.2.1-200** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f09b429b1e19b515676208d319d33fe140a9587a)).
- **gnome-sushi** was updated to **51.3-27** ([@sebo505](https://github.com/getsolus/packages/commit/4fddd1f3bfd6b5f190d8a7af30f40adabad5e258)).
- **gnucash** was updated to **5.18-71** ([@malfisya](https://github.com/getsolus/packages/commit/b39e45dbe8c08476fa4df696827e406e67a447fb)).
- **gstreamer** was updated to **1.28.10-154** ([@EbonJaeger](https://github.com/getsolus/packages/commit/80d179feb53dc2ea39b79beb85ce4ebced2134fc)).
- **gum** was updated to **2.0.2-9** ([@davidjharder](https://github.com/getsolus/packages/commit/f503387d3dba9b9c43a9ad1227903e8a5cb4c488)).
- **gvfs** was updated to **1.62.0-121** ([@HarveyDevel](https://github.com/getsolus/packages/commit/0f2c6b84aa238adde92ce48918848c6800c75746)).
- **handbrake** was updated to **1.12.0-54** ([@malfisya](https://github.com/getsolus/packages/commit/d0433daf233cc63b28dc4a59c24ac95932d78450)).
- **just** was updated to **1.60.0-60** ([@EbonJaeger](https://github.com/getsolus/packages/commit/614a9859d93f4cdc2fb02de7d1fe3fc3133f6fb5)).
- **kdsoap** was updated to **2.3.0-5** ([@clintre](https://github.com/getsolus/packages/commit/f65f6769ec2f83c5ad00fe2d063af19ff140326f)).
- **kerberos** was updated to **1.22.5-26** ([@clintre](https://github.com/getsolus/packages/commit/da6e4e2885e96fee11d1a6621c6a9acb7be3abf6)). Includes security fixes for [CVE-2026-155441](https://nvd.nist.gov/vuln/detail/CVE-2026-155441).
- **kew** was updated to **4.4.5-14** ([@Jaredy899](https://github.com/getsolus/packages/commit/1c9892b69be753763a56a0a5a2c9c44aa71f2221)).
- **kio-extras** was updated to **26.08.3-169** ([@HarveyDevel](https://github.com/getsolus/packages/commit/783f76525a65b0edf7c4c54f19eef60c93762880)).
- **kstars** was updated to **3.8.6-38** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9883fb7a0cc443912a7aee367cc2a15dbeacb97e)).
- **lagrange** was updated to **2.0.6-39** ([@davidjharder](https://github.com/getsolus/packages/commit/6fe000616f71ae2c4f0aee1dd2654a2590eb6374)).
- **lenovo-legion-linux** was updated to **0.0.20-77** ([@HarveyDevel](https://github.com/getsolus/packages/commit/33728ef14de8ec7d42b09ebcc1fdc87a4be55697), [@HarveyDevel](https://github.com/getsolus/packages/commit/9e3cfa5d45b0a5c534111fa57d0450688d539b79), [@HarveyDevel](https://github.com/getsolus/packages/commit/b2af719eb8b11c2f99ec729a947cb65beddaf046)).
- **libart-lgpl** was updated to **2.3.21-4** ([@davidjharder](https://github.com/getsolus/packages/commit/97f84e574bc2ce4aa046449e5407a69be71095a1)).
- **libcbor** was updated to **0.15.2-10** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9334d2f5c1d5b1108fb8e41920122647ebcb52d5)). Includes security fixes for [GHSA-jjp4-73pq-ppx9](https://github.com/advisories/GHSA-jjp4-73pq-ppx9).
- **libcupsfilters** was updated to **2.1.2-11** ([@davidjharder](https://github.com/getsolus/packages/commit/aa39033e39c29fddaf66be1c95b00a7abd81fdff)). Includes security fixes for [CVE-2026-64611](https://nvd.nist.gov/vuln/detail/CVE-2026-64611), [CVE-2026-64612](https://nvd.nist.gov/vuln/detail/CVE-2026-64612), [CVE-2025-64503](https://nvd.nist.gov/vuln/detail/CVE-2025-64503).
- **libinput** was updated to **1.33.1-58** ([@malfisya](https://github.com/getsolus/packages/commit/d82001003b8e8df826f01fcabff2acaf6941bb1a)).
- **libliftoff** was updated to **0.5.0-3** ([@davidjharder](https://github.com/getsolus/packages/commit/e771c626fa50b40b8d7affd33fe311d5c02971a7)).
- **libmediainfo** was updated to **26.12-25** ([@EbonJaeger](https://github.com/getsolus/packages/commit/cf293beb539ea11eb61dac1da08d78ed1eabc1aa)).
- **libnvidia-container** was updated to **1.20.3-15** ([@clintre](https://github.com/getsolus/packages/commit/d7855851b9e967a597c8018540e06e290459eff3)).
- **libopenshot** was updated to **1.3.0-56** ([@EbonJaeger](https://github.com/getsolus/packages/commit/fe67b2cd6342cc7f040a577db01db0189c2beb43)).
- **libpwquality** was updated to **1.5.0-21** ([@EbonJaeger](https://github.com/getsolus/packages/commit/7b80194ec9a0c9d3db696dff595beea403fb7f10)).
- **libsodium** was updated to **1.0.22-12** ([@davidjharder](https://github.com/getsolus/packages/commit/3762ba2871414ad46947c7cbdfda4ef47eb6587c)).
- **libtatsu** was updated to **1.2.0-2** ([@EbonJaeger](https://github.com/getsolus/packages/commit/04e8db28100e534b7b77a2b68544e342a5393692)).
- **libuiohook** was updated to **1.2.2-3** ([@davidjharder](https://github.com/getsolus/packages/commit/ced15cc7ef9d0cd6a373b2b1e24e7f5784bbc1b2)).
- **libwebkit-gtk** was updated to **2.54.6-158** ([@HarveyDevel](https://github.com/getsolus/packages/commit/2b92711338f5ac1a9b690fedf5d624b93cf7288c)).
- **libzen** was updated to **0.4.42-12** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c53b625dcb037f07627c6aadb9f931607db9f98a)).
- **linux-current** was updated to **7.3.11-383** ([@HarveyDevel](https://github.com/getsolus/packages/commit/9fac003f58f961e5cc0b008e00b27bbfaa402146), [@HarveyDevel](https://github.com/getsolus/packages/commit/9368d60f13823ba299f1180c19c3b544aaaffd7d), [@HarveyDevel](https://github.com/getsolus/packages/commit/e9a7ff4327b90824f4b0f541d23ea18b2e5c0d59)).
- **linux-lts** was updated to **6.18.71-332** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f4bcbb47804ef53f903401519136f6ae094c58bb), [@HarveyDevel](https://github.com/getsolus/packages/commit/914bc783534b27c2aedb869e2d800b86406816e3), [@HarveyDevel](https://github.com/getsolus/packages/commit/860a0d342ecc8e511f502c68be20a9c57107a6ac)).
- **linux-tools** was updated to **7.3.11-164** ([@HarveyDevel](https://github.com/getsolus/packages/commit/8b3d8f3e672d333fbdd37570def9ab27ebc90984), [@HarveyDevel](https://github.com/getsolus/packages/commit/0a5ae819ba8e8c937272d052a6a34674e5565d60)).
- **lsp-plugins** was updated to **1.2.38-25** ([@EbonJaeger](https://github.com/getsolus/packages/commit/baddf992c0e9ba0281a0aecb100cf0253dacdae0)).
- **lsyncd** was updated to **2.3.1-6** ([@davidjharder](https://github.com/getsolus/packages/commit/5a64546929326c309f2616e3232fd1d3970c5501)).
- **luciole** was updated to **1.3.0-2** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9f40a1d2b86d48782cddaa63d3149d66b44fcc76)).
- **mailspring** was updated to **2.0.3-61** ([@clintre](https://github.com/getsolus/packages/commit/397f654c040a2c87fc0accc016864f32bc0aa163)).
- **mediainfo** was updated to **26.12-32** ([@EbonJaeger](https://github.com/getsolus/packages/commit/cb2823dec5f1805582742d032400dd07c3796337)).
- **mesalib** was updated to **26.3.3-318** ([@HarveyDevel](https://github.com/getsolus/packages/commit/d7b894f45f6b14005167ce498c42ff77b04b7771)).
- **meson** was updated to **1.13.0-74** ([@EbonJaeger](https://github.com/getsolus/packages/commit/311925121d02c1bfa059e3bf5282805828acaaab)).
- **mlt** was updated to **7.42.0-62** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2b6a8a274d70a651d853a790eefbdb42c0326cbe)).
- **mojave-gtk-theme** was updated to **2024.11.15-14** ([@davidjharder](https://github.com/getsolus/packages/commit/3b7197b540c2fcca78c84afab7800124db81e7b4)).
- **mpd** was updated to **0.24.9-112** ([@HarveyDevel](https://github.com/getsolus/packages/commit/690afa35c808f42124a0f9584ac5aa8cceccf768)).
- **nano** was updated to **9.4-220** ([@davidjharder](https://github.com/getsolus/packages/commit/cbce02ca65509cda8ccc481da0409a2577407869)).
- **nasm** was updated to **3.02-21** ([@davidjharder](https://github.com/getsolus/packages/commit/9ca4fa38f9b9f3fe1e69768c93be715a305551b8)).
- **ncurses** was updated to **6.6.20261219-49** ([@thanhv1](https://github.com/getsolus/packages/commit/23c081db0109d837c4ee5b82e2fe54e9797d086c)).
- **nghttp2** was updated to **1.72.0-22** ([@EbonJaeger](https://github.com/getsolus/packages/commit/65e4e77512c9ceb3001887ddfbdef3f3a1b59eb2)).
- **nghttp3** was updated to **1.20.0-9** ([@EbonJaeger](https://github.com/getsolus/packages/commit/75d8fbb261a5e2d98287e731a2d1e3f7903603d1)).
- **ngtcp2** was updated to **1.27.0-3** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2817655151f97677e233528bafb4e7acd653f772)).
- **nomacs** was updated to **3.22.5-26** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4f38ea52e94f81dd5653c7c0e301a430555e16a6)).
- **nvidia-470-glx-driver** was updated to **470.256.02-186** ([@HarveyDevel](https://github.com/getsolus/packages/commit/539edc8c5daef5f7ecae882908b2d61dfbe37a2b), [@HarveyDevel](https://github.com/getsolus/packages/commit/e8d051c02202aa451b98d9ccf41a3e9377808f5d), [@HarveyDevel](https://github.com/getsolus/packages/commit/cd253505c505900f5b01aad0ed466d7c9c2bd9e5)).
- **nvidia-580-glx-driver** was updated to **580.196.11-41** ([@HarveyDevel](https://github.com/getsolus/packages/commit/8b09b02a4f34617d4111569161712a1c9fe3d884), [@HarveyDevel](https://github.com/getsolus/packages/commit/18195651c99ea58e7e548ad03eddc2fb66c0123c), [@HarveyDevel](https://github.com/getsolus/packages/commit/f163a33d3cf5ee615cbe9f597e0e6e18a112f5c0)).
- **nvidia-container-toolkit** was updated to **1.20.3-8** ([@clintre](https://github.com/getsolus/packages/commit/9bfdc66f4f8f3c83ff68c0fcc2e1a8e6b8da5dd7)).
- **nvidia-open** was updated to **620.85.02-78** ([@HarveyDevel](https://github.com/getsolus/packages/commit/8003b9f1dd719c225f442823e163696647179ed9), [@HarveyDevel](https://github.com/getsolus/packages/commit/aa3538ce97a873c8ebbbba7dbe07a2fa51686e75), [@HarveyDevel](https://github.com/getsolus/packages/commit/047e462bc6eb237c3e13cad5a7103304eccf0ed2)).
- **nvtop** was updated to **4.0.0-11** ([@Jaredy899](https://github.com/getsolus/packages/commit/b5d9db307b44e4a5677f69a3dd79a58a20e9da29)).
- **onefetch** was updated to **3.5.0-23** ([@davidjharder](https://github.com/getsolus/packages/commit/5158796c65250a57c733f2687165083eeeb9d5d2)).
- **open-vm-tools** was updated to **13.1.10-398** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c65462d015f6abc236b1413b3b1685e53133e01e), [@HarveyDevel](https://github.com/getsolus/packages/commit/af43edb772cb8a3c464b6ca498b73adadb841303), [@HarveyDevel](https://github.com/getsolus/packages/commit/cf97ba658dfb0040cccef64a069ca1205bf4757c)).
- **openconnect** was updated to **9.21-15** ([@clintre](https://github.com/getsolus/packages/commit/f225ad98f8874bca8c89a21ce112fd58dbc5fbfc)).
- **opencv** was updated to **5.1.0-55** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2463c1f4dbda9441cff7471d09c79c1dec325223)).
- **openimageio** was updated to **3.2.3.0-63** ([@EbonJaeger](https://github.com/getsolus/packages/commit/efe070a288fbafaa0c1884ed03ce1f952b553d5e)).
- **openrazer** was updated to **3.12.5-423** ([@HarveyDevel](https://github.com/getsolus/packages/commit/57339c231dbf8ad55a7b84112c66bc3456613d01), [@HarveyDevel](https://github.com/getsolus/packages/commit/dcf84680916fde1132673273f3aa98a7b872bbb1), [@HarveyDevel](https://github.com/getsolus/packages/commit/9a708f66f42c9dacdbda25f01f840b36548e3c35)).
- **openssh** was updated to **10.6_p2-71** ([@davidjharder](https://github.com/getsolus/packages/commit/674bafd93da0d684ded2bb19cb2c63540acddfda)).
- **opentofu** was updated to **1.13.13-31** ([@davidjharder](https://github.com/getsolus/packages/commit/a3965cec864e8110d68cd3aed2520c89a26ebabb)).
- **opera-stable** was updated to **142.0.6098.63-426** ([@HarveyDevel](https://github.com/getsolus/packages/commit/db0c23e318674c2f01b7f13be78729e853bbda40)).
- **orage** was updated to **4.20.4-2** ([@Bartmargos](https://github.com/getsolus/packages/commit/ea548d7334c797327b4b9c4c8dddc9e52196ade2)).
- **pencil** was updated to **4.1.0-10** ([@clintre](https://github.com/getsolus/packages/commit/6ea70ba50b6f89b874a4b44a8b8d8034b8fd4187)).
- **perl-net-ssleay** was updated to **2.00-20** ([@clintre](https://github.com/getsolus/packages/commit/5fbe82871a87ed7a56b2702cc9feae2c9a426d09)). Includes security fixes for [CVE-2026-92292](https://nvd.nist.gov/vuln/detail/CVE-2026-92292).
- **python-hyperframe** was updated to **6.2.1-3** ([@malfisya](https://github.com/getsolus/packages/commit/860d533ce43a7513b62d0aff3c87c7e58a54acc5)).
- **python-pysmbc** was updated to **1.0.25.1-46** ([@HarveyDevel](https://github.com/getsolus/packages/commit/0e1259bccfb113bcc2393274c3f737c3239c4b61)).
- **python-setuptools-scm** was updated to **10.3.4-28** ([@malfisya](https://github.com/getsolus/packages/commit/fe832c08a3bed05305c835664a33048deacb69c2)).
- **python-vcs-versioning** was updated to **2.6.0-2** ([@malfisya](https://github.com/getsolus/packages/commit/3be932e8350d0f83f0ff4fff57e2452098e8d282)).
- **qemu** was updated to **11.2.0-90** ([@EbonJaeger](https://github.com/getsolus/packages/commit/bccf75cda69a9cbc32eb455dd80f3f08535159ef)).
- **qgis** was updated to **4.4.1-142** ([@clintre](https://github.com/getsolus/packages/commit/64ff76ff57f053073bbe05a96af3931843fab03e)).
- **qpdf** was updated to **12.4.4-31** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ff0529fb5f5ecb2d6376708a6cd99e341dcd414b)). Includes security fixes for [GHSA-3v42-h8mj-8q3h](https://github.com/advisories/GHSA-3v42-h8mj-8q3h), [GHSA-47qh-g4mq-h42h](https://github.com/advisories/GHSA-47qh-g4mq-h42h), [GHSA-5fxp-mr4w-mq79](https://github.com/advisories/GHSA-5fxp-mr4w-mq79), [GHSA-3pf6-p758-8f9x](https://github.com/advisories/GHSA-3pf6-p758-8f9x), [GHSA-rqp2-c7cw-rpm7](https://github.com/advisories/GHSA-rqp2-c7cw-rpm7), [GHSA-qm2v-vcc2-w352](https://github.com/advisories/GHSA-qm2v-vcc2-w352), [GHSA-m6gh-7c39-8qc3](https://github.com/advisories/GHSA-m6gh-7c39-8qc3), [GHSA-944v-4qhg-2g4m](https://github.com/advisories/GHSA-944v-4qhg-2g4m), [GHSA-xp7q-h22f-3xq8](https://github.com/advisories/GHSA-xp7q-h22f-3xq8).
- **qt-creator** was updated to **21.0.1-85** ([@clintre](https://github.com/getsolus/packages/commit/7b5dbe5f1fe3c697e989bc20b9e8cb8ad890ceda)).
- **qt6-canvaspainter** was updated to **6.12.1-1** ([@clintre](https://github.com/getsolus/packages/commit/828facf81d795864664ff8b64d3c94b1a58b8167)).
- **qt6-webengine** was updated to **6.140.1-105** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c0a90a6513c312439e1363edab89aef1fc890197)).
- **qtractor** was updated to **1.7.1-57** ([@malfisya](https://github.com/getsolus/packages/commit/d23d2124c70e9e81db89f0f66f3a804d22923883)).
- **rhythmbox** was updated to **3.5.1-73** ([@HarveyDevel](https://github.com/getsolus/packages/commit/97d9326d799ad0c3405e9971068a0437026b640a)).
- **rtl8852bu** was updated to **1.19.3-117** ([@HarveyDevel](https://github.com/getsolus/packages/commit/4f1eec76788d244b6fc8b49769ed964869885114), [@HarveyDevel](https://github.com/getsolus/packages/commit/37abdb66681060a4ccdeb2fdd4b27a28ee901c69), [@HarveyDevel](https://github.com/getsolus/packages/commit/a175e0d75a979de8adccdcf218ffc8f7d5ad974b)).
- **samba** was updated to **4.23.15-119** ([@HarveyDevel](https://github.com/getsolus/packages/commit/fad937a7b9ec2b7a9b4bd51c312fa3f23921a0dd)). Includes security fixes for [CVE-2026-142149](https://nvd.nist.gov/vuln/detail/CVE-2026-142149), [CVE-2026-135113](https://nvd.nist.gov/vuln/detail/CVE-2026-135113), [CVE-2026-142146](https://nvd.nist.gov/vuln/detail/CVE-2026-142146), [CVE-2026-125636](https://nvd.nist.gov/vuln/detail/CVE-2026-125636), [CVE-2026-120375](https://nvd.nist.gov/vuln/detail/CVE-2026-120375), [CVE-2026-135112](https://nvd.nist.gov/vuln/detail/CVE-2026-135112), [CVE-2026-125632](https://nvd.nist.gov/vuln/detail/CVE-2026-125632), [CVE-2026-142145](https://nvd.nist.gov/vuln/detail/CVE-2026-142145), [CVE-2026-154252](https://nvd.nist.gov/vuln/detail/CVE-2026-154252), [CVE-2026-135115](https://nvd.nist.gov/vuln/detail/CVE-2026-135115), [CVE-2026-154253](https://nvd.nist.gov/vuln/detail/CVE-2026-154253), [CVE-2026-142147](https://nvd.nist.gov/vuln/detail/CVE-2026-142147), [CVE-2026-154254](https://nvd.nist.gov/vuln/detail/CVE-2026-154254), [CVE-2026-142144](https://nvd.nist.gov/vuln/detail/CVE-2026-142144), [CVE-2026-151236](https://nvd.nist.gov/vuln/detail/CVE-2026-151236).
- **satty** was updated to **0.23.1-4** ([@EbonJaeger](https://github.com/getsolus/packages/commit/91c762a822a93c3d4e8a6ea781838e370461cc04)).
- **sccache** was updated to **0.22.0-15** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3f00e58bebdc628e1849255451def276333291a2)).
- **scrcpy** was updated to **5.2-43** ([@sebo505](https://github.com/getsolus/packages/commit/a4d919152f4de454e7d933cb280546843ee65b70)).
- **screen** was updated to **5.0.4-26** ([@davidjharder](https://github.com/getsolus/packages/commit/31ac8c2235f771ef51d3a6c3a8ebd6e82a35bebc)).
- **scx-scheds** was updated to **1.1.5-10** ([@clintre](https://github.com/getsolus/packages/commit/0859ef3d12f199b7685ac7b1f5de098ceacf2e6c)).
- **serd** was updated to **0.32.10-9** ([@davidjharder](https://github.com/getsolus/packages/commit/9c92a6dcab56fb561753229c3cac33c08cd504f1)).
- **solseek** was updated to **1.6.5-61** ([@clintre](https://github.com/getsolus/packages/commit/ac98e7c51303020bd8613b1e41d0923b73486eb7)).
- **splix** was updated to **2.0.1-9** ([@davidjharder](https://github.com/getsolus/packages/commit/3e9ca91e1a71418f4a12f5cc54a53d55e871630a)).
- **starship** was updated to **1.28.1-33** ([@EbonJaeger](https://github.com/getsolus/packages/commit/d827600cbb93de9054923cbd272d4acdca11f2ae)). Includes security fixes for [GHSA-2jjw-h2m9-gg6v](https://github.com/advisories/GHSA-2jjw-h2m9-gg6v), [GHSA-m9f3-8c77-j6v5](https://github.com/advisories/GHSA-m9f3-8c77-j6v5).
- **systemd** was updated to **262.3-196** ([@EbonJaeger](https://github.com/getsolus/packages/commit/cb4b0adc9b0d9672fe0a0fc0df4fee72f481fddb)).
- **tabularis** was updated to **0.38.0-21** ([@clintre](https://github.com/getsolus/packages/commit/f0b6e462c1dec4de847d79da8362510690923e61)).
- **teckit** was updated to **2.5.13-3** ([@clintre](https://github.com/getsolus/packages/commit/8a06d5357229715a5a81c7f960283f6ddf546f55)).
- **tesseract** was updated to **5.5.6-24** ([@EbonJaeger](https://github.com/getsolus/packages/commit/841716d48a6876d1ffc7f9c4f72feea2b9a7e2de)).
- **usdx** was updated to **2026.12.1-32** ([@malfisya](https://github.com/getsolus/packages/commit/5117fb210a620adbbc341fc474e08e5c52061ce1)).
- **uv** was updated to **0.14.0-26** ([@palto42](https://github.com/getsolus/packages/commit/ec67c42727d09841c8e4ddb6a388a18a42191f45)).
- **v4l2loopback** was updated to **0.15.4-388** ([@HarveyDevel](https://github.com/getsolus/packages/commit/1f2d7555f3aeb30d9eec7682a9f925d3bba27c7c), [@HarveyDevel](https://github.com/getsolus/packages/commit/f37a249ba7995a74745563705d2daa12a232f9ed), [@HarveyDevel](https://github.com/getsolus/packages/commit/b57c8c4a9b97a00954ff0f628eb4201fc3e3cdd7)).
- **vhba-module** was updated to **20260313-346** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ac1f92c41b892ea29f2cbb1508e34b9e1a20e729), [@HarveyDevel](https://github.com/getsolus/packages/commit/0a73797d4c0f0d71126cca4531724790463d4a69), [@HarveyDevel](https://github.com/getsolus/packages/commit/0ed09cd4c59836bea199b5b43ce136f20c05e521)).
- **virtualbox** was updated to **7.2.24-433** ([@HarveyDevel](https://github.com/getsolus/packages/commit/4713958aa16f47f91aa5900257bd810eeadf0eb2), [@HarveyDevel](https://github.com/getsolus/packages/commit/ed7322167cbeeacd3ebd71be5a2936fa60376310), [@HarveyDevel](https://github.com/getsolus/packages/commit/ef2d2975d085d87f055502f8db9f5cb44b9e85f7)).
- **vlc** was updated to **3.0.24-209** ([@HarveyDevel](https://github.com/getsolus/packages/commit/7caac949a750c109a2e7044e1b60ed5d855f7705)).
- **vscode** was updated to **1.151.1-281** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ec31b6ba84d679d1855f2894bb17fd96cc423c43)).
- **xdelta3** was updated to **3.3.0-6** ([@clintre](https://github.com/getsolus/packages/commit/87d020ab65725f14d044a225ea2182404118448c)).
- **xone** was updated to **0.5.8-158** ([@HarveyDevel](https://github.com/getsolus/packages/commit/3c2c4cc726d8c799912eb4f1122f74c38dc521ff), [@HarveyDevel](https://github.com/getsolus/packages/commit/d5c2a9456a46fb304df8577d9a98a8975bcc6305), [@HarveyDevel](https://github.com/getsolus/packages/commit/e58cc5f087b1f35a1fa11fe625aa75a0b43ba3d9)).
- **xprop** was updated to **1.2.8-12** ([@davidjharder](https://github.com/getsolus/packages/commit/60614498acaf56e3c65d2dffc5e35c73efc9dec5)).
- **xvidcore** was updated to **1.3.7-6** ([@davidjharder](https://github.com/getsolus/packages/commit/1715b9b6def0305b18b91658906944298fe4f60a)).
- **yquake2** was updated to **8.80-29** ([@malfisya](https://github.com/getsolus/packages/commit/d1cdd2572f70fbe9819767de867fa01efbd7de4a)).
- **zellij** was updated to **0.46.2-26** ([@EbonJaeger](https://github.com/getsolus/packages/commit/445373d1504dc8d1df9dc6409ad0f831c11ce5e2)).
- **zenergy** was updated to **1.0.3-77** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b615f6c34354890905a17eea6739c2410c9bf9fc), [@HarveyDevel](https://github.com/getsolus/packages/commit/06b87964f7200920854de5423382d2bce02a2584), [@HarveyDevel](https://github.com/getsolus/packages/commit/80cd5750a2fb6c43752d14821285d6706bd5575e)).
- **zsh** was updated to **5.9.3-39** ([@thanhv1](https://github.com/getsolus/packages/commit/56f9c60b7ba8866a10c8e9a53524377f46d17af4)).
- **zziplib** was updated to **0.13.81-9** ([@clintre](https://github.com/getsolus/packages/commit/4ca786c9d64e9705a6872a286c5cb9879e43e1fc)).

{{</ details >}}

## Closing

Come to our forum to discuss this week's updates. The link is in the navigation bar at the top of the site.

For the list of currently known issues, see the [dedicated thread](https://discuss.getsol.us/d/12616-known-issues-49) for it. If you begin experiencing a bug, please look for an issue on [our issue tracker](https://github.com/getsolus/packages/issues), and open a new one if one does not exist.

That’s all for this week, folks! We'll be here same time, same place next week for another roundup of the news!

{{< correction date="25 Dec 2026" >}}
  A warning has been added for users of EasyEffects who update and encounter broken effects.
{{</ correction >}}
