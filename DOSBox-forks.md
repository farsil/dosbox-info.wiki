# Introduction

DOSBox forks are sorted into four categories:

* Active - the project had commit activity in the past 12 months
* Dormant - the project had no commit activity for 1 to 2 years
* Dead - the project had no commit activity for over 2 years
* No status - no status assigned or status unclear

and two types:

* bold font - primarily functional enhancements
* regular font - primarily adaptations for a specific platform or application

## Active

* [DOSBox Staging](https://www.dosbox-staging.org/) ([GitHub](https://github.com/dosbox-staging/dosbox-staging)) ![Commit Activity](https://img.shields.io/github/commit-activity/y/dosbox-staging/dosbox-staging?style=social)
* [DOSBox-X](https://dosbox-x.com/) ([GitHub](https://github.com/joncampbell123/dosbox-x)) ![Commit Activity](https://img.shields.io/github/commit-activity/y/joncampbell123/dosbox-x?style=social)
*     [DOSBox Pure](https://web.archive.org/web/20260213091301/https://github.com/schellingb/dosbox-pure) - schellingb's RetroArch core
*     [js-dos](https://web.archive.org/web/20260213091301/https://github.com/caiiiycuk/js-dos) - WebAssembly and pure JS versions of DOSBox and DOSBox-X
*     [DOSVAXJ3](https://web.archive.org/web/20260213091301/https://www.nanshiki.co.jp/software/dosvaxj3.html) ([Github](https://web.archive.org/web/20260213091301/https://github.com/nanshiki/DOSVAXJ3) , [Github SDL](https://web.archive.org/web/20260213091301/https://github.com/nanshiki/SDL-IM-plus) ) - Japanese systems, derivative of DOSVAX, most of the DOSVAX/J3 additions are also ported to DOSBox-X (list of [differences](https://web.archive.org/web/20260213091301/https://www.nanshiki.co.jp/software/dosboxdiff.html)).
*     [DOSee](https://web.archive.org/web/20260213091301/https://github.com/bengarrett/DOSee) - fork of Internet Archive [The Emularity](https://web.archive.org/web/20260213091301/https://github.com/db48x/emularity) that uses EM-DOSBox JavaScript port of DOSBox. DOSee is considered feature complete. A fork is recommended for any new features.
*     [dosbox-core](https://web.archive.org/web/20260213091301/https://github.com/realnc/dosbox-core) - realnc's RetroArch core
*     [DOSBox Wii](https://web.archive.org/web/20260213091301/https://github.com/dborth/dosbox-wii) - Nintendo Wii port
*     [DOSVAX](https://web.archive.org/web/20260213091301/http://radioc.web.fc2.com/soflib/dosvax/dosvax.htm) ([Github](https://web.archive.org/web/20260213091301/https://github.com/akmed772/dosvax)) - Japanese AX emulation, authors recommend using DOSVAXJ3
*     [DOSBox](https://web.archive.org/web/20260213091301/https://www.dosbox.com/) ([SourceForge](https://web.archive.org/web/20260213091301/https://sourceforge.net/projects/dosbox/), Github mirrors [here](https://web.archive.org/web/20260213091301/https://github.com/jwilk-mirrors/dosbox) and [here](https://web.archive.org/web/20260213091301/https://github.com/countingpine/dosbox-svn), 3rd party [binary builds](https://web.archive.org/web/20260213091301/http://www.emucr.com/search/label/DOSBox))
*     [MaddTheSane/Boxer](https://web.archive.org/web/20260213091301/https://github.com/MaddTheSane/Boxer) - frontend for macOS, uses DOSBox Staging as the backend
*     [DOSBOX-CRT-WIDESCREEN](https://web.archive.org/web/20260213091301/https://nukekangaroo.itch.io/dosbox-crt-widescreen) ([Github](https://web.archive.org/web/20260213091301/https://github.com/NukeKangaroo/dosbox-crt-widescreen)) - widescreen version of DOSBOX-CRT
*     [MartyShepard/DOSBox-Optionals](https://web.archive.org/web/20260213091301/https://github.com/MartyShepard/DOSBox-Optionals) (discussions at [Vogons](https://web.archive.org/web/20260213091301/https://www.vogons.org/viewtopic.php?p=628750#p628750), [Raysworld](https://web.archive.org/web/20260213091301/https://cgboard.raysworld.ch/showthread.php?tid=25892))- DOSBox with [special features and patches](https://web.archive.org/web/20260213091301/https://github.com/MartyShepard/DOSBox-Optionals/issues/24) like ECE
*     2025-05-16 [DOSBOX-CRT](https://web.archive.org/web/20260213091301/https://mattiasgustavsson.itch.io/dosbox-crt) ([Github](https://web.archive.org/web/20260213091301/https://github.com/mattiasgustavsson/dosbox-crt)) - custom CRT shader
*     2025-04-19 [DOSBox Staging Rendition](https://web.archive.org/web/20260213091301/https://sourceforge.net/projects/dosbox-staging-rendition/) (together with [DosClient](https://web.archive.org/web/20260213091301/https://sourceforge.net/projects/dosbox-rendition/) and [RReady](https://web.archive.org/web/20260213091301/https://sourceforge.net/projects/rready-speedy3d-for-dosbox/)) - fork supporting Speedy3D and RRedline APIs ([discussion](https://web.archive.org/web/20260213091301/https://github.com/dosbox-staging/dosbox-staging/discussions/3156))
*     2025-08-06 [iDOS](https://web.archive.org/web/20260213091301/https://litchie.com/dospad) ([App Store](https://web.archive.org/web/20260213091301/https://apps.apple.com/us/app/idos-3/id1580768213), [GitHub](https://web.archive.org/web/20260213091301/https://github.com/litchie/dospad)) - iOS port
*     2025-04-04 [dosbox-patched](https://web.archive.org/web/20260213091301/https://code.launchpad.net/~i30817/+archive/dosbox-patched) - i30817 Personal Package Archive (PPA) of DOSBox + patches for MT-32, >2GB images (for Win95), Glide emulation, GL shaders, scripts 'dosboxmount' and 'copy-on-write-drive' that mount a writeable overlay for read-only directories and show a list of ready to play dosbox conf files from scanning that overlay filesystem for those files.
*     2025-07-18 [DOSBox-X-App](https://web.archive.org/web/20260213091301/https://mendelson.org/dosboxapp.html) - a slightly customized version of DOSBox-X, combined with external programs and commands that make it easy to print and create PDFs from DOS applications.
*     2025-07-18 [DOSBoxWP](https://web.archive.org/web/20260213091301/https://mendelson.org/wpdos/dosboxwp.html)/[vDosWP](https://web.archive.org/web/20260213091301/https://mendelson.org/wpdos/vdoswp.html) - DOSBox-X/vDos forks customized for use with WordPerfect
*     2025-05-01 [vDos](https://web.archive.org/web/20260213091301/https://www.vdos.info/) ([changelog](https://web.archive.org/web/20260213091301/https://github.com/joncampbell123/dosbox-x/discussions/5807)) - focuses exclusively on serious end-user programs, printing, clipboard text support, workflow of using DOSBox programs together with regular host apps; versions prior to 2015.11.01 available to download; base source code for newer versions available after making a small donation while some code becomes closed-source with nag screens in networked environments unless registered
*     2025-08-25 unnamed Dominus' snapshot ([buildbot](https://web.archive.org/web/20260213091301/https://github.com/DominusExult/buildbot)) - Dominus fixes broken official macOS builds ([.dmg binary](https://web.archive.org/web/20260213091301/https://www.dropbox.com/s/kbrf5elbcu66kst/Dosbox-Snapshot.dmg?dl=1))
*     2025-01-09 [Dosbian](https://web.archive.org/web/20260213091301/https://cmaiolino.wordpress.com/dosbian/) - DOSBox made into a Linux distro for Raspberry Pi (Uses DOSBox Staging as of version 2.5)
*     2025-08-22 [DOSBox RTG](https://web.archive.org/web/20260213091301/https://aminet.net/package/misc/emu/DOSBox_RTG) - Amiga 68k port
*     2024-12-12 [DOSBox](https://web.archive.org/web/20260213091301/https://chrome.google.com/webstore/detail/dosbox/fhiaojggjnioflnbomhlolbdkhnmkojn) - ChromeOS port
*     2025-05-19 [DOSBox](https://web.archive.org/web/20260213091301/https://sourceforge.net/projects/irix-programs/) ([discussion](https://web.archive.org/web/20260213091301/https://www.vogons.org/viewtopic.php?t=105128)) - IRIX port of 0.61 by goon
*     2025-10-26 [Magic Dosbox](https://web.archive.org/web/20260213091301/http://magicbox.imejl.sk/) (Android Play Store [Lite](https://web.archive.org/web/20260213091301/https://play.google.com/store/apps/details?id=bruenor.magicbox.free), [Full](https://web.archive.org/web/20260213091301/https://play.google.com/store/apps/details?id=bruenor.magicbox)) - GPL violator: modified GPL2 sources not public and does not respond to requests

## Dormant

*     2024-06-13 [EM-DOSBox hpvb](https://web.archive.org/web/20260213091301/https://github.com/hpvb/em-dosbox) - fork of dreamlayers EM-DOSBox with [elements from Staging](https://web.archive.org/web/20260213091301/https://github.com/dreamlayers/em-dosbox/issues/68#issuecomment-2166643128)
*     2024-07-02 [Win31DOSBox](https://web.archive.org/web/20260213091301/https://mendelson.org/win31dosbox.html) - DOSBox-X fork customized for use with Windows 3.1x (author recommends using winevdm instead)
*     2024-10-12 [jDosbox GitHub](https://web.archive.org/web/20260213091301/https://github.com/Tennessene/jDOSBox) - Rewrite in Java

## Dead

*     2023 [EM-DOSBox / DOSBox ported to Emscripten](https://web.archive.org/web/20260213091301/https://github.com/dreamlayers/em-dosbox) - heavily used by Internet Archive, [abandoned](https://web.archive.org/web/20260213091301/https://github.com/dreamlayers/em-dosbox/issues/68)
*     2021 [Rewarp](https://web.archive.org/web/20260213091301/https://rewarp.app/) ([GitHub](https://web.archive.org/web/20260213091301/https://github.com/tomas/em-dosbox)) - fork of EM-DOSBox
*     2022 [dosboxrm](https://web.archive.org/web/20260213091301/https://github.com/jrdennisoss/dosboxrm) - ReelMagic Fork of DOSBox (this feature is now supported by DOSBox Staging)
*     2020 [GLDosbox](https://web.archive.org/web/20260213091301/https://github.com/BasFaggingerAuer/dosbox-staging) - early Staging fork, branch of DOSBox 0.74-3 with OpenGL shader support, MT-32 and removed legacy functionality
*     2023 [bladeSk/DOSBox-pixel-perfect](https://web.archive.org/web/20260213091301/https://github.com/bladeSk/DOSBox-pixel-perfect) - DOSBox mod with integer scaling, savestates and VSYNC, archived, author recommends using DOSBox-X
*     2019 [duganchen/dosbox](https://web.archive.org/web/20260213091301/https://github.com/duganchen/dosbox) - fork of DOSBox r4250 enhanced with FluidSynth and OpenGL3 shaders
*     2020 [pierrelouys/dosbox_psp](https://web.archive.org/web/20260213091301/https://github.com/pierrelouys/dosbox_psp) - recovered source code of PSP DOSBox. PSP uses MIPS32 processor.
*     2021 [retro100/dosbox-wii](https://web.archive.org/web/20260213091301/https://github.com/retro100/dosbox-wii) - Maintenance fork, updated against SVN r-4301
*     2019 [aqualung99/dosbox-0.74-ES](https://web.archive.org/web/20260213091301/https://github.com/aqualung99/dosbox-0.74-ES) - port implementing OpenGL ES (!)
*     2022 [DOSBox Daum](https://web.archive.org/web/20260213091301/http://ykhwong.x-y.net/) ([GitHub](https://web.archive.org/web/20260213091301/https://github.com/ykhwong/dosbox-svn-daum)) - very notable fork
*     2017 [DOSBox SDL2](https://web.archive.org/web/20260213091301/https://github.com/meesokim/dosbox-sdl2) - SDL2 + some additional Android work
*     2019 [waltervn/dosbox](https://web.archive.org/web/20260213091301/https://github.com/waltervn/dosbox) - opl3fpga support; relevant repos: [opl3_fpga-apps](https://web.archive.org/web/20260213091301/https://github.com/waltervn/opl3_fpga-apps) , [opl3_fpga](https://web.archive.org/web/20260213091301/https://github.com/gtaylormb/opl3_fpga)
*     2021 [DOSBOX+IDA](https://web.archive.org/web/20260213091301/https://github.com/lab313ru/idados_dosbox) "idados debugger plugin"
*     2015 [gururise/dosbox](https://web.archive.org/web/20260213091301/https://github.com/gururise/dosbox) - source dump of DosBox Turbo
*     2019 [DebugDOSBox](https://web.archive.org/web/20260213091301/https://github.com/Patedam/DebugDosBox) - build that replaces the debugger UI using the ImGui framework and gl3w.
*     2020 [DOSBox](https://web.archive.org/web/20260213091301/http://www.os4depot.net/?function=showfile&file=emulation/computer/dosbox.lha) - AmigaOS 4.0 port
*     2021 [DOSBox/2](https://web.archive.org/web/20260213091301/http://www.joschs-robotics.de/dosbox/dosbox.html) - OS/2 port, author contributed similar changes to DOSBox-X as well
*     2019 [dbDOSv™](https://web.archive.org/web/20260213091301/https://dbdos.com/) - versions 1-7 were based on DOSBox, then switched to vDosPlus ([source](https://web.archive.org/web/20260213091301/https://www.vdos.info/reviews_links.html)); no source code, no releases since 2019
*     2019 [DOSBox-X Emscripten](https://web.archive.org/web/20260213091301/https://github.com/yksoft1/dosbox-x-vanilla-sdl/tree/emscripten)
*     2014 [jDosbox](https://web.archive.org/web/20260213091301/https://sourceforge.net/projects/jdosbox/) - code ported to Java
*     2016 [JsDOSBox](https://web.archive.org/web/20260213091301/https://sourceforge.net/projects/jsdosbox/) - code ported to JavaScript
*     2016 [Boxer](https://web.archive.org/web/20260213091301/http://boxerapp.com/) - for Mac OS X
*     2018 [Megabuild 6b](https://web.archive.org/web/20260213091301/https://ucon64.sourceforge.io/#ucon64misc) - MB6 rebased to newer SVN r4112
*     2010 [UBER BUILD](https://web.archive.org/web/20260213091301/http://www.vogons.org/viewtopic.php?p=193022#193022) - gulikoza's build updated to SVN r3623 and other small fixes
*     2010 [Zirias](https://web.archive.org/web/20260213091301/http://www.vogons.org/viewtopic.php?p=186679#186679) - Debian Linux APT packaged version of DOSBox with Glide
*     2020 [Naclbox](https://web.archive.org/web/20260213091301/http://www.naclbox.com/) ([patch series](https://web.archive.org/web/20260213091301/http://www.naclbox.com/about/thestart)) - Google Chrome Native Client
*     2011 [gulikoza's build](https://web.archive.org/web/20260213091301/http://www.si-gamer.net/gulikoza/) - source of Voodoo patch
*     2004 [DOSXBox](https://web.archive.org/web/20260213091301/https://www.xbox-hq.com/html/modules.php?name=Xbox_Homebrew&op=view&gid=11) - XBox port
*     2013 [DOSBox](https://web.archive.org/web/20260213091301/http://www.slaanesh.net/2013/03/dosbox-074-open-dingux.html) - Dingoo A320 port
*     2018 [Symbian DOSBox](https://web.archive.org/web/20260213091301/http://sourceforge.net/projects/s60dosbox/) - Symbian port
*     2008 [DosBox for the GP2X](https://web.archive.org/web/20260213091301/https://bjimba.blogspot.com/2006/02/dosbox-for-gp2x.html) ([wiki link](https://web.archive.org/web/20260213091301/http://wiki.gp2x.org/articles/d/o/s/DOSBox.html)) - GP2X port
*     2009 [DosBox for GP2x Wiz](https://web.archive.org/web/20260213091301/http://dl.openhandhelds.org/cgi-bin/wiz.cgi?0,0,0,0,72,198) - GP2X Wiz port
*     2012 [Dosbox for GP2x Caanoo](https://web.archive.org/web/20260213091301/http://dl.openhandhelds.org/cgi-bin/caanoo.cgi?0,0,0,0,72,826) - GP2x Caanoo port
*     2018 [vDosPlus](https://web.archive.org/web/20260213091301/http://www.vdosplus.org/) - maintainer shifted development to DOSBox-X and DOSBox Staging
*     2020 DOSBox SVN-lfn ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20210105223911/http://www.columbia.edu/~em36/wpdos/dosbox-vdos-lfn.html), [SourceForge](https://web.archive.org/web/20260213091301/https://sourceforge.net/projects/dosbox-svn-lfn/)) - maintainer merged code and shifted development to DOSBox-X and DOSBox Staging
*     2023 DOSBox ECE ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20240616235522/https://yesterplay.net/dosboxece/), [archive link DE](https://web.archive.org/web/20260213091301/https://blog.elia.myds.me/?page_id=502)) - patch series
*     2012 [AnDOSBox](https://web.archive.org/web/20260213091301/http://sites.google.com/site/andosbox/) ([Play Store archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20250119025915/https://play.google.com/store/apps/details?id=com.locnet.dosbox)) - Android port - ver. 0.74, v1.2.8, 2012-10-18
*     2017 9xbox ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20170611212204/https://sourceforge.net/projects/win9xbox/)) ([discussion](https://web.archive.org/web/20260213091301/https://www.vogons.org/viewtopic.php?t=36310)) - the idea was to create a version of Dosbox which easily handles installing windows 3.11, 95, 98 and possibly ME
*     2010 MegaBuild ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20100219145734/http://home.arcor.de/h-a-l-9000/)) - many features, source code preserved on branch [vogons/hal9k-megabuild6-r3661](https://web.archive.org/web/20260213091301/https://github.com/dosbox-staging/dosbox-staging/tree/vogons/hal9k-megabuild6-r3661)
*     2021 DosBox Turbo ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20210723151227/http://dosboxturbo.priorityencoding.com/), [Play Store archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20240731013215/https://play.google.com/store/apps/details?id=com.fishstix.dosbox)) - Android port - source not public, project does not mention it at all
*     2016 [aDOSBox](https://web.archive.org/web/20260213091301/https://code.google.com/archive/p/adosbox/) ([Play Store archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20161119032145/https://play.google.com/store/apps/details?id=org.hystudio.android.dosbox)) - Android port
*     2015 DOSBOXDC ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20150915150248/http://gpf.dcemu.co.uk/dcdoxbox.shtml)) - Sega Dreamcast port
*     2011 PSP DOSBox ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20110823232539/http://www.pspdosbox.co.uk/index.php)) - Sony PlayStation Portable port
*     2012 DOSBox PPC ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20120426082603/http://n0p.8bit.fm/?DOSBox_PPC)) - PocketPC - Windows Mobile 2003 port
*     2008 DosBox-Addons Moe ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20080321070350/http://garni.ch/dosbox/)) - patches + Linux build; author managed to upstream some changes
*     2011 DosBox 0.61 w/MT-32 Combined Source ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20110707172314/http://www.artworxinn.com/alex/downloads.htm)) - build supporting MT-32 emulation; probably a precursor to Munt (?)
*     2011 DOSBox on IRIX ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20110726052218/http://www.spam-filter.de/dosbox/dosbox_on_irix)) - the only known use of MIPS backend?
*     2014 DOSBox with TCP/IP Networking ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20140419132245/http://www.spam-filter.de/dosbox/dosbox_ne2000)) - old Mac OS X build + HAL's NE2K patch
*     2021 Ldosbox for Android ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20210815081741/https://play.google.com/store/apps/details?id=lb.myapp.ldosbox)) - Android Port - it was updated in 2020, but the author said he probably won't work it further.
*     2014 DOSBox 0.70 optimized for PXA270(iwmmxt) ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20141215235753/http://www.oesf.org/forum/index.php?s=1dec7dd003587d385fbec45efb1ffbaa&showtopic=18415&st=270&p=156742&))
*     2012 rhoenie/Marcus Herbert ([archive link](https://web.archive.org/web/20260213091301/https://web.archive.org/web/20120625225742/http://www.spam-filter.de/bastelstunde)) - Mac OS X G3, G4, G5, x86, NE2k
*     2020 DOSBox Staging - Pyra Port ([dead link](https://web.archive.org/web/20260213091301/https://pyra-handheld.com/repo/apps/38))

## No status
# See also

Equivalent list(s) of old DOSBox wiki [List of SVN Builds](https://web.archive.org/web/20260213091301/https://www.dosbox.com/wiki/SVN_Builds#List_of_SVN_Builds) and [Unofficial ports](https://web.archive.org/web/20260213091301/https://www.dosbox.com/wiki/Unofficial_ports), Vogons [discussion about forks](https://web.archive.org/web/20260213091301/https://www.vogons.org/viewtopic.php?p=1191844#p1191844).