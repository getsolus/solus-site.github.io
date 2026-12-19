---
authors:
- image: https://avatars.githubusercontent.com/u/5157277?v=4
  link: https://github.com/EbonJaeger
  name: Evan Maddock
tags:
- sync
- kernel
- kde-frameworks
- dux-desktop
- noctalia
- security
date: '2026-12-18'
title: 'Week 51, 2026 Updates'
url: '/:year/:month/week-51-2026-updates'
---

Heya folks! It's sync day, and that means it's time for the weekly Solus roundup!

Since next Friday happens to be Christmas day, the Friday after that is New Years Day, and most of the team will have limited availability for the next two weeks, our informal sync schedule is going to be a little different. We are currently planning on doing Wednesday syncs while most of us take some time off and relax for the year's end.

## Highlights

### Kernels

Our kernel packages have been updated this week. The stable kernel is now at version [7.3.9](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.9), and the LTS kernel is now at version [6.18.68](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.18.68).

### KDE Frameworks

KDE Frameworks has been updated to version 6.33.0. This is a part of a series of monthly release to make improvements available to developers in a predictable manner. Check out the release announcement [here](https://kde.org/announcements/frameworks/6/6.33.0/).

### Dux Desktop

The Dux suite of packages has been updated to 2.2.0. This release features numerous new features, designs, and bug fixes across the shell and apps. Two new apps, Dux Edit and Dux Icons, also get their first release. With this release, we now also have a package for Dux Greeter, a `greetd` frontend that syncs with your Dux appearance settings. The full suite of Dux applications is now in the Solus repository.

With this version, Dux also uses its new fork of QuickShell. The fork brings a bunch of performance improvements over the original project.

Check out the full release blog [here](https://duxlabs.dev/blog/v2-2-release). We also have a new Help Center page [here](https://help.getsol.us/docs/user/software/desktops/dux-desktop/) for Dux packages.

### Noctalia

The new file manager from the Noctalia team, [Luciole](https://noctalia.dev/luciole), is now in the Solus repository. This is a stand-alone file manager that matches your Noctalia look-and-feel. Also now in the repository is [Umbirel](https://noctalia.dev/umbriel), a Wayland compositor and window manager from the Noctalia team. Umbriel features multiple layouts: scrolling, dwindle, master, and stacking.

We also have a new Help Center page [here](https://help.getsol.us/docs/user/software/desktops/noctalia) for Noctalia packages.

### Mailspring

Mailspring has been updated to 2.0.2. Version 2.0 brings major updates to calendar and contacts, views, and optional local AI. The UI/UX has also been modernized to bring a cleaner appearance. Check out the full details [here](https://www.getmailspring.com/mailspring-2.0).

### Netcat

We have moved Netcat from the GNU variant that has not been updated since 2004 to the supported OpenBSD variant, which supports modern protocols like TLS and IPv6. There are some minor differences, so be sure to check the man page once updated.

## Security updates

As usual, there are a bunch of security updates this week. Make sure you install all available updates for the latest vulnerability fixes.

{{< details title="Packages" closed="true" >}}

- **emacs** was updated to **31.1-51** ([@davidjharder](https://github.com/getsolus/packages/commit/fa325a5cd83b3d225a19d0d64ab0dd53a7c2b571)). Includes security fixes for [CVE-2026-149590](https://nvd.nist.gov/vuln/detail/CVE-2026-149590).
- **flex** was updated to **2.7.19-17** ([@davidjharder](https://github.com/getsolus/packages/commit/1004a7f6b506e5df44fe6fa3f91231502ffa0fb1)). Includes security fixes for [CVE-2019-6293](https://nvd.nist.gov/vuln/detail/CVE-2019-6293).
- **fontforge** was updated to **20251009-27** ([@joebonrichie](https://github.com/getsolus/packages/commit/5cf2638d75c08a5fc60ae09d1004e22af6dd7d6a)). Includes security fixes for [CVE-2025-15279](https://nvd.nist.gov/vuln/detail/CVE-2025-15279).
- **github-cli** was updated to **2.108.0-109** ([@EbonJaeger](https://github.com/getsolus/packages/commit/74211f9468e38cf6645d99ef28a0745d674106cc)). Includes security fixes for [GHSA-pm92-hqc9-6v6p](https://github.com/advisories/GHSA-pm92-hqc9-6v6p), [GHSA-jxhj-jfw3-9f2v](https://github.com/advisories/GHSA-jxhj-jfw3-9f2v).
- **imagemagick** was updated to **7.1.2.38-237** ([@Jaredy899](https://github.com/getsolus/packages/commit/f164329eb7040adc6873c86eb825c010158f527b)). Includes security fixes for [GHSA-97qw-mhgq-mqm5](https://github.com/advisories/GHSA-97qw-mhgq-mqm5), [GHSA-fx3c-vcf5-3fxf](https://github.com/advisories/GHSA-fx3c-vcf5-3fxf), [GHSA-f3cg-97v8-wfg8](https://github.com/advisories/GHSA-f3cg-97v8-wfg8), [GHSA-46x2-79cw-652w](https://github.com/advisories/GHSA-46x2-79cw-652w), [GHSA-7r3f-5pgr-4jvh](https://github.com/advisories/GHSA-7r3f-5pgr-4jvh), [GHSA-9m33-v4q4-4q69](https://github.com/advisories/GHSA-9m33-v4q4-4q69), [GHSA-fcp7-h6cg-gm9g](https://github.com/advisories/GHSA-fcp7-h6cg-gm9g), [GHSA-974f-3pp8-c4vr](https://github.com/advisories/GHSA-974f-3pp8-c4vr), [GHSA-x4xh-p2vh-mrg3](https://github.com/advisories/GHSA-x4xh-p2vh-mrg3), [GHSA-2cx6-mprq-r5j6](https://github.com/advisories/GHSA-2cx6-mprq-r5j6), [GHSA-rrg6-6h8x-q83f](https://github.com/advisories/GHSA-rrg6-6h8x-q83f), [GHSA-2gxp-3jh9-jx92](https://github.com/advisories/GHSA-2gxp-3jh9-jx92), [GHSA-94qf-gw9c-hgpg](https://github.com/advisories/GHSA-94qf-gw9c-hgpg), [GHSA-7895-9fv7-766p](https://github.com/advisories/GHSA-7895-9fv7-766p).
- **kerberos** was updated to **1.22.4-25** ([@clintre](https://github.com/getsolus/packages/commit/165282d98d3f22e130bced1fb37aea6b49fb1d74), [@clintre](https://github.com/getsolus/packages/commit/9146ee24a26a28ed95847f3328baaaebac95ae7a)). Includes security fixes for [CVE-2026-144713](https://nvd.nist.gov/vuln/detail/CVE-2026-144713), [CVE-2026-131918](https://nvd.nist.gov/vuln/detail/CVE-2026-131918), [CVE-2026-40356](https://nvd.nist.gov/vuln/detail/CVE-2026-40356), [CVE-2026-137717](https://nvd.nist.gov/vuln/detail/CVE-2026-137717), [CVE-2026-112315](https://nvd.nist.gov/vuln/detail/CVE-2026-112315), [CVE-2026-144716](https://nvd.nist.gov/vuln/detail/CVE-2026-144716), [CVE-2026-138338](https://nvd.nist.gov/vuln/detail/CVE-2026-138338), [CVE-2026-118380](https://nvd.nist.gov/vuln/detail/CVE-2026-118380), [CVE-2026-107884](https://nvd.nist.gov/vuln/detail/CVE-2026-107884), [CVE-2026-112318](https://nvd.nist.gov/vuln/detail/CVE-2026-112318), [CVE-2026-112316](https://nvd.nist.gov/vuln/detail/CVE-2026-112316), [CVE-2026-112314](https://nvd.nist.gov/vuln/detail/CVE-2026-112314), [CVE-2026-112320](https://nvd.nist.gov/vuln/detail/CVE-2026-112320), [CVE-2026-112317](https://nvd.nist.gov/vuln/detail/CVE-2026-112317), [CVE-2026-112323](https://nvd.nist.gov/vuln/detail/CVE-2026-112323), [CVE-2026-119079](https://nvd.nist.gov/vuln/detail/CVE-2026-119079), [CVE-2026-71199](https://nvd.nist.gov/vuln/detail/CVE-2026-71199), [CVE-2026-112319](https://nvd.nist.gov/vuln/detail/CVE-2026-112319), [CVE-2026-111423](https://nvd.nist.gov/vuln/detail/CVE-2026-111423), [CVE-2026-144714](https://nvd.nist.gov/vuln/detail/CVE-2026-144714), [CVE-2026-40355](https://nvd.nist.gov/vuln/detail/CVE-2026-40355), [CVE-2026-112321](https://nvd.nist.gov/vuln/detail/CVE-2026-112321), [CVE-2026-107708](https://nvd.nist.gov/vuln/detail/CVE-2026-107708), [CVE-2026-107364](https://nvd.nist.gov/vuln/detail/CVE-2026-107364), [CVE-2026-112322](https://nvd.nist.gov/vuln/detail/CVE-2026-112322), [CVE-2026-71200](https://nvd.nist.gov/vuln/detail/CVE-2026-71200), [CVE-2026-107778](https://nvd.nist.gov/vuln/detail/CVE-2026-107778).
- **libgit2** was updated to **1.9.8-43** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ee04f4a6fbc592f061a94aaa0663150ef115d205)). Includes security fixes for [GHSA-crh9-r6x9-3h4c](https://github.com/advisories/GHSA-crh9-r6x9-3h4c), [GHSA-45q8-xj86-49x5](https://github.com/advisories/GHSA-45q8-xj86-49x5), [GHSA-w8x5-64wh-978m](https://github.com/advisories/GHSA-w8x5-64wh-978m), [GHSA-7jgv-6j49-7xhr](https://github.com/advisories/GHSA-7jgv-6j49-7xhr), [GHSA-7pgc-27cg-m868](https://github.com/advisories/GHSA-7pgc-27cg-m868), [GHSA-wx5v-vg48-m2x3](https://github.com/advisories/GHSA-wx5v-vg48-m2x3), [GHSA-7h23-68g7-c2v6](https://github.com/advisories/GHSA-7h23-68g7-c2v6), [GHSA-cf8m-p6xf-7c8v](https://github.com/advisories/GHSA-cf8m-p6xf-7c8v), [GHSA-5qqv-mgjh-3qc7](https://github.com/advisories/GHSA-5qqv-mgjh-3qc7), [GHSA-983m-x2hp-5mfj](https://github.com/advisories/GHSA-983m-x2hp-5mfj), [GHSA-938v-4265-7754](https://github.com/advisories/GHSA-938v-4265-7754), [GHSA-mg45-xxh9-48x3](https://github.com/advisories/GHSA-mg45-xxh9-48x3), [GHSA-fhx3-hc36-hr6m](https://github.com/advisories/GHSA-fhx3-hc36-hr6m), [GHSA-vvqg-227f-7j3w](https://github.com/advisories/GHSA-vvqg-227f-7j3w), [GHSA-3cr3-9gx4-948m](https://github.com/advisories/GHSA-3cr3-9gx4-948m), [GHSA-2g7x-qmw2-g6cg](https://github.com/advisories/GHSA-2g7x-qmw2-g6cg), [GHSA-9v9r-jc77-4qjm](https://github.com/advisories/GHSA-9v9r-jc77-4qjm), [GHSA-6vm9-x3m6-rcc4](https://github.com/advisories/GHSA-6vm9-x3m6-rcc4), [GHSA-cwpg-43gc-2778](https://github.com/advisories/GHSA-cwpg-43gc-2778), [GHSA-9346-3g96-rxw8](https://github.com/advisories/GHSA-9346-3g96-rxw8), [GHSA-v33w-7x44-624p](https://github.com/advisories/GHSA-v33w-7x44-624p), [GHSA-j8hq-x7pm-v8fm](https://github.com/advisories/GHSA-j8hq-x7pm-v8fm), [GHSA-gm46-mpxf-7mwp](https://github.com/advisories/GHSA-gm46-mpxf-7mwp), [GHSA-cfj8-gwwr-ghw4](https://github.com/advisories/GHSA-cfj8-gwwr-ghw4).
- **libwebkit-gtk** was updated to **2.54.5-157** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b9f4a9105e53022b82b14e49618a22c9143cad54)). Includes security fixes for [WSA-2026-0008](https://webkitgtk.org/security/WSA-2026-0008.html).
- **pcre2** was updated to **10.50-19** ([@EbonJaeger](https://github.com/getsolus/packages/commit/6e30afad48b55b38f217d258dcae89d32d4491eb)). Includes security fixes for [GHSA-vr8p-cpfq-gccg](https://github.com/advisories/GHSA-vr8p-cpfq-gccg), [GHSA-xp6h-2mfg-88g9](https://github.com/advisories/GHSA-xp6h-2mfg-88g9), [GHSA-q7wc-m69v-h7mm](https://github.com/advisories/GHSA-q7wc-m69v-h7mm), [GHSA-x6q9-rrjj-fq64](https://github.com/advisories/GHSA-x6q9-rrjj-fq64), [GHSA-q9x7-hgmq-fm6m](https://github.com/advisories/GHSA-q9x7-hgmq-fm6m), [GHSA-x6g7-56qr-5xwv](https://github.com/advisories/GHSA-x6g7-56qr-5xwv), [GHSA-pf7j-2p4h-chjw](https://github.com/advisories/GHSA-pf7j-2p4h-chjw), [GHSA-9j6p-q2hq-x8g6](https://github.com/advisories/GHSA-9j6p-q2hq-x8g6), [GHSA-v3wh-xwxv-7vgr](https://github.com/advisories/GHSA-v3wh-xwxv-7vgr), [GHSA-mpcf-fc95-ww6h](https://github.com/advisories/GHSA-mpcf-fc95-ww6h), [GHSA-33wj-pvmj-x8j8](https://github.com/advisories/GHSA-33wj-pvmj-x8j8), [GHSA-46fg-xrp3-pq67](https://github.com/advisories/GHSA-46fg-xrp3-pq67).
- **perl-clone** was updated to **0.53-5** ([@clintre](https://github.com/getsolus/packages/commit/6e325e0b562e0f3b52b8a91751733cb5bc96689e)). Includes security fixes for [CVE-2026-151079](https://nvd.nist.gov/vuln/detail/CVE-2026-151079), [CVE-2026-151078](https://nvd.nist.gov/vuln/detail/CVE-2026-151078), [CVE-2026-151077](https://nvd.nist.gov/vuln/detail/CVE-2026-151077).
- **perl-template** was updated to **3.107-8** ([@clintre](https://github.com/getsolus/packages/commit/07d381e1af6513499ccdf8c1eed8368779bd59bf)). Includes security fixes for [CVE-2026-155043](https://nvd.nist.gov/vuln/detail/CVE-2026-155043), [CVE-2026-155041](https://nvd.nist.gov/vuln/detail/CVE-2026-155041), [CVE-2026-155039](https://nvd.nist.gov/vuln/detail/CVE-2026-155039), [CVE-2026-155035](https://nvd.nist.gov/vuln/detail/CVE-2026-155035), [CVE-2026-155045](https://nvd.nist.gov/vuln/detail/CVE-2026-155045), [CVE-2026-155034](https://nvd.nist.gov/vuln/detail/CVE-2026-155034), [CVE-2026-155036](https://nvd.nist.gov/vuln/detail/CVE-2026-155036), [CVE-2026-155046](https://nvd.nist.gov/vuln/detail/CVE-2026-155046), [CVE-2026-155040](https://nvd.nist.gov/vuln/detail/CVE-2026-155040), [CVE-2026-155037](https://nvd.nist.gov/vuln/detail/CVE-2026-155037), [CVE-2026-155044](https://nvd.nist.gov/vuln/detail/CVE-2026-155044), [CVE-2026-155042](https://nvd.nist.gov/vuln/detail/CVE-2026-155042).
- **perl-timedate** was updated to **2.37-14** ([@clintre](https://github.com/getsolus/packages/commit/3fc2598582d06cb1c95a76b96ceaf840f7236c3d)). Includes security fixes for [GHSA-g2g8-x385-9cv3](https://github.com/advisories/GHSA-g2g8-x385-9cv3), [GHSA-7m4f-44h5-c839](https://github.com/advisories/GHSA-7m4f-44h5-c839).
- **php** was updated to **8.5.14-122** ([@davidjharder](https://github.com/getsolus/packages/commit/d7becbcaa8caa161045ea566772f1ab77681001e)). Includes security fixes for [CVE-2026-151113](https://nvd.nist.gov/vuln/detail/CVE-2026-151113), [CVE-2026-150630](https://nvd.nist.gov/vuln/detail/CVE-2026-150630).
- **polkit** was updated to **128-37** ([@clintre](https://github.com/getsolus/packages/commit/c1b9e78094f308325cf7eb60e35f0b139b414a02)). Includes security fixes for [CVE-2026-85498](https://nvd.nist.gov/vuln/detail/CVE-2026-85498), [CVE-2026-4897](https://nvd.nist.gov/vuln/detail/CVE-2026-4897).
- **runc** was updated to **1.6.1-47** ([@Jaredy899](https://github.com/getsolus/packages/commit/dd6b1d87da42817aa5af719ae40244e5ee5a3b74)). Includes security fixes for [CVE-2026-151720](https://nvd.nist.gov/vuln/detail/CVE-2026-151720).
- **samba** was updated to **4.23.14-118** ([@clintre](https://github.com/getsolus/packages/commit/efa419e0248e0d4e6522779e550e3560285427e2), [@HarveyDevel](https://github.com/getsolus/packages/commit/a694f87fd42e919e4b198f35117de12a8e96417d)). Includes security fixes for [CVE-2026-125635](https://nvd.nist.gov/vuln/detail/CVE-2026-125635), [CVE-2026-125627](https://nvd.nist.gov/vuln/detail/CVE-2026-125627), [CVE-2026-126983](https://nvd.nist.gov/vuln/detail/CVE-2026-126983), [CVE-2026-110538](https://nvd.nist.gov/vuln/detail/CVE-2026-110538), [CVE-2026-120972](https://nvd.nist.gov/vuln/detail/CVE-2026-120972), [CVE-2026-120377](https://nvd.nist.gov/vuln/detail/CVE-2026-120377), [CVE-2026-135111](https://nvd.nist.gov/vuln/detail/CVE-2026-135111), [CVE-2026-125628](https://nvd.nist.gov/vuln/detail/CVE-2026-125628), [CVE-2026-120378](https://nvd.nist.gov/vuln/detail/CVE-2026-120378).
- **shadow** was updated to **4.20.5-44** ([@EbonJaeger](https://github.com/getsolus/packages/commit/806303ce620a3c7f0fb7069de4c0122e73c4117d)). Includes security fixes for [CVE-2026-150246](https://nvd.nist.gov/vuln/detail/CVE-2026-150246).
- **tabularis** was updated to **0.37.0-20** ([@clintre](https://github.com/getsolus/packages/commit/f6819d531108b13504eb18eb047be457590d3840)). Includes security fixes for [GHSA-jf5c-fgwg-wchf](https://github.com/advisories/GHSA-jf5c-fgwg-wchf), [GHSA-37rx-q63x-rqcv](https://github.com/advisories/GHSA-37rx-q63x-rqcv).
- **talloc** was updated to **2.6.0-20** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ca1a5a1e32dfec2e221ba4224ded7540364473b4)). Includes security fixes for [CVE-2026-151236](https://nvd.nist.gov/vuln/detail/CVE-2026-151236).
- **transmission** was updated to **4.1.5-33** ([@Staudey](https://github.com/getsolus/packages/commit/cddf30701adc279f022bebcc699a685fcf073e80)). Includes security fixes for [GHSA-87jf-vg7p-vwjc](https://github.com/advisories/GHSA-87jf-vg7p-vwjc), [GHSA-64w6-85q6-37g8](https://github.com/advisories/GHSA-64w6-85q6-37g8), [GHSA-mqww-q6jr-6r8w](https://github.com/advisories/GHSA-mqww-q6jr-6r8w), [GHSA-mg49-3ff7-v2jx](https://github.com/advisories/GHSA-mg49-3ff7-v2jx), [GHSA-qf4r-2hpj-q78p](https://github.com/advisories/GHSA-qf4r-2hpj-q78p), [GHSA-g78f-m68j-jpcj](https://github.com/advisories/GHSA-g78f-m68j-jpcj).
- **udisks** was updated to **2.12.1-36** ([@HarveyDevel](https://github.com/getsolus/packages/commit/0e664c1a29408eee13daa70e41980f7cfb158ab0)). Includes security fixes for [CVE-2026-19567](https://nvd.nist.gov/vuln/detail/CVE-2026-19567).
- **unzip** was updated to **6.0-15** ([@joebonrichie](https://github.com/getsolus/packages/commit/de125b1e9830083c42c983dd7a9d450f7eacf3fa)). Includes security fixes for [CVE-2022-0529](https://nvd.nist.gov/vuln/detail/CVE-2022-0529), [CVE-2022-0530](https://nvd.nist.gov/vuln/detail/CVE-2022-0530).
- **variety** was updated to **0.9.3-48** ([@clintre](https://github.com/getsolus/packages/commit/4f1ad5241801a719d867ae9e900751580f1c6594)). Includes security fixes for [GHSA-37j9-qm7g-29fx](https://github.com/advisories/GHSA-37j9-qm7g-29fx), [GHSA-9qhq-vx7m-88fg](https://github.com/advisories/GHSA-9qhq-vx7m-88fg).
- **libwebkit-gtk** was updated to **2.54.5-157** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b9f4a9105e53022b82b14e49618a22c9143cad54)). Includes security fixes for [WSA-2026-0008](https://webkitgtk.org/security/WSA-2026-0008.html).
- **zed** was updated to **1.33.0-172** ([@clintre](https://github.com/getsolus/packages/commit/8d25f398e21122cbf22fb5bf13f1786947511f76)). Includes security fixes for [CVE-2026-44464](https://nvd.nist.gov/vuln/detail/CVE-2026-44464).

{{</ details >}}

## All updates

{{< details title="Packages" closed="true" >}}

- **OTPClient** was updated to **5.5.0-27** ([@malfisya](https://github.com/getsolus/packages/commit/74ca973e5d5d132679ee2bf9db599659cf2db369), [@malfisya](https://github.com/getsolus/packages/commit/83ea89dd1c443f97ddb0eb8717c009a463b83284)).
- **act** was updated to **0.2.99-3** ([@thanhv1](https://github.com/getsolus/packages/commit/d5e89780fa6c644b3202051974d26b080a5309ad)).
- **adios2** was updated to **2.10.2-17** ([@EbonJaeger](https://github.com/getsolus/packages/commit/612ac01ccce01ee61d51572fca57d45ba70ffb83)).
- **aerc** was updated to **0.22.1-5** ([@Jaredy899](https://github.com/getsolus/packages/commit/c6ce81289b2f7248c025af45c0a8407d03e788b1)).
- **android-tools** was updated to **37.0.1-32** ([@EbonJaeger](https://github.com/getsolus/packages/commit/dad146dc751549f9750e09200b357c2d5414b3d4)).
- **appstream-catalog** was updated to **20261218-96** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ac799c850b0842e06b81c132069072634ca2e6a6)).
- **astroid** was updated to **0.17-40** ([@EbonJaeger](https://github.com/getsolus/packages/commit/98fc6a5cc0a01d91e316e90c2537fee60fa05cfe)).
- **asunder** was updated to **3.0.3-13** ([@malfisya](https://github.com/getsolus/packages/commit/e3fd851f2e6476d8a6716a5db2c7d0c370566f10)).
- **bbswitch** was updated to **0.8-422** ([@HarveyDevel](https://github.com/getsolus/packages/commit/559442b32ac2577220086a91cf537368e632ca54), [@HarveyDevel](https://github.com/getsolus/packages/commit/22993f467b7777fa7f8c098e748bbd82f375c487)).
- **bitwarden-desktop** was updated to **2026.11.1-38** ([@EbonJaeger](https://github.com/getsolus/packages/commit/dc7c3513a896c8f2e17a4393b2f6b1dcdee02e67)).
- **blender** was updated to **5.0.1-110** ([@HarveyDevel](https://github.com/getsolus/packages/commit/de23a6bd84ad1f9d105f5ff76c8a6379e3dd6f90)).
- **breeze-icons** was updated to **6.33.0-121** ([@HarveyDevel](https://github.com/getsolus/packages/commit/9d7b4534c63fc4f2a871ad2ea9247d7aa5627ad8)).
- **broadcom-sta** was updated to **6.30.223.271-493** ([@HarveyDevel](https://github.com/getsolus/packages/commit/0954ced7131736d5284d62ba2b22306caca23136), [@HarveyDevel](https://github.com/getsolus/packages/commit/740b14473c2fb27acbed0edf774955e299e6e98f)).
- **brogue** was updated to **1.16-11** ([@malfisya](https://github.com/getsolus/packages/commit/3ab378eee72eecfd2d3da20d3d5f284a3088392e)).
- **broot** was updated to **1.63.0-41** ([@Jaredy899](https://github.com/getsolus/packages/commit/4fea130adbcf88a72a095c5a2566066125069a4b)).
- **bubblewrap** was updated to **0.13.1-24** ([@clintre](https://github.com/getsolus/packages/commit/986973eeba24ffcf6201d2a884a7498257b5610d)).
- **budgie-control-center** was updated to **2.1.3-44** ([@clintre](https://github.com/getsolus/packages/commit/5ecb6d1fdfd191507c73f2894da13155d2b35f99)).
- **buildkit** was updated to **0.35.2-21** ([@Jaredy899](https://github.com/getsolus/packages/commit/282a245e3ff5f969db10c04a0261cd85c4be1347)).
- **bup** was updated to **0.34.1-19** ([@davidjharder](https://github.com/getsolus/packages/commit/fcac5848f23043c03efae35c028decf0a5019569)).
- **byobu** was updated to **7.25-13** ([@davidjharder](https://github.com/getsolus/packages/commit/7e319e25fc5f795a2b27b5bd8fa2cbc1e91ef965)).
- **calamares** was updated to **3.4.3-64** ([@clintre](https://github.com/getsolus/packages/commit/95e5ab3076dfaf54d98a1c8a31ec9aeaac61271b), [@joebonrichie](https://github.com/getsolus/packages/commit/2d455a4797fb8882f2a14e619d7aec33caa3c8c3), [@joebonrichie](https://github.com/getsolus/packages/commit/1b7f9c24bcf11597065cbc9f3ec9bac38673ab05)).
- **celestia** was updated to **1.6.4-10** ([@davidjharder](https://github.com/getsolus/packages/commit/f1eaa570af02c9f903a19f005a0c48ca0a12f92b)).
- **certbot** was updated to **5.12.0-36** ([@davidjharder](https://github.com/getsolus/packages/commit/f0bc3bfe1cedb86c9ffc6af6cee7ef499995c6fe)).
- **chezmoi** was updated to **2.75.0-38** ([@davidjharder](https://github.com/getsolus/packages/commit/3c6ea5195e42f4f5bd347205bd146b49c7a24043)).
- **cifs-utils** was updated to **7.9-24** ([@HarveyDevel](https://github.com/getsolus/packages/commit/524613ae0b39a1345a51c6cd62ab48e13bba362b)).
- **cinnamon-translations** was updated to **6.8.2-10** ([@malfisya](https://github.com/getsolus/packages/commit/42600c216696524fcccfab2540f5b352b9703e63)).
- **cockatrice** was updated to **3.1.2-32** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f5a3697dfd5ad53bade5a520371bab04f8f76176), [@EbonJaeger](https://github.com/getsolus/packages/commit/2588709bbcdcfed1ed8af362c90ba75e696659cb)).
- **croc** was updated to **11.7.4-21** ([@Jaredy899](https://github.com/getsolus/packages/commit/4fd1e8bf15719e887184ec9ca6a6a7f12a089dac)).
- **delta** was updated to **0.25.0-9** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c8599ae2c3d612ebff8c92b9a095ba04ccae6b55)).
- **diffoscope** was updated to **342-29** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3009714f37e76a29e70995040e70633f30cdd247)).
- **discord** was updated to **1.0.176-198** ([@HarveyDevel](https://github.com/getsolus/packages/commit/740a271cc6f8bb4ce66d53c19b2532e2763c6175), [@HarveyDevel](https://github.com/getsolus/packages/commit/2c50d56fbdc6e571f49e2dae115d9c1d19a3d15b)).
- **docbook2x** was updated to **0.8.8-3** ([@davidjharder](https://github.com/getsolus/packages/commit/c02776953191d7326574663adf9c8ab9c362b2be)).
- **dua-cli** was updated to **3.2.0-21** ([@Jaredy899](https://github.com/getsolus/packages/commit/9be749378a31ff6cb32a5267415b870a9bd5bd9d)).
- **dust** was updated to **1.2.8-7** ([@Jaredy899](https://github.com/getsolus/packages/commit/7b29232c641107a408087ffe0c8997d47c114261)).
- **dux-calendar** was updated to **2.2.1-15** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4167e8d95e1a29bcd84c41dc639fb73aafa642d8), [@EbonJaeger](https://github.com/getsolus/packages/commit/93ab323701116b80df4fe701be04606a092ca624)).
- **dux-edit** was updated to **2.2.1-2** ([@EbonJaeger](https://github.com/getsolus/packages/commit/472519f16b8951d65d3c6f96588aa136a2bc3675), [@EbonJaeger](https://github.com/getsolus/packages/commit/b1c52105f16edc08679c5422a501102d00bdc912)).
- **dux-files** was updated to **2.2.1-6** ([@EbonJaeger](https://github.com/getsolus/packages/commit/7e3801a8bd568724dce2ee2d2efb6819f62cb457), [@EbonJaeger](https://github.com/getsolus/packages/commit/7fc18849408c2ab0fc1e942e04674a96f259b973)).
- **dux-gop** was updated to **2.2.1-9** ([@EbonJaeger](https://github.com/getsolus/packages/commit/029e17e49915da792c4bea13dd13d58841a7bfa8), [@EbonJaeger](https://github.com/getsolus/packages/commit/434b062f99014e423a4a9317dbef8d2ca0db2a1b)).
- **dux-greeter** was updated to **2.2.1-2** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2d6e9905e5f0bae07c85b399a9fe4ecf49f54a97), [@EbonJaeger](https://github.com/getsolus/packages/commit/7808a0eb937d745f5333f6aa0a82a1fc9f6c07df)).
- **dux-icons** was updated to **2.2.0-1** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9c73a685801cd81fb8fdfedc9e266e7a3d0e5f49)).
- **dux-qt-runtime** was updated to **0.4.88-4** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f032a6a7880b7cbdb08b6a795f3a31278ef5c380), [@EbonJaeger](https://github.com/getsolus/packages/commit/9c5a3d02001f8005f3df881634b2fdff7a897d18), [@EbonJaeger](https://github.com/getsolus/packages/commit/7f9841ef69bc681480f9264264cd983120cffc62), [@EbonJaeger](https://github.com/getsolus/packages/commit/b386c2fdd1e1b39b38b9816e3192d61a682901f9)).
- **dux-search** was updated to **2.2.1-8** ([@EbonJaeger](https://github.com/getsolus/packages/commit/33e99c2d220eebb6c32dc3d8afce299926990bb8), [@EbonJaeger](https://github.com/getsolus/packages/commit/cba121edd47dad1f7d8d4de73279d12b52e679be)).
- **dux-shell** was updated to **2.2.1-18** ([@EbonJaeger](https://github.com/getsolus/packages/commit/47a9bc864af4a0f96d73f1bdb639104c85c1e46e), [@EbonJaeger](https://github.com/getsolus/packages/commit/072c414769c2a8e0bd0b06cf9703e6fd80819909)).
- **egl-wayland2** was updated to **1.0.3-3** ([@EbonJaeger](https://github.com/getsolus/packages/commit/d4af330ea3843f91e1d806b29129904a8479b99b)).
- **egl-x11** was updated to **1.0.7-7** ([@EbonJaeger](https://github.com/getsolus/packages/commit/70a28a1bf71d311e158bafdc51628eb89d953492)).
- **emacs** was updated to **31.1-51** ([@davidjharder](https://github.com/getsolus/packages/commit/fa325a5cd83b3d225a19d0d64ab0dd53a7c2b571)). Includes security fixes for [CVE-2026-149590](https://nvd.nist.gov/vuln/detail/CVE-2026-149590).
- **eternal-terminal** was updated to **7.0.0-19** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e3bd5c0e78e9321ad61e722b02336dc7b3d1b6c7)).
- **evince** was updated to **48.6-74** ([@sebo505](https://github.com/getsolus/packages/commit/e471339fab06ae50311d5d6bf819ea6a0572288e)).
- **extra-cmake-modules** was updated to **6.33.0-115** ([@HarveyDevel](https://github.com/getsolus/packages/commit/58845fc2a64423e8dc16e9b0ce6e85d00f90e9a5)).
- **faugus-launcher** was updated to **2.6.5-26** ([@malfisya](https://github.com/getsolus/packages/commit/4d6d80c5dd57a46b81e06582f74e04b49052ef61), [@malfisya](https://github.com/getsolus/packages/commit/aabf19b14db4e8a3068dccc96211c05272cda6c3)).
- **ffmpeg** was updated to **9.0.2-187** ([@clintre](https://github.com/getsolus/packages/commit/7d2ef32767f7490c4613a3bcc58eb41a957aeca0)).
- **filezilla** was updated to **3.72.1-87** ([@HarveyDevel](https://github.com/getsolus/packages/commit/fec3b59db99456687224d8b3a130eac00b455ab6)).
- **flashrom** was updated to **1.8.0-6** ([@davidjharder](https://github.com/getsolus/packages/commit/fe799040f31dd22a17c9ece27f26d26949aee09b)).
- **flex** was updated to **2.7.19-17** ([@davidjharder](https://github.com/getsolus/packages/commit/1004a7f6b506e5df44fe6fa3f91231502ffa0fb1)). Includes security fixes for [CVE-2019-6293](https://nvd.nist.gov/vuln/detail/CVE-2019-6293).
- **font-iosevka-ttf** was updated to **34.9.2-99** ([@davidjharder](https://github.com/getsolus/packages/commit/75045b40bafc1e11c31a25982ad86cfdab66d928)).
- **font-manager** was updated to **0.9.6-25** ([@malfisya](https://github.com/getsolus/packages/commit/5f8877d6265a243f88d144d0d9ff6b60f3583724)).
- **font-roboto-ttf** was updated to **3.016-9** ([@clintre](https://github.com/getsolus/packages/commit/42fbebca8c457467488befae947e52cd87d3e5e3)).
- **fontforge** was updated to **20251009-27** ([@joebonrichie](https://github.com/getsolus/packages/commit/5cf2638d75c08a5fc60ae09d1004e22af6dd7d6a)). Includes security fixes for [CVE-2025-15279](https://nvd.nist.gov/vuln/detail/CVE-2025-15279).
- **fooyin** was updated to **0.16.2-33** ([@sebo505](https://github.com/getsolus/packages/commit/9d766a22b9ac0158127d0fe52602f96fb513d827)).
- **freecad** was updated to **1.1.4-43** ([@davidjharder](https://github.com/getsolus/packages/commit/c692fbdbca162fb98a8883553c9d4a86964fae47)).
- **fresh** was updated to **0.5.11-10** ([@Jaredy899](https://github.com/getsolus/packages/commit/31aa6fd3b6d3443e15189ca33cb9c8bfbf0c325f)).
- **fwupd** was updated to **2.1.10-49** ([@davidjharder](https://github.com/getsolus/packages/commit/1652d32faed03165f2b449e4a32e9b8247e949de)).
- **fzf** was updated to **0.76.0-61** ([@malfisya](https://github.com/getsolus/packages/commit/e584d501544fecae7514233de80ae7eb96983fc2)).
- **fzssh** was updated to **1.5.2-2** ([@HarveyDevel](https://github.com/getsolus/packages/commit/7a33b6ed315fcf1b3d2858335b4d4008116f3745)).
- **gajim** was updated to **2.8.0-48** ([@malfisya](https://github.com/getsolus/packages/commit/ceb15c371fd690bf7f8998f3680a027e36c397b7)).
- **garcon** was updated to **4.20.0-7** ([@davidjharder](https://github.com/getsolus/packages/commit/9e00567ed46b4562264f30c3f1bedcbacc72dbf1)).
- **geary** was updated to **51.0-54** ([@malfisya](https://github.com/getsolus/packages/commit/0f704f95f2d2e0b20349500d35b12d540fc4bb44)).
- **geeqie** was updated to **3.6-34** ([@malfisya](https://github.com/getsolus/packages/commit/3daf00c666e1498741789980b24983e3ad10fc8d)).
- **geonkick** was updated to **3.9.2-30** ([@malfisya](https://github.com/getsolus/packages/commit/4a1459831b738c6bf249c780678b02a9700699da)).
- **ghostscript** was updated to **10.08.1-31** ([@EbonJaeger](https://github.com/getsolus/packages/commit/8f72ccbf3e139f03f46c3db935a480e5f0a9e2e4)).
- **gifsicle** was updated to **1.100-13** ([@davidjharder](https://github.com/getsolus/packages/commit/678d49fa5b3fae442a36c6d4810234992fd26d62)).
- **github-cli** was updated to **2.108.0-109** ([@EbonJaeger](https://github.com/getsolus/packages/commit/74211f9468e38cf6645d99ef28a0745d674106cc)). Includes security fixes for [GHSA-pm92-hqc9-6v6p](https://github.com/advisories/GHSA-pm92-hqc9-6v6p), [GHSA-jxhj-jfw3-9f2v](https://github.com/advisories/GHSA-jxhj-jfw3-9f2v).
- **glow** was updated to **3.1.0-9** ([@Jaredy899](https://github.com/getsolus/packages/commit/1a737cb57f1c09597fd583157c4a50a37fa63631)).
- **gnome-boxes** was updated to **50.2-72** ([@sebo505](https://github.com/getsolus/packages/commit/b0067ff6a142bee0b31bf33ec720b09025ff4159)).
- **gnome-control-center** was updated to **51.2.1-199** ([@clintre](https://github.com/getsolus/packages/commit/fe6fafee43c0560bb4ce2c257bf48525636c4d52)).
- **gnome-mahjongg** was updated to **51.2-19** ([@malfisya](https://github.com/getsolus/packages/commit/2926e42628630693027ebd8e60aaf99ee7bd4f07)).
- **godot** was updated to **4.8-67** ([@tadcan](https://github.com/getsolus/packages/commit/63071c24308af8832d1ff0e0cf3564c122f61ab2)).
- **goverlay** was updated to **2.1.1-30** ([@malfisya](https://github.com/getsolus/packages/commit/67bbbb9d32f72f36580f7d85c1a1a9ed3a406dc2)).
- **gram** was updated to **3.7.0-7** ([@Jaredy899](https://github.com/getsolus/packages/commit/07aaa7c28cc0375be2bfce315a215fbb2f338ded)).
- **graphicsmagick** was updated to **1.3.50-36** ([@davidjharder](https://github.com/getsolus/packages/commit/19293bf449e6063004551c1d9bad25308679282b)).
- **groff** was updated to **1.25.0-9** ([@clintre](https://github.com/getsolus/packages/commit/b185d39e10a94db0a6458f13fdbf560de4204ec7)).
- **group-service** was updated to **1.4.0-5** ([@davidjharder](https://github.com/getsolus/packages/commit/bacf1be1ceb4e2dc87f8f479b4fac7b79060dde5)).
- **grpc** was updated to **1.83.0-20** ([@EbonJaeger](https://github.com/getsolus/packages/commit/9c9dbbd911d4647f6948d026c8f18010e7e03da5)).
- **gsimplecal** was updated to **2.5.4-8** ([@davidjharder](https://github.com/getsolus/packages/commit/350a88e375210f77148e4da174f7853117a23ee7)).
- **gtk-engines** was updated to **2.20.2-4** ([@davidjharder](https://github.com/getsolus/packages/commit/cc80d1c47bcc0ac9009c59c6a44a5d6df383740d)).
- **gtkwave** was updated to **3.3.128-10** ([@malfisya](https://github.com/getsolus/packages/commit/6638f2e9ce2f9afb5b51846fa014a0144a5a7012)).
- **gts** was updated to **0.7.6-4** ([@davidjharder](https://github.com/getsolus/packages/commit/8be3ea2e40d4260b09c7ddbbf4f4cecc9e7eedb8)).
- **gutenprint** was updated to **5.3.5-11** ([@davidjharder](https://github.com/getsolus/packages/commit/2e306a285cefcf9730f7658be4053d5969e1f135), [@davidjharder](https://github.com/getsolus/packages/commit/4a7e07203ca6f6c00d1a11ab9afd15083c4b2f98)).
- **gvfs** was updated to **1.62.0-120** ([@clintre](https://github.com/getsolus/packages/commit/783b804189eb443ff1bd73019dabaf05bf532862)).
- **halloy** was updated to **2026.10.1-20** ([@davidjharder](https://github.com/getsolus/packages/commit/99cc901d36f9cd0ae9e09824d3058ef30769b492)).
- **hashcat** was updated to **8.1.0-17** ([@Jaredy899](https://github.com/getsolus/packages/commit/46d697146ccc9ccd2f86133de8cc0282cf3dc2e4)).
- **helixnotes** was updated to **1.3.9-13** ([@clintre](https://github.com/getsolus/packages/commit/db0cde3efc856c7b3e89b9f15900c968b9a95084)).
- **hugo** was updated to **0.172.3-237** ([@davidjharder](https://github.com/getsolus/packages/commit/0ab51e95f67efe746403cd62fc44e73844c50fd7), [@davidjharder](https://github.com/getsolus/packages/commit/f36d135a0d86ccf5d6001dfe66229d65ee10631e)).
- **hwdata** was updated to **0.414-59** ([@clintre](https://github.com/getsolus/packages/commit/c9e976417cc787239387da03153f83f74205f45e)).
- **ibus-m17n** was updated to **1.4.42-8** ([@malfisya](https://github.com/getsolus/packages/commit/7f9e041a2986b1bbe5880bb1010f02fd0cc9b102)).
- **icoutils** was updated to **0.32.3-10** ([@davidjharder](https://github.com/getsolus/packages/commit/e3c2ce0d52739577a42aed43d38267590743a80a)).
- **imagemagick** was updated to **7.1.2.38-237** ([@Jaredy899](https://github.com/getsolus/packages/commit/f164329eb7040adc6873c86eb825c010158f527b)). Includes security fixes for [GHSA-f3cg-97v8-wfg8](https://github.com/advisories/GHSA-f3cg-97v8-wfg8), [GHSA-7r3f-5pgr-4jvh](https://github.com/advisories/GHSA-7r3f-5pgr-4jvh), [GHSA-7895-9fv7-766p](https://github.com/advisories/GHSA-7895-9fv7-766p), [GHSA-rrg6-6h8x-q83f](https://github.com/advisories/GHSA-rrg6-6h8x-q83f), [GHSA-46x2-79cw-652w](https://github.com/advisories/GHSA-46x2-79cw-652w), [GHSA-2cx6-mprq-r5j6](https://github.com/advisories/GHSA-2cx6-mprq-r5j6), [GHSA-9m33-v4q4-4q69](https://github.com/advisories/GHSA-9m33-v4q4-4q69), [GHSA-fx3c-vcf5-3fxf](https://github.com/advisories/GHSA-fx3c-vcf5-3fxf), [GHSA-94qf-gw9c-hgpg](https://github.com/advisories/GHSA-94qf-gw9c-hgpg), [GHSA-974f-3pp8-c4vr](https://github.com/advisories/GHSA-974f-3pp8-c4vr), [GHSA-fcp7-h6cg-gm9g](https://github.com/advisories/GHSA-fcp7-h6cg-gm9g), [GHSA-97qw-mhgq-mqm5](https://github.com/advisories/GHSA-97qw-mhgq-mqm5), [GHSA-2gxp-3jh9-jx92](https://github.com/advisories/GHSA-2gxp-3jh9-jx92), [GHSA-x4xh-p2vh-mrg3](https://github.com/advisories/GHSA-x4xh-p2vh-mrg3).
- **intel-microcode** was updated to **20261110-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/d06060d73d5d4ea6331694ee4b8eed1fbce7ecd9)).
- **jujutsu** was updated to **0.48.0-11** ([@davidjharder](https://github.com/getsolus/packages/commit/0efcd1d3569017ce6eafd4b860f348c6e2c0eed1)).
- **juliaup** was updated to **1.24.0-17** ([@davidjharder](https://github.com/getsolus/packages/commit/11fc119f5589cfced5a039d861605af366a5fb80)).
- **jxrlib** was updated to **1.4.9-6** ([@EbonJaeger](https://github.com/getsolus/packages/commit/b8d63165fb71a74c296ab5b4ba0050afcacf1ec2)).
- **kerberos** was updated to **1.22.4-25** ([@clintre](https://github.com/getsolus/packages/commit/165282d98d3f22e130bced1fb37aea6b49fb1d74), [@clintre](https://github.com/getsolus/packages/commit/9146ee24a26a28ed95847f3328baaaebac95ae7a)). Includes security fixes for [CVE-2026-107778](https://nvd.nist.gov/vuln/detail/CVE-2026-107778), [CVE-2026-112317](https://nvd.nist.gov/vuln/detail/CVE-2026-112317), [CVE-2026-107708](https://nvd.nist.gov/vuln/detail/CVE-2026-107708), [CVE-2026-71199](https://nvd.nist.gov/vuln/detail/CVE-2026-71199), [CVE-2026-40355](https://nvd.nist.gov/vuln/detail/CVE-2026-40355), [CVE-2026-112318](https://nvd.nist.gov/vuln/detail/CVE-2026-112318), [CVE-2026-107884](https://nvd.nist.gov/vuln/detail/CVE-2026-107884), [CVE-2026-112319](https://nvd.nist.gov/vuln/detail/CVE-2026-112319), [CVE-2026-112314](https://nvd.nist.gov/vuln/detail/CVE-2026-112314), [CVE-2026-40356](https://nvd.nist.gov/vuln/detail/CVE-2026-40356), [CVE-2026-112315](https://nvd.nist.gov/vuln/detail/CVE-2026-112315), [CVE-2026-119079](https://nvd.nist.gov/vuln/detail/CVE-2026-119079), [CVE-2026-131918](https://nvd.nist.gov/vuln/detail/CVE-2026-131918), [CVE-2026-118380](https://nvd.nist.gov/vuln/detail/CVE-2026-118380), [CVE-2026-107364](https://nvd.nist.gov/vuln/detail/CVE-2026-107364), [CVE-2026-138338](https://nvd.nist.gov/vuln/detail/CVE-2026-138338), [CVE-2026-144716](https://nvd.nist.gov/vuln/detail/CVE-2026-144716), [CVE-2026-112316](https://nvd.nist.gov/vuln/detail/CVE-2026-112316), [CVE-2026-137717](https://nvd.nist.gov/vuln/detail/CVE-2026-137717), [CVE-2026-112320](https://nvd.nist.gov/vuln/detail/CVE-2026-112320), [CVE-2026-112321](https://nvd.nist.gov/vuln/detail/CVE-2026-112321), [CVE-2026-71200](https://nvd.nist.gov/vuln/detail/CVE-2026-71200), [CVE-2026-144714](https://nvd.nist.gov/vuln/detail/CVE-2026-144714), [CVE-2026-111423](https://nvd.nist.gov/vuln/detail/CVE-2026-111423), [CVE-2026-112322](https://nvd.nist.gov/vuln/detail/CVE-2026-112322), [CVE-2026-144713](https://nvd.nist.gov/vuln/detail/CVE-2026-144713), [CVE-2026-112323](https://nvd.nist.gov/vuln/detail/CVE-2026-112323).
- **kew** was updated to **4.4.3-13** ([@Jaredy899](https://github.com/getsolus/packages/commit/1ab95d775f637761ea6b88f604f0460ab2e10423)).
- **kf6-attica** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/8b751df50f779cc5a89e16e1fb0c3abdd2f43512)).
- **kf6-baloo** was updated to **6.33.0-50** ([@HarveyDevel](https://github.com/getsolus/packages/commit/098d15690e92374cd76e3880786d3cdffdc78652)).
- **kf6-bluez-qt** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/bc2b040f2778845631a5bc44daf6e2a62715e9ac)).
- **kf6-frameworkintegration** was updated to **6.33.0-41** ([@HarveyDevel](https://github.com/getsolus/packages/commit/7a0bec8113ca7e1a3cec494b0bf9938c2778adb8)).
- **kf6-karchive** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/58ec0810560e99257413c818dcd176b5cd7ba8e2)).
- **kf6-kauth** was updated to **6.33.0-41** ([@HarveyDevel](https://github.com/getsolus/packages/commit/5f64b36c334c814286fb2364b134987919001aad)).
- **kf6-kbookmarks** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/d2b90d1971950be7c911b7f0883a42788a0d4ede)).
- **kf6-kcalendarcore** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/6d1ad520f4eafa0ffd7aa629a792b1f8f01903f4)).
- **kf6-kcmutils** was updated to **6.33.0-46** ([@HarveyDevel](https://github.com/getsolus/packages/commit/64d96bc0c211826edcb6dc351fca86cd29031467)).
- **kf6-kcodecs** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/4a12f2a28cdb2d91c3832b8850f8ab4b57484d01)).
- **kf6-kcolorscheme** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/e5d522011a83cea01b0c31c7bd85bc86cbe34e43)).
- **kf6-kcompletion** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/eb602695e5217ecb7143d0293131daa1f5b860fc)).
- **kf6-kconfig** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/807bb756a330ab75fbbd3d992bac25375837b7e9)).
- **kf6-kconfigwidgets** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/e50ee9e0d79846400ef558f5879c4859e25b7bdf)).
- **kf6-kcontacts** was updated to **6.33.0-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/726f8158d0fb308cb29c1f0d30f471fba46f0fa9)).
- **kf6-kcoreaddons** was updated to **6.33.0-48** ([@HarveyDevel](https://github.com/getsolus/packages/commit/46c320ca20033af6ea6f31d0f1f0b24aa4106520)).
- **kf6-kcrash** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/8f022b6489144168e3eaa7462ee8252ded8d4acd)).
- **kf6-kdav** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/896b6b52be9da2c1fede3f14165d88ee1c857175)).
- **kf6-kdbusaddons** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c540be376ae3b164b4d200df7aefea8491e56df8)).
- **kf6-kdeclarative** was updated to **6.33.0-46** ([@HarveyDevel](https://github.com/getsolus/packages/commit/88da3dfe063e90dd6671f2d167cc703ebc298a74)).
- **kf6-kded** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/0ac815d12a0102e3264ef1b9fb7412062ff1090c)).
- **kf6-kdesu** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c6c1a83ef68c1f0512245efac5f2d784c1605858)).
- **kf6-kdnssd** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/e3a2f83d73fa3a67f4803c39d6aaf21082015351)).
- **kf6-kdoctools** was updated to **6.33.0-42** ([@HarveyDevel](https://github.com/getsolus/packages/commit/86397031a529bb51fefc03fa18d8f66b781e3846)).
- **kf6-kfilemetadata** was updated to **6.33.0-46** ([@HarveyDevel](https://github.com/getsolus/packages/commit/79414fcbdb44dbcab183b1c05017872a2658d35f)).
- **kf6-kglobalaccel** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/88e0f721d7bc132471e2203158bf147d08bf8342)).
- **kf6-kguiaddons** was updated to **6.33.0-50** ([@HarveyDevel](https://github.com/getsolus/packages/commit/595f190a71fc3584d1b54d4cca666fb70680a5f6)).
- **kf6-kholidays** was updated to **6.33.0-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c266cd4146c350e6f2d0481f17307949f710b60a)).
- **kf6-ki18n** was updated to **6.33.0-48** ([@HarveyDevel](https://github.com/getsolus/packages/commit/39478ddbf27828e7947778bf99f5d13bc501f74d)).
- **kf6-kiconthemes** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f50be58eb2e2720025ed45b8df123ff8b9e9b880)).
- **kf6-kidletime** was updated to **6.33.0-44** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f118beb0ec8eb10a8b155988d6cc9fe12be61141)).
- **kf6-kimageformats** was updated to **6.33.0-50** ([@HarveyDevel](https://github.com/getsolus/packages/commit/6f7deb4f810d7f0eab74126b46adf678c9fffdfe)).
- **kf6-kio** was updated to **6.33.0-54** ([@HarveyDevel](https://github.com/getsolus/packages/commit/bc84c8b676eba17b367bfb7c7c8f8f5eda41a73a)).
- **kf6-kirigami** was updated to **6.33.0-51** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f1603b8aa397dd388c9cb545467ba41fd14ddc99)).
- **kf6-kitemmodels** was updated to **6.33.0-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/10b1fa8286f5409665dd81cfe0bd01f5505745a5)).
- **kf6-kitemviews** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/77d96ce71d858105cbd424183e0c70a45fc86440)).
- **kf6-kjobwidgets** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/7c52f31861dbf22c699b803e8045ccab1a0ac23b)).
- **kf6-kmime** was updated to **6.33.0-4** ([@HarveyDevel](https://github.com/getsolus/packages/commit/8a7decdcc00c0340d92c34fea336a66f99190664)).
- **kf6-knewstuff** was updated to **6.33.0-48** ([@HarveyDevel](https://github.com/getsolus/packages/commit/d858ac0aaf3ecf3b7aff5b73a4aafbfb17863fbf)).
- **kf6-knotifications** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c3cd25923c4d6e1d77432e526ff881b788e5426c)).
- **kf6-knotifyconfig** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/1a6d1729890e38c3bf2fc6040241d2f5b747a63c)).
- **kf6-kpackage** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/4731af88b544bd7bf78b169a9312249db053cea3)).
- **kf6-kparts** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ab3bf6aef61be4a347895f78c197a871a8676ac6)).
- **kf6-kpeople** was updated to **6.33.0-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/449e8772c28eaf5879811e2ee024be418279a1ae)).
- **kf6-kplotting** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/6929a8b19c4a7c777f05385c5590f934e714f817)).
- **kf6-kpty** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/eb2a5b6cbb7e53563354718a890f85ad60d0939b)).
- **kf6-kquickcharts** was updated to **6.33.0-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/e58cf532d52433f36de67dc78392fa6bfd8cda26)).
- **kf6-krunner** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c269e28c478e4c21b253083f6c736e962c300db1)).
- **kf6-kservice** was updated to **6.33.0-42** ([@HarveyDevel](https://github.com/getsolus/packages/commit/fb9980082ae0f56505e22d0e1200c0bd06b5189b)).
- **kf6-kstatusnotifieritem** was updated to **6.33.0-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ddc6d14e3818af3856f096e0d6e1a1bb8ac6182a)).
- **kf6-ksvg** was updated to **6.33.0-46** ([@HarveyDevel](https://github.com/getsolus/packages/commit/520dcf2761cb6942e62f6355877098133d76042a)).
- **kf6-ktexteditor** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/3b059fc9fd96addf5592bdef976e2e2cab63b78c)).
- **kf6-ktexttemplate** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ecdd3cc98fbbf0275254a2640f43b8f29ca488c9)).
- **kf6-ktextwidgets** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/29812446d3dc0fa422e74169a337953093b6fa09)).
- **kf6-kunitconversion** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/25f32bb6d365d308d62c4951b9db857aa1f47be2)).
- **kf6-kuserfeedback** was updated to **6.33.0-49** ([@HarveyDevel](https://github.com/getsolus/packages/commit/7a5c0fe6110d5656f4e009b5504587c4137498ca)).
- **kf6-kwallet** was updated to **6.33.0-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c559edb69e813c655a7fce7295a7c5d2723c0493)).
- **kf6-kwidgetsaddons** was updated to **6.33.0-43** ([@HarveyDevel](https://github.com/getsolus/packages/commit/26a48713bf7b6ae4b141ec88360e311882eef74f)).
- **kf6-kwindowsystem** was updated to **6.33.0-48** ([@HarveyDevel](https://github.com/getsolus/packages/commit/1004d815e26ce86d0e23482cbc7277e8f559731c)).
- **kf6-kxmlgui** was updated to **6.33.0-45** ([@HarveyDevel](https://github.com/getsolus/packages/commit/0bce2a34af3994aa167b552757a1637ef9e1ff9a)).
- **kf6-modemmanager-qt** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/08d1df9cf282b9a11c0b2d4063ffa8b1691ea67a)).
- **kf6-networkmanager-qt** was updated to **6.33.0-46** ([@HarveyDevel](https://github.com/getsolus/packages/commit/95b9c4c1d3773e72daf10b475743cca92702288b)).
- **kf6-prison** was updated to **6.33.0-46** ([@HarveyDevel](https://github.com/getsolus/packages/commit/72c248e1eb57e6a7014b0a21f7613b050f6b6fa2)).
- **kf6-purpose** was updated to **6.33.0-49** ([@HarveyDevel](https://github.com/getsolus/packages/commit/6cb74eaa53f02dd28d146f743ba88c5d3b6df35d)).
- **kf6-qqc2-desktop-style** was updated to **6.33.0-48** ([@HarveyDevel](https://github.com/getsolus/packages/commit/98ebcd54f4c230d1d55fc2b8233a9578c8ec1a5b)).
- **kf6-solid** was updated to **6.33.0-43** ([@HarveyDevel](https://github.com/getsolus/packages/commit/e841a3763c7e4d36c43d37cbd24b4e2a62b4f5c7)).
- **kf6-sonnet** was updated to **6.33.0-46** ([@HarveyDevel](https://github.com/getsolus/packages/commit/3e3b9d41b5af2cfd3a130b0fd1c2df89d0c74dae)).
- **kf6-syndication** was updated to **6.33.0-40** ([@HarveyDevel](https://github.com/getsolus/packages/commit/6212094d9fa43b15d9266799674ceaf40174d703)).
- **kf6-syntax-highlighting** was updated to **6.33.0-47** ([@HarveyDevel](https://github.com/getsolus/packages/commit/72f0bbbe4b20ffefa9627e56de7d69bf2de1dc06)).
- **kf6-threadweaver** was updated to **6.33.0-39** ([@HarveyDevel](https://github.com/getsolus/packages/commit/6c2ba3abf650d0af51706e6ed356a4deb0ea4b79)).
- **kicad** was updated to **10.0.9-61** ([@EbonJaeger](https://github.com/getsolus/packages/commit/7fffd2a45b89ee55462097e64ce0d40fdd609c73), [@davidjharder](https://github.com/getsolus/packages/commit/bc4c83c8e215c687ab660632a460a6e068244820)).
- **kicad-footprints** was updated to **10.0.9-28** ([@davidjharder](https://github.com/getsolus/packages/commit/eb9c810534b536499ccbf45995dd03cb92d7a2f4)).
- **kicad-packages3d** was updated to **10.0.9-27** ([@davidjharder](https://github.com/getsolus/packages/commit/1bca83a8f268973a55de8b715c356056ef474eb5)).
- **kicad-symbols** was updated to **10.0.9-28** ([@davidjharder](https://github.com/getsolus/packages/commit/6c2243e283feee24f9816b1b04b48632c6dfcf72)).
- **kicad-templates** was updated to **10.0.9-27** ([@davidjharder](https://github.com/getsolus/packages/commit/670405def01e8ff25a8678c72bb212ea6231a0ea)).
- **kimageannotator** was updated to **0.7.2-10** ([@clintre](https://github.com/getsolus/packages/commit/81131c83d148e77763d375cc6a1e37a157dbc432)).
- **kio-extras** was updated to **26.08.3-168** ([@clintre](https://github.com/getsolus/packages/commit/8a66c0d46a23e212c8fb98a7807fc2909dfe5f82)).
- **kwin** was updated to **6.8.4-203** ([@HarveyDevel](https://github.com/getsolus/packages/commit/2102b5214f7fd85182afddbfdb73f08dd4c440ad)).
- **lame** was updated to **4.1-13** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f3778888730109036ec5c615a6ecfa88b5705cb8)).
- **lazygit** was updated to **0.68.0-70** ([@davidjharder](https://github.com/getsolus/packages/commit/378fb435d10c77ac87ef3222283114c0e7970cc7)).
- **lenovo-legion-linux** was updated to **0.0.20-74** ([@HarveyDevel](https://github.com/getsolus/packages/commit/1918b7e3fdafc5e54e2a527d98d8e152ab9ac5b4), [@HarveyDevel](https://github.com/getsolus/packages/commit/90b9f2dd33d530a33b021ed55f816f1b8eb1857c)).
- **libcdr** was updated to **0.1.11-24** ([@EbonJaeger](https://github.com/getsolus/packages/commit/94fc2e753280a223c86356178f4918a27545423e)).
- **libcinnamon-desktop** was updated to **6.8.3-10** ([@malfisya](https://github.com/getsolus/packages/commit/f072a318bc0b3a4713bb97d477700c71aa242665)).
- **libcompizconfig** was updated to **0.8.18-15** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4694b5be90c14a7817b41dcd9e4dd72843da7023)).
- **libcotp** was updated to **4.3.0-7** ([@malfisya](https://github.com/getsolus/packages/commit/ccf2110222ae8f699d87e25f4da0e95baf86cc27)).
- **libdex** was updated to **1.2.1-15** ([@malfisya](https://github.com/getsolus/packages/commit/fd1e1d83b39535563b26d53cf5b59b236cda5bb4)).
- **libev** was updated to **4.33-8** ([@davidjharder](https://github.com/getsolus/packages/commit/b6301c5293924fd60c8ad570e73666fad9e17c85)).
- **libfilezilla** was updated to **0.60.1-56** ([@HarveyDevel](https://github.com/getsolus/packages/commit/75b0ec9202f45d01a70ca8643c75fc8ef8f944fb)).
- **libgit2** was updated to **1.9.8-43** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ee04f4a6fbc592f061a94aaa0663150ef115d205)). Includes security fixes for [GHSA-mg45-xxh9-48x3](https://github.com/advisories/GHSA-mg45-xxh9-48x3), [GHSA-fhx3-hc36-hr6m](https://github.com/advisories/GHSA-fhx3-hc36-hr6m), [GHSA-cwpg-43gc-2778](https://github.com/advisories/GHSA-cwpg-43gc-2778), [GHSA-2g7x-qmw2-g6cg](https://github.com/advisories/GHSA-2g7x-qmw2-g6cg), [GHSA-7pgc-27cg-m868](https://github.com/advisories/GHSA-7pgc-27cg-m868), [GHSA-45q8-xj86-49x5](https://github.com/advisories/GHSA-45q8-xj86-49x5), [GHSA-7jgv-6j49-7xhr](https://github.com/advisories/GHSA-7jgv-6j49-7xhr), [GHSA-vvqg-227f-7j3w](https://github.com/advisories/GHSA-vvqg-227f-7j3w), [GHSA-w8x5-64wh-978m](https://github.com/advisories/GHSA-w8x5-64wh-978m), [GHSA-3cr3-9gx4-948m](https://github.com/advisories/GHSA-3cr3-9gx4-948m), [GHSA-wx5v-vg48-m2x3](https://github.com/advisories/GHSA-wx5v-vg48-m2x3), [GHSA-9346-3g96-rxw8](https://github.com/advisories/GHSA-9346-3g96-rxw8), [GHSA-v33w-7x44-624p](https://github.com/advisories/GHSA-v33w-7x44-624p), [GHSA-6vm9-x3m6-rcc4](https://github.com/advisories/GHSA-6vm9-x3m6-rcc4), [GHSA-crh9-r6x9-3h4c](https://github.com/advisories/GHSA-crh9-r6x9-3h4c), [GHSA-cf8m-p6xf-7c8v](https://github.com/advisories/GHSA-cf8m-p6xf-7c8v), [GHSA-j8hq-x7pm-v8fm](https://github.com/advisories/GHSA-j8hq-x7pm-v8fm), [GHSA-9v9r-jc77-4qjm](https://github.com/advisories/GHSA-9v9r-jc77-4qjm), [GHSA-gm46-mpxf-7mwp](https://github.com/advisories/GHSA-gm46-mpxf-7mwp), [GHSA-cfj8-gwwr-ghw4](https://github.com/advisories/GHSA-cfj8-gwwr-ghw4), [GHSA-983m-x2hp-5mfj](https://github.com/advisories/GHSA-983m-x2hp-5mfj), [GHSA-5qqv-mgjh-3qc7](https://github.com/advisories/GHSA-5qqv-mgjh-3qc7), [GHSA-938v-4265-7754](https://github.com/advisories/GHSA-938v-4265-7754), [GHSA-7h23-68g7-c2v6](https://github.com/advisories/GHSA-7h23-68g7-c2v6).
- **libice** was updated to **1.1.2-17** ([@davidjharder](https://github.com/getsolus/packages/commit/4c79b7ce2115172a38df76746404db9adc948e43)).
- **libinput** was updated to **1.33.0-57** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4a0d11c0454f6ff901cd662b8d4176e4620a817e)).
- **libmnl** was updated to **1.0.5-6** ([@davidjharder](https://github.com/getsolus/packages/commit/6cec6dcd2dab5a8538ca9a198432398e2c712cba)).
- **libopenshot** was updated to **1.3.0-55** ([@malfisya](https://github.com/getsolus/packages/commit/b72f87583767af93a3839cec1eadb06b6d96e220), [@EbonJaeger](https://github.com/getsolus/packages/commit/4ad837fcf0ad0dbeee9daf032eae3b61fa5c6529)).
- **libopenshot-audio** was updated to **1.2.0-21** ([@malfisya](https://github.com/getsolus/packages/commit/66eaefd21f049a17695893dca135346e9b472dcf)).
- **libpcap** was updated to **1.11.1-19** ([@davidjharder](https://github.com/getsolus/packages/commit/0771e55e31c98e2b7108c91bd3800ffa42c01a9f)).
- **libphonenumber** was updated to **9.0.45-22** ([@EbonJaeger](https://github.com/getsolus/packages/commit/80ae6d11aa7126a315f0d33a6c0c0dfee762e467)).
- **libsoup3** was updated to **3.8.2-18** ([@EbonJaeger](https://github.com/getsolus/packages/commit/04c7b7a99505f50778bb79c65fed2619fcc07784)).
- **libwacom** was updated to **2.20.1-48** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c99306b63caeb41ec1f55ef16c87514127e6397b)).
- **libwebkit-gtk** was updated to **2.54.5-157** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b9f4a9105e53022b82b14e49618a22c9143cad54)). Includes security fixes for [WSA-2026-0008](https://webkitgtk.org/security/WSA-2026-0008.html).
- **linux-current** was updated to **7.3.9-380** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f6b751f716df0aae08c530dcc1bf9af72a6e19a3), [@HarveyDevel](https://github.com/getsolus/packages/commit/9a025d8aab728ec333622eb5ae0a474879cc560d)).
- **linux-lts** was updated to **6.18.68-329** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b65eeaf1856f136aab83d66002e822eb89522f12), [@HarveyDevel](https://github.com/getsolus/packages/commit/cbf3a7f67f8cca8f5ba4e8d14c630587295d5cd7)).
- **linux-tools** was updated to **7.3.9-162** ([@HarveyDevel](https://github.com/getsolus/packages/commit/d9ec9dbc67574c2ec60da5749f0022a073477a9a)).
- **localsend** was updated to **1.19.1-6** ([@malfisya](https://github.com/getsolus/packages/commit/a3b5c93e9cdc9880c52ef34c5a7a3924d83254a5)).
- **lollypop** was updated to **1.4.49-168** ([@malfisya](https://github.com/getsolus/packages/commit/502e9f4d1622a49a335dfcdd9623679fe4dc9283)).
- **luciole** was updated to **1.2.0-1** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ad4498a02a8c10b476eb4d2631fd51dc7ced56b5)).
- **lvm2** was updated to **2.03.44-36** ([@thanhv1](https://github.com/getsolus/packages/commit/9816ba6c44f10cf903539a308d885e7e4ad8902e)).
- **lz4** was updated to **1.11.1-23** ([@clintre](https://github.com/getsolus/packages/commit/71f96d97cde9516ad1a25ce5ff0a79b83d9515ee)).
- **mailspring** was updated to **2.0.2-60** ([@clintre](https://github.com/getsolus/packages/commit/776be1dde97db551446e3caf756d2feb49dcee01)).
- **man-db** was updated to **2.13.3-31** ([@clintre](https://github.com/getsolus/packages/commit/9b6a8cbd8a335a945e8798fa4dc6995d503f84ea)).
- **marble** was updated to **26.08.3-125** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3a3651ac0a3fbab2cb8796d3bd794cf2ef7afec0)).
- **mariadb** was updated to **11.8.8-43** ([@davidjharder](https://github.com/getsolus/packages/commit/d9b409a9a6c3f45de050a7bd03911dbb24911b81)).
- **mattermost-desktop** was updated to **6.4.1-7** ([@davidjharder](https://github.com/getsolus/packages/commit/6382f16266ac92f732126ef7dc582c8ee2d8dfdb)).
- **med-c** was updated to **6.0.1-5** ([@davidjharder](https://github.com/getsolus/packages/commit/da5ecedaca39fba086a894014a5eec101e51e4e5)).
- **megacmd** was updated to **2.8.1-17** ([@malfisya](https://github.com/getsolus/packages/commit/ef7642fdbf62c38acac62e96e319a837f5372c3e)).
- **mgard** was updated to **1.6.0-7** ([@EbonJaeger](https://github.com/getsolus/packages/commit/e0993f21c76e534213287ad8a73ded4b7f1ee233)).
- **microdns** was updated to **0.2.0-5** ([@davidjharder](https://github.com/getsolus/packages/commit/eed37ba457ca660bfa39a7962d303a5dcdfa562f)).
- **mixxx** was updated to **2.5.6-64** ([@EbonJaeger](https://github.com/getsolus/packages/commit/5c70c31271d3856ecd43adb449d144edbd677235)).
- **mosh** was updated to **1.4.0-26** ([@EbonJaeger](https://github.com/getsolus/packages/commit/6101c4f7d19abb300086531e778e1462e5d9db5c)).
- **mozilla-vpn-client** was updated to **2.41.0-11** ([@clintre](https://github.com/getsolus/packages/commit/006c48a4814793323cc630cc67162e8e3f49e0b7)).
- **mpd** was updated to **0.24.9-111** ([@clintre](https://github.com/getsolus/packages/commit/f8770f7bac00e2cef13bf0e892970b7e4a0b80e0)).
- **mumble** was updated to **1.6.1001-52** ([@EbonJaeger](https://github.com/getsolus/packages/commit/631c20602a51cc38b7d00cedba5deadd9c4d808d)).
- **nautilus-dropbox** was updated to **2026.09.28-32** ([@malfisya](https://github.com/getsolus/packages/commit/23c64a2284b34ece6526e7f333115bc02a1d2f76)).
- **ncurses** was updated to **6.6.20261212-48** ([@thanhv1](https://github.com/getsolus/packages/commit/8bf34ff45141645fdaa1bae43d464ca71d4aa3a7)).
- **nemo** was updated to **6.8.6-19** ([@malfisya](https://github.com/getsolus/packages/commit/bceeb77be74358f3225b74f02239147e78c6eaba)).
- **nemo-extensions** was updated to **6.8.2-16** ([@malfisya](https://github.com/getsolus/packages/commit/454aaf5e6e5e458848c90a147e79b4d0226e9ee8)).
- **netcat** was updated to **1.239-5** ([@clintre](https://github.com/getsolus/packages/commit/ebbe4123b4ab907dbf6473977de458bca5fa4cb7)).
- **netdata** was updated to **2.3.2-23** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f00cd199af1725c1643bd5f09c1a6906babc82b5)).
- **neverball** was updated to **1.6.0-11** ([@davidjharder](https://github.com/getsolus/packages/commit/92e39bd6ab2810158fe8195f187072fc2bd47327)).
- **nextcloud-client** was updated to **35.0.6-101** ([@clintre](https://github.com/getsolus/packages/commit/942b8cd532aa068a2567c7caa6776fbd71d7e5d0)).
- **noctalia** was updated to **5.8.0-13** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2d690786bac39feb968025ac6ff4860bea012c1c)).
- **noctalia-greeter** was updated to **1.7.2-2** ([@FriesischScott](https://github.com/getsolus/packages/commit/8a17a868c162ee969416bae1565ddb06d5f38b18)).
- **notmuch** was updated to **0.40-48** ([@HarveyDevel](https://github.com/getsolus/packages/commit/9fcf3ab1c3354bc5ad97ce4ca5b82c148dfd8d89)).
- **ntfs-3g** was updated to **2026.12.17-27** ([@HarveyDevel](https://github.com/getsolus/packages/commit/0520a704f2c85b829d2b0c9a7d9794550dd3b5aa)).
- **numlockx** was updated to **1.2-2** ([@davidjharder](https://github.com/getsolus/packages/commit/0add7869c6e0efc7f08693b919897c0b536d9df3)).
- **nvidia-470-glx-driver** was updated to **470.256.02-183** ([@HarveyDevel](https://github.com/getsolus/packages/commit/9551605a3b2788e03f89d8678060d70a7fc95e19), [@HarveyDevel](https://github.com/getsolus/packages/commit/18d2b40222d752c75e37f5da96cb020df3054b6b)).
- **nvidia-580-glx-driver** was updated to **580.196.11-38** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b69aed034fb534012b144008cd6cab7f1afb5b20), [@HarveyDevel](https://github.com/getsolus/packages/commit/589312a361b30a9134a3183dcd9bf42281b9ee8d)).
- **nvidia-open** was updated to **620.85.02-75** ([@HarveyDevel](https://github.com/getsolus/packages/commit/a40002e53b3e9bcbda60c6da1257977107a93c71), [@HarveyDevel](https://github.com/getsolus/packages/commit/8bed30d8b150a5e4fd45918a19bfc50e8c5b9181)).
- **nvidia-vaapi-driver** was updated to **0.0.19-25** ([@Staudey](https://github.com/getsolus/packages/commit/d5aee00c81233013470a0f68a49cac58143bd1eb)).
- **octave** was updated to **11.3.0-61** ([@davidjharder](https://github.com/getsolus/packages/commit/20314d05717e65c3f4c2dfdbe5b302f4921cbfb7), [@davidjharder](https://github.com/getsolus/packages/commit/dc4fd5ae2fb4bc9905ddd856ca4de3ec9692f590)).
- **onefetch** was updated to **3.4.0-22** ([@davidjharder](https://github.com/getsolus/packages/commit/12d5a3144a8525dbe42ec23640564d786660fe12)).
- **open-vm-tools** was updated to **13.1.10-395** ([@HarveyDevel](https://github.com/getsolus/packages/commit/9624dc6fae76de9d3dc3ff50ea386e5737eab313), [@HarveyDevel](https://github.com/getsolus/packages/commit/f402ff16d066b5272aad5b65c92a5e2219002070)).
- **opencv** was updated to **4.13.0-54** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c78f53ef6222f9dc703576be6538759dc8903826)).
- **openimagedenoise** was updated to **2.5.1-14** ([@HarveyDevel](https://github.com/getsolus/packages/commit/9caca82c3c917cb33bc00fb0bc58353994f6c88d)).
- **openimageio** was updated to **3.2.3.0-62** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ec68816844896b158ee2b8ee32f57fd22ced11be)).
- **openrazer** was updated to **3.12.5-420** ([@HarveyDevel](https://github.com/getsolus/packages/commit/71ec22725d894131c77921fe54ae7f85aac0810f), [@HarveyDevel](https://github.com/getsolus/packages/commit/eb3aead4ba6050860eaa62280ffb6ea4091de8a6)).
- **openscad** was updated to **2026.11.0-31** ([@davidjharder](https://github.com/getsolus/packages/commit/261240c2ccdefe185ca11b527b8e93296962c75b)).
- **openshadinglanguage** was updated to **1.15.9.0-37** ([@HarveyDevel](https://github.com/getsolus/packages/commit/10529c817a5879432c5f71b97172edd32a056c6d)).
- **openshot-qt** was updated to **4.3.0-33** ([@malfisya](https://github.com/getsolus/packages/commit/87367ba5ddd31933844e4b630cf6d7aac9b016df)).
- **opentofu** was updated to **1.13.12-30** ([@davidjharder](https://github.com/getsolus/packages/commit/d2573882c1cdeaa2a2d64cbbd6d5d185cfb0a2b1)).
- **opentyrian** was updated to **2.1.20260913-9** ([@clintre](https://github.com/getsolus/packages/commit/e3245a1fb5d4450befb071264fd08506b789c9c4)).
- **openvpn3** was updated to **27.1-13** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3c62254fe7a0039cad2dddbde6b44a9afddea4f3)).
- **opera-stable** was updated to **142.0.6098.45-425** ([@HarveyDevel](https://github.com/getsolus/packages/commit/fa2efdae05925af85bdc8fef5268ae40a0d9856f)).
- **or-tools** was updated to **9.12-5** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ba920045a83739217c61edf0246053d3df6ff8af)).
- **owncloud-client** was updated to **7.2.0-44** ([@clintre](https://github.com/getsolus/packages/commit/684750d3c628a5e024f6155c3de782ee23ca214d)).
- **oxygen-icons** was updated to **6.33.0-8** ([@HarveyDevel](https://github.com/getsolus/packages/commit/148a2fb8829095168afaa7c6aeeafc7ba8d7d1d1)).
- **pam** was updated to **1.7.4-41** ([@davidjharder](https://github.com/getsolus/packages/commit/1f6ccdc121388b1e28ff4c02871b1ee537b222b8)).
- **paraview** was updated to **6.1.0-50** ([@EbonJaeger](https://github.com/getsolus/packages/commit/5730b77ba1448359e08bf6327a3c820d4cf7168e)).
- **pcre2** was updated to **10.50-19** ([@EbonJaeger](https://github.com/getsolus/packages/commit/6e30afad48b55b38f217d258dcae89d32d4491eb)). Includes security fixes for [GHSA-9j6p-q2hq-x8g6](https://github.com/advisories/GHSA-9j6p-q2hq-x8g6), [GHSA-x6q9-rrjj-fq64](https://github.com/advisories/GHSA-x6q9-rrjj-fq64), [GHSA-q7wc-m69v-h7mm](https://github.com/advisories/GHSA-q7wc-m69v-h7mm), [GHSA-46fg-xrp3-pq67](https://github.com/advisories/GHSA-46fg-xrp3-pq67), [GHSA-xp6h-2mfg-88g9](https://github.com/advisories/GHSA-xp6h-2mfg-88g9), [GHSA-33wj-pvmj-x8j8](https://github.com/advisories/GHSA-33wj-pvmj-x8j8), [GHSA-mpcf-fc95-ww6h](https://github.com/advisories/GHSA-mpcf-fc95-ww6h), [GHSA-v3wh-xwxv-7vgr](https://github.com/advisories/GHSA-v3wh-xwxv-7vgr), [GHSA-pf7j-2p4h-chjw](https://github.com/advisories/GHSA-pf7j-2p4h-chjw), [GHSA-vr8p-cpfq-gccg](https://github.com/advisories/GHSA-vr8p-cpfq-gccg), [GHSA-q9x7-hgmq-fm6m](https://github.com/advisories/GHSA-q9x7-hgmq-fm6m), [GHSA-x6g7-56qr-5xwv](https://github.com/advisories/GHSA-x6g7-56qr-5xwv).
- **pcsc-tools** was updated to **1.7.5-11** ([@malfisya](https://github.com/getsolus/packages/commit/19f65d5149ae38b536e5880d2652fd00e20c8665)).
- **perl-clone** was updated to **0.53-5** ([@clintre](https://github.com/getsolus/packages/commit/6e325e0b562e0f3b52b8a91751733cb5bc96689e)). Includes security fixes for [CVE-2026-151078](https://nvd.nist.gov/vuln/detail/CVE-2026-151078), [CVE-2026-151077](https://nvd.nist.gov/vuln/detail/CVE-2026-151077), [CVE-2026-151079](https://nvd.nist.gov/vuln/detail/CVE-2026-151079).
- **perl-template** was updated to **3.107-8** ([@clintre](https://github.com/getsolus/packages/commit/07d381e1af6513499ccdf8c1eed8368779bd59bf)). Includes security fixes for [CVE-2026-155039](https://nvd.nist.gov/vuln/detail/CVE-2026-155039), [CVE-2026-155043](https://nvd.nist.gov/vuln/detail/CVE-2026-155043), [CVE-2026-155035](https://nvd.nist.gov/vuln/detail/CVE-2026-155035), [CVE-2026-155040](https://nvd.nist.gov/vuln/detail/CVE-2026-155040), [CVE-2026-155037](https://nvd.nist.gov/vuln/detail/CVE-2026-155037), [CVE-2026-155036](https://nvd.nist.gov/vuln/detail/CVE-2026-155036), [CVE-2026-155046](https://nvd.nist.gov/vuln/detail/CVE-2026-155046), [CVE-2026-155041](https://nvd.nist.gov/vuln/detail/CVE-2026-155041), [CVE-2026-155044](https://nvd.nist.gov/vuln/detail/CVE-2026-155044), [CVE-2026-155042](https://nvd.nist.gov/vuln/detail/CVE-2026-155042), [CVE-2026-155045](https://nvd.nist.gov/vuln/detail/CVE-2026-155045), [CVE-2026-155034](https://nvd.nist.gov/vuln/detail/CVE-2026-155034).
- **perl-timedate** was updated to **2.37-14** ([@clintre](https://github.com/getsolus/packages/commit/3fc2598582d06cb1c95a76b96ceaf840f7236c3d)). Includes security fixes for [GHSA-g2g8-x385-9cv3](https://github.com/advisories/GHSA-g2g8-x385-9cv3), [GHSA-7m4f-44h5-c839](https://github.com/advisories/GHSA-7m4f-44h5-c839).
- **perl-xmlparser** was updated to **2.61-16** ([@davidjharder](https://github.com/getsolus/packages/commit/95c8e85de44fe76245d2a662460ff77c454e6c88)).
- **php** was updated to **8.5.14-122** ([@davidjharder](https://github.com/getsolus/packages/commit/d7becbcaa8caa161045ea566772f1ab77681001e)). Includes security fixes for [CVE-2026-151113](https://nvd.nist.gov/vuln/detail/CVE-2026-151113), [CVE-2026-150630](https://nvd.nist.gov/vuln/detail/CVE-2026-150630).
- **pix** was updated to **3.4.14-13** ([@malfisya](https://github.com/getsolus/packages/commit/b5d269b4db43513555b23869d1d2dd512e85e40f)).
- **plank-reloaded** was updated to **0.11.179-4** ([@malfisya](https://github.com/getsolus/packages/commit/a3bb4f2953a4cbb888f8d9c0cec8c3dc91c80af4)).
- **plymouth** was updated to **26.134.222-19** ([@HarveyDevel](https://github.com/getsolus/packages/commit/d8f1d032c3cb8463820b1bb3110080fa5a3b3ccf)).
- **polkit** was updated to **128-37** ([@clintre](https://github.com/getsolus/packages/commit/c1b9e78094f308325cf7eb60e35f0b139b414a02)). Includes security fixes for [CVE-2026-85498](https://nvd.nist.gov/vuln/detail/CVE-2026-85498), [CVE-2026-4897](https://nvd.nist.gov/vuln/detail/CVE-2026-4897).
- **ppsspp** was updated to **2.0.1-49** ([@malfisya](https://github.com/getsolus/packages/commit/96b03e118351c436fdf24b0f1ccf17e1dbd390de)).
- **procps-ng** was updated to **4.0.8-18** ([@clintre](https://github.com/getsolus/packages/commit/5f4244fdc47c33b1cd6b1c102e20f72cfd3ba3f7)).
- **protobuf** was updated to **37.0-32** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f6e92f2eff3deb428a2957bd032d881bae9df1d7)).
- **protobuf-c** was updated to **1.5.2-16** ([@EbonJaeger](https://github.com/getsolus/packages/commit/b9e659ab1acf26b643228f6fe4e2d0898e2e52ec)).
- **proton-vpn-cli** was updated to **1.2.0-10** ([@malfisya](https://github.com/getsolus/packages/commit/b2e9b1c588463d1b7ad67801bc10171aba760ac1), [@malfisya](https://github.com/getsolus/packages/commit/9e574980597187046b4ad0eb280e418ae2595f59)).
- **proton-vpn-daemon** was updated to **0.14.4-7** ([@malfisya](https://github.com/getsolus/packages/commit/2e7331c413fcf3f7043d87ffd08a45849b9a5a17)).
- **proton-vpn-gtk-app** was updated to **4.22.0-42** ([@malfisya](https://github.com/getsolus/packages/commit/87633157d800430c3b5449bfc6f669e1e895e86b), [@malfisya](https://github.com/getsolus/packages/commit/9ce73144bfb99d1945256862c8c0ff158d453bbc)).
- **protonmail-bridge** was updated to **3.27.1-40** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4dd2e1cb287b356774c7f05919869a093ae1cb53)).
- **protontricks** was updated to **1.15.2-34** ([@Staudey](https://github.com/getsolus/packages/commit/b1effea218ccd80fd7c3c33365b95027dd941eb0)).
- **python-httpcore2** was updated to **2.18.1-4** ([@malfisya](https://github.com/getsolus/packages/commit/74effcb090cbac0c9ea9d531aee4886aa20c2b7e)).
- **python-httpx2** was updated to **2.18.1-5** ([@malfisya](https://github.com/getsolus/packages/commit/0fbd1aa1f0a679a80513a2091150b8d121a5d1b6)).
- **python-maturin** was updated to **1.16.0-72** ([@Staudey](https://github.com/getsolus/packages/commit/d454f39228c181a7f684e96e553f89a9014d8d43)).
- **python-nbxmpp** was updated to **7.6.0-37** ([@malfisya](https://github.com/getsolus/packages/commit/76d426032bfdd0c481ca293a0aeeb088dd11f2a3)).
- **python-orjson** was updated to **3.13.0-57** ([@Staudey](https://github.com/getsolus/packages/commit/750525dda53664bb8efb61d4683e2f512cba28e8)).
- **python-proton-vpn-core-api** was updated to **7.0.0-27** ([@malfisya](https://github.com/getsolus/packages/commit/29a9c8d35faaa3c6f2a0d48b4352dcef99d83137), [@malfisya](https://github.com/getsolus/packages/commit/b276ac78ab35c8737ce8e91bc6aeb78400c7a9d9)).
- **python-pyrate-limiter** was updated to **4.6.0-13** ([@Staudey](https://github.com/getsolus/packages/commit/e0fa4d451a776a60860317bc9de403a4553f592c)).
- **python-pysequoia** was updated to **0.1.37-3** ([@malfisya](https://github.com/getsolus/packages/commit/fd85f81ae73615fc2e44826d5fe15b2cb787f0ad)).
- **python-pysmbc** was updated to **1.0.25.1-45** ([@clintre](https://github.com/getsolus/packages/commit/af40f92374563da18f1a30944892a87215bb738d)).
- **python-termcolor** was updated to **3.4.0-14** ([@davidjharder](https://github.com/getsolus/packages/commit/30ea52347f95b54442f52a52de8d65bc7e232a62)).
- **python-xapp** was updated to **3.0.6-22** ([@malfisya](https://github.com/getsolus/packages/commit/abbe4761ec965e711cd87e5c689956469231f453)).
- **python3** was updated to **3.14.11-84** ([@EbonJaeger](https://github.com/getsolus/packages/commit/1f6ffac561b646d93e574356332e90562f13cb63)).
- **pytorch** was updated to **2.10.0-46** ([@EbonJaeger](https://github.com/getsolus/packages/commit/bcb5b22a2dee37f1348e427a67ab62cfd5ba0d73)).
- **qgis** was updated to **4.4.0-141** ([@EbonJaeger](https://github.com/getsolus/packages/commit/a4659168049dbd992c733c8eacbde22baed84a49)).
- **qrupdate** was updated to **1.3.1-10** ([@davidjharder](https://github.com/getsolus/packages/commit/6ffeab8b67c64adc6542061bd263fb40627d1f57)).
- **qt6-webengine** was updated to **6.140.1-104** ([@HarveyDevel](https://github.com/getsolus/packages/commit/9487f326178e063e982e453b34a373d69c4662c4)).
- **re2** was updated to **2026.12.08-15** ([@EbonJaeger](https://github.com/getsolus/packages/commit/dd9876c480a51672b6a0fb24a335db0835f6959a)).
- **rebar3** was updated to **3.28.1-6** ([@Jaredy899](https://github.com/getsolus/packages/commit/7f0ec4e9af2ae0c12733f8930244f62d185b76a9)).
- **rednotebook** was updated to **2.43-49** ([@malfisya](https://github.com/getsolus/packages/commit/c844a3825cefa78171fd49ae4a3885d1688ac817)).
- **rhash** was updated to **1.4.7-2** ([@EbonJaeger](https://github.com/getsolus/packages/commit/fe0fbc7d66d27a7b5f4c1eadee0f30c3004115e8)).
- **rhythmbox** was updated to **3.5.1-72** ([@clintre](https://github.com/getsolus/packages/commit/452ebf741c24d09db2a2fa872b7256b25bf5b281)).
- **ricochet** was updated to **1.1.4-25** ([@EbonJaeger](https://github.com/getsolus/packages/commit/2ef001621f69a26fa3f54abdfa4afb02ef44f1bf)).
- **rio** was updated to **0.5.32-16** ([@Jaredy899](https://github.com/getsolus/packages/commit/9668f035f40e5aae4be46405e6f4b8bb7a88abea)).
- **rofi** was updated to **2.1.2-22** ([@sebo505](https://github.com/getsolus/packages/commit/5d8b8f2ef11834c6192dbf4fa4df1d4a9876968d)).
- **rssguard** was updated to **5.3.1-27** ([@HarveyDevel](https://github.com/getsolus/packages/commit/13663cb7cbba5275159002f89cd9c7064401deff)).
- **rtl8852bu** was updated to **1.19.3-114** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b10cb83f0a96236b23f973538a07b13300c938cc), [@HarveyDevel](https://github.com/getsolus/packages/commit/9919bd75ddfce0d1775804fd6801ddbfc7a70ac5)).
- **runc** was updated to **1.6.1-47** ([@Jaredy899](https://github.com/getsolus/packages/commit/dd6b1d87da42817aa5af719ae40244e5ee5a3b74)). Includes security fixes for [CVE-2026-151720](https://nvd.nist.gov/vuln/detail/CVE-2026-151720).
- **samba** was updated to **4.23.14-118** ([@clintre](https://github.com/getsolus/packages/commit/efa419e0248e0d4e6522779e550e3560285427e2), [@HarveyDevel](https://github.com/getsolus/packages/commit/a694f87fd42e919e4b198f35117de12a8e96417d)). Includes security fixes for [CVE-2026-125635](https://nvd.nist.gov/vuln/detail/CVE-2026-125635), [CVE-2026-120377](https://nvd.nist.gov/vuln/detail/CVE-2026-120377), [CVE-2026-110538](https://nvd.nist.gov/vuln/detail/CVE-2026-110538), [CVE-2026-125628](https://nvd.nist.gov/vuln/detail/CVE-2026-125628), [CVE-2026-120972](https://nvd.nist.gov/vuln/detail/CVE-2026-120972), [CVE-2026-135111](https://nvd.nist.gov/vuln/detail/CVE-2026-135111), [CVE-2026-126983](https://nvd.nist.gov/vuln/detail/CVE-2026-126983), [CVE-2026-120378](https://nvd.nist.gov/vuln/detail/CVE-2026-120378), [CVE-2026-125627](https://nvd.nist.gov/vuln/detail/CVE-2026-125627).
- **scrcpy** was updated to **5.1-42** ([@Biswa96](https://github.com/getsolus/packages/commit/a2054e6ff9dd0ba9bbabc1a0b743a91a176840e0)).
- **shader-slang** was updated to **2026.24.1-2** ([@Jaredy899](https://github.com/getsolus/packages/commit/b92fe44aaf77792590e4a1577bdf027461fe3090)).
- **shadow** was updated to **4.20.5-44** ([@EbonJaeger](https://github.com/getsolus/packages/commit/806303ce620a3c7f0fb7069de4c0122e73c4117d)). Includes security fixes for [CVE-2026-150246](https://nvd.nist.gov/vuln/detail/CVE-2026-150246).
- **signal-desktop** was updated to **8.38.0-213** ([@clintre](https://github.com/getsolus/packages/commit/806605a1d0936bd1398aa7e89f7b0a65ddd02336)).
- **slick-greeter** was updated to **2.2.13-40** ([@malfisya](https://github.com/getsolus/packages/commit/10f1833e379f11e29238e53f9122b782330ee23a)).
- **soapyrtlsdr** was updated to **0.3.4-7** ([@davidjharder](https://github.com/getsolus/packages/commit/3dd1a769d0b592f66c4c99c894e685b5480d811a)).
- **soapysdr** was updated to **0.9.0-14** ([@davidjharder](https://github.com/getsolus/packages/commit/bb8f3faa79be6336eb9c9b2e30aaae639dded6cc)).
- **solseek** was updated to **1.6.4-60** ([@clintre](https://github.com/getsolus/packages/commit/c1da80e7f7feeb0ef54798e991678a1117ab0bcb)).
- **solus-kde-splash** was updated to **0.1.2-1** ([@clintre](https://github.com/getsolus/packages/commit/a2be32b9222395e62835cf6007ac7e2234e3bda9)).
- **subliminal** was updated to **2.8.0-14** ([@Staudey](https://github.com/getsolus/packages/commit/30b7854f7b57d590f191b18fdcbfbce3172b1856), [@HarveyDevel](https://github.com/getsolus/packages/commit/28511b221dea0fa71cbfb02091550fc4e33a99b4)).
- **suitesparse** was updated to **7.14.1-14** ([@EbonJaeger](https://github.com/getsolus/packages/commit/36241e2a033d72d8c8e92adf529f9dcb00dbbb82)).
- **suricata** was updated to **8.0.9-32** ([@clintre](https://github.com/getsolus/packages/commit/da4a8ec0dcf85103348ff9b74b0ad8bc8f8e1ef0)).
- **tabularis** was updated to **0.37.0-20** ([@clintre](https://github.com/getsolus/packages/commit/f6819d531108b13504eb18eb047be457590d3840)). Includes security fixes for [GHSA-jf5c-fgwg-wchf](https://github.com/advisories/GHSA-jf5c-fgwg-wchf), [GHSA-37rx-q63x-rqcv](https://github.com/advisories/GHSA-37rx-q63x-rqcv).
- **tailscale** was updated to **1.106.7-76** ([@Jaredy899](https://github.com/getsolus/packages/commit/2d324589df974967daca1c9b0d0a56680e622638), [@Jaredy899](https://github.com/getsolus/packages/commit/1d4629fcae30f4d2f6129b2dc64f0a0240e1b78b)).
- **talloc** was updated to **2.6.0-20** ([@HarveyDevel](https://github.com/getsolus/packages/commit/ca1a5a1e32dfec2e221ba4224ded7540364473b4)). Includes security fixes for [CVE-2026-151236](https://nvd.nist.gov/vuln/detail/CVE-2026-151236).
- **tdb** was updated to **1.4.16-28** ([@EbonJaeger](https://github.com/getsolus/packages/commit/797f77751fdc8c69e218d393e2066b8cd290c9b8)).
- **teeworlds** was updated to **0.7.5-20** ([@davidjharder](https://github.com/getsolus/packages/commit/c96c1a7c6c4bb9d71add54c85cfc5bb80535f3b3)).
- **telegram** was updated to **6.6.2-250** ([@EbonJaeger](https://github.com/getsolus/packages/commit/01deb2c3093b5b2f6668c6d53f77e65335527143)).
- **testdisk** was updated to **7.2-15** ([@HarveyDevel](https://github.com/getsolus/packages/commit/9474828591b71b057ef3947970042c9fba8965dc)).
- **tevent** was updated to **0.17.4-23** ([@HarveyDevel](https://github.com/getsolus/packages/commit/3d9da103c18715ffcdc572949e9210806b6a4732)).
- **thermald** was updated to **2.5.13-26** ([@EbonJaeger](https://github.com/getsolus/packages/commit/a0e42edeb9b9db5db4fd48a8617ada07c2a465d1)).
- **tidal-hifi** was updated to **9.1.0-10** ([@Jaredy899](https://github.com/getsolus/packages/commit/3b125a35b8956c33e6dc6728315bfc5e5dfe8af2)).
- **transmission** was updated to **4.1.5-33** ([@Staudey](https://github.com/getsolus/packages/commit/cddf30701adc279f022bebcc699a685fcf073e80)). Includes security fixes for [GHSA-g78f-m68j-jpcj](https://github.com/advisories/GHSA-g78f-m68j-jpcj), [GHSA-qf4r-2hpj-q78p](https://github.com/advisories/GHSA-qf4r-2hpj-q78p), [GHSA-mg49-3ff7-v2jx](https://github.com/advisories/GHSA-mg49-3ff7-v2jx), [GHSA-mqww-q6jr-6r8w](https://github.com/advisories/GHSA-mqww-q6jr-6r8w), [GHSA-87jf-vg7p-vwjc](https://github.com/advisories/GHSA-87jf-vg7p-vwjc), [GHSA-64w6-85q6-37g8](https://github.com/advisories/GHSA-64w6-85q6-37g8).
- **tree-sitter** was updated to **0.27.3-24** ([@EbonJaeger](https://github.com/getsolus/packages/commit/8a90e45599367aed343dfada47e57d8da709f92c)).
- **uclogic-tools** was updated to **5.0.0-2** ([@davidjharder](https://github.com/getsolus/packages/commit/895c32ca00c583a0ca27005ba8d5e494c79e493f)).
- **udisks** was updated to **2.12.1-36** ([@HarveyDevel](https://github.com/getsolus/packages/commit/0e664c1a29408eee13daa70e41980f7cfb158ab0)). Includes security fixes for [CVE-2026-19567](https://nvd.nist.gov/vuln/detail/CVE-2026-19567).
- **umbriel** was updated to **1.1.0-1** ([@EbonJaeger](https://github.com/getsolus/packages/commit/aba49aa483eac5b322b3b186c633ec93b847cf8f)).
- **unrar** was updated to **7.3.3-57** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3c19080ef1bc8ab10c9bbd37a47d4b6d8c84f882)).
- **unzip** was updated to **6.0-15** ([@joebonrichie](https://github.com/getsolus/packages/commit/de125b1e9830083c42c983dd7a9d450f7eacf3fa)). Includes security fixes for [CVE-2022-0530](https://nvd.nist.gov/vuln/detail/CVE-2022-0530), [CVE-2022-0529](https://nvd.nist.gov/vuln/detail/CVE-2022-0529).
- **upower** was updated to **1.91.6-35** ([@EbonJaeger](https://github.com/getsolus/packages/commit/51b6e90f606c94c6a5ac8bd61a96f9769fb67993), [@EbonJaeger](https://github.com/getsolus/packages/commit/51b6e90f606c94c6a5ac8bd61a96f9769fb67993)).
- **usbguard** was updated to **1.1.4-17** ([@EbonJaeger](https://github.com/getsolus/packages/commit/de2b0e3d86c50f24283cf85253f8c37d9fce7d51)).
- **usdx** was updated to **2026.12.0-31** ([@malfisya](https://github.com/getsolus/packages/commit/d5a3586d5b27c0e55c2c19da5240234beda55305)).
- **v4l2loopback** was updated to **0.15.4-385** ([@HarveyDevel](https://github.com/getsolus/packages/commit/c5135a61ad108ab51c17525cccdd903470012d51), [@HarveyDevel](https://github.com/getsolus/packages/commit/d6bb87a7e217b5fc98648bb2f9879f5044059f5d)).
- **valgrind** was updated to **3.28.1-22** ([@EbonJaeger](https://github.com/getsolus/packages/commit/351b2b303f1feb814b1bc4ec959b1a88fa20624d)).
- **variety** was updated to **0.9.3-48** ([@clintre](https://github.com/getsolus/packages/commit/4f1ad5241801a719d867ae9e900751580f1c6594)). Includes security fixes for [GHSA-37j9-qm7g-29fx](https://github.com/advisories/GHSA-37j9-qm7g-29fx), [GHSA-9qhq-vx7m-88fg](https://github.com/advisories/GHSA-9qhq-vx7m-88fg).
- **vhba-module** was updated to **20260313-343** ([@HarveyDevel](https://github.com/getsolus/packages/commit/909e14ac3242a38fc6857c0e91e697123c08f213), [@HarveyDevel](https://github.com/getsolus/packages/commit/0c1b04cc891aae16c1df29709f18082e4665f06d)).
- **vhs** was updated to **2.0.1-5** ([@Jaredy899](https://github.com/getsolus/packages/commit/99eeaedd1eeb8abf5765626a2d63beca1cb7cc3c)).
- **libwebkit-gtk** was updated to **2.54.5-157** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b9f4a9105e53022b82b14e49618a22c9143cad54)). Includes security fixes for [WSA-2026-0008](https://webkitgtk.org/security/WSA-2026-0008.html).
- **virtualbox** was updated to **7.2.24-430** ([@HarveyDevel](https://github.com/getsolus/packages/commit/4c6cae0074dd5c758e5c64be3f706db81adcd858), [@HarveyDevel](https://github.com/getsolus/packages/commit/d52a699a59d9d653099107c97b0519aa78b03f8a), [@EbonJaeger](https://github.com/getsolus/packages/commit/3494d5ff811f1200ec67b4237e2d68e81c483f0d)).
- **visidata** was updated to **3.5.1-19** ([@Jaredy899](https://github.com/getsolus/packages/commit/70eab55c560ab3f8d0baa92d6058f6dc61198201)).
- **vivaldi-snapshot** was updated to **8.4.4255.6-627** ([@HarveyDevel](https://github.com/getsolus/packages/commit/77c0718802a6ebb981a465a8ed0df509257e02f8), [@HarveyDevel](https://github.com/getsolus/packages/commit/12cef6aafd69f2674799f4f67be8f683a28c624d)).
- **vivaldi-stable** was updated to **8.3.4191.64-393** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f4f1dd382ada0ab400805c80a7407f67737ba71d)).
- **vlc** was updated to **3.0.24-208** ([@clintre](https://github.com/getsolus/packages/commit/f2ee98f56a1e82f312a479d6b904713f4a426637), [@EbonJaeger](https://github.com/getsolus/packages/commit/cd0ee68d4946c44bdc37ca09ec056c1f1d619079)).
- **vscode** was updated to **1.151.0-280** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b88a418c04048f121e2b797c846b52bdb91173fd)).
- **warpinator** was updated to **2.0.10-13** ([@malfisya](https://github.com/getsolus/packages/commit/73bb5b69b5c3961e87ca2c90b6132347bd6e3862), [@malfisya](https://github.com/getsolus/packages/commit/3f1eae9e7476c78407f5a7e7fae3fce3897ccf53)).
- **warzone2100** was updated to **4.7.0-45** ([@EbonJaeger](https://github.com/getsolus/packages/commit/3d2702995a3727356255ca4e6b34fadd78bbebf6)).
- **weechat** was updated to **4.10.6-117** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f8cb6a25740a2f8cc81b97611a713285017eb130)).
- **wget** was updated to **2.3.0-40** ([@davidjharder](https://github.com/getsolus/packages/commit/a34c24cf85a5f53aeb89cdaaca322211016c3195)).
- **wlroots** was updated to **0.20.3-30** ([@EbonJaeger](https://github.com/getsolus/packages/commit/f46d7336ce99ae77156e7d86fa6e4de9ff4649b5)).
- **workrave** was updated to **1.11.6-21** ([@malfisya](https://github.com/getsolus/packages/commit/9cbf6cd8ae176976a48019cc93f1665a92071db0)).
- **wxmaxima** was updated to **26.12.1-44** ([@malfisya](https://github.com/getsolus/packages/commit/e46dc264935752fdb24b02336f72edd42a4c9dbf), [@malfisya](https://github.com/getsolus/packages/commit/0e40e31cca47993b4f6b4563ecd13acff7b58225)).
- **xapian-core** was updated to **2.2.1-14** ([@EbonJaeger](https://github.com/getsolus/packages/commit/52b0fbdd27d3f44279f3ca5bb5d518b2d20e086a)).
- **xapp** was updated to **3.4.4-18** ([@malfisya](https://github.com/getsolus/packages/commit/6d2b8b009ef49c0c40d4334d1d9cd83766b2956b)).
- **xarchiver** was updated to **0.5.4.27-4** ([@malfisya](https://github.com/getsolus/packages/commit/c78ced9f2cd9474b2e92b44d92a8cf98edc21a10)).
- **xdg-desktop-portal-umbriel** was updated to **1.1.0-1** ([@EbonJaeger](https://github.com/getsolus/packages/commit/4fa966ed523c02dca195fc02d1b32fe0bfc2f0fb)).
- **xed** was updated to **3.9.4-12** ([@malfisya](https://github.com/getsolus/packages/commit/655487ebda2810a7ea06e890e6f96865871237f1)).
- **xone** was updated to **0.5.8-155** ([@HarveyDevel](https://github.com/getsolus/packages/commit/b031ba83acf00a88796084337d52eceaff18a6fc), [@HarveyDevel](https://github.com/getsolus/packages/commit/b8dbe98f9d9bdd2cb4fb3ad9ffa5a1b6335ee34b)).
- **xprintidle** was updated to **0.4.0-5** ([@davidjharder](https://github.com/getsolus/packages/commit/edc210d871f2aac57fb44a1501940aced0b3db65)).
- **xreader** was updated to **4.6.12-11** ([@malfisya](https://github.com/getsolus/packages/commit/2752878d0a411d112cd5bf1489a0c46457b940f9)).
- **xrt** was updated to **2.21.75-5** ([@EbonJaeger](https://github.com/getsolus/packages/commit/ca427a7caa830412c527103c003c04152895bc5e)).
- **xviewer** was updated to **3.4.20-10** ([@malfisya](https://github.com/getsolus/packages/commit/b6c6e1968ff8bf6a919a930ed160621dae35d2a7)).
- **xviewer-plugins** was updated to **3.4.5-7** ([@malfisya](https://github.com/getsolus/packages/commit/543e28299d340599f6c705050347afa0386872f5)).
- **yacreader** was updated to **10.6.0-21** ([@malfisya](https://github.com/getsolus/packages/commit/65289c593c2f89ea45123a47c149ccc11e394c86)).
- **yaru-theme** was updated to **27.04.0-30** ([@Leniwcowaty](https://github.com/getsolus/packages/commit/7726a853ae830a776b6d8c6e44d4e1579603705f)).
- **yq** was updated to **4.55.1-48** ([@malfisya](https://github.com/getsolus/packages/commit/e52a046706d1a35d0d1a4033eb60a18afc8680a5)).
- **yt-dlp** was updated to **2026.12.12-279** ([@HarveyDevel](https://github.com/getsolus/packages/commit/8723d2fb956c82b4e24058d144e9fddc3c3103fd)).
- **zed** was updated to **1.33.0-172** ([@clintre](https://github.com/getsolus/packages/commit/8d25f398e21122cbf22fb5bf13f1786947511f76)). Includes security fixes for [CVE-2026-44464](https://nvd.nist.gov/vuln/detail/CVE-2026-44464).
- **zenergy** was updated to **1.0.3-74** ([@HarveyDevel](https://github.com/getsolus/packages/commit/f283b8f8605eeea4067b0088aba53f199e1b5e31), [@HarveyDevel](https://github.com/getsolus/packages/commit/e5222b351a0779c22e717a6cf2f25a9fe50c3ff5)).
- **zig** was updated to **0.17.1-21** ([@Jaredy899](https://github.com/getsolus/packages/commit/eadec4104d59d3b2fcfae9e81a894852882645b1)).
- **zulip-desktop** was updated to **5.14.3-8** ([@Jaredy899](https://github.com/getsolus/packages/commit/7f1caf58ada0ece1951e84f513651aa1b45c676b)).
- **zxcvbn-c** was updated to **2.7-1** ([@malfisya](https://github.com/getsolus/packages/commit/2a1f26b7dc005ccc3aa639a34a02d63ef4bd0f9b)).
- **zxing-cpp** was updated to **3.2.2-11** ([@EbonJaeger](https://github.com/getsolus/packages/commit/c58f9a86935a5206ddf9a70597f9f022f447fbb7), [@EbonJaeger](https://github.com/getsolus/packages/commit/c58f9a86935a5206ddf9a70597f9f022f447fbb7)).

{{</ details >}}

## Closing

Come to our forum to discuss this week's updates. The link is in the navigation bar at the top of the site.

For the list of currently known issues, see the [dedicated thread](https://discuss.getsol.us/d/12616-known-issues-49) for it. If you begin experiencing a bug, please look for an issue on [our issue tracker](https://github.com/getsolus/packages/issues), and open a new one if one does not exist.

That’s all for this week, folks! We'll be here same time, same place next week for another roundup of the news!
