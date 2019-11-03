Commits that have been picked into stable base are marked **bold**:

Following development areas has been identified and tagged to the commits:

[stable] commits integrated to become part of stable_base branch, include lot of ethernet related changes

[HDMI] Major video rework to enable HDMI output #114

[BREAKPOINT] fix/improve CPU breakpoints

[SIDFIXINGS] SID related fixes #112

[FLOPPY2] Support SD mounted D81 and real floppy at the same time (multiple F011 devices)

[MEGAFLOPPY] Support huge D81 images


***
[BREAKPOINT] commit e1a95777056f9a06b8887441b9adc1780dc76b38
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Nov 1 21:45:51 2019 +1030

    fix simulation under ghdl

[HDMI] commit 36cd88c698e8c7dcb7d2bc1781825d7ff3143dc7
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Nov 1 21:06:28 2019 +1030

    debug lack of video output

[BREAKPOINT] commit 1843bf2847abd3e0ed31f9c8441d49713582f407
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Nov 1 21:06:19 2019 +1030

    more work on porting new monitor to vhdl

[BREAKPOINT] commit 2a3c1b17ad0310526a4166e20e4b7ff2ef13b0ed
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Oct 31 21:16:47 2019 +1030

    convert more verilog to vhdl

[BREAKPOINT] commit 123fee1a2bbaa3a92130c37212642f353f6b46cf
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Oct 31 20:56:25 2019 +1030

    begin converting new monitor to VHDL for easiler simulation

[BREAKPOINT] commit 9af497fc3e6fcaa3a4bfd738dacaec900dffa712
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Oct 31 20:56:04 2019 +1030

    rename read and write signals to vhdl-safe names

[BREAKPOINT] commit 913f12a85eb9e185961c6c5eaf5d632b48cf7abf
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Oct 31 20:03:29 2019 +1030

    try to disable broken hardware breakpoints

[BREAKPOINT] commit 666e4679e7e4182acccc13a413fd23da96dd9bce
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Oct 31 16:27:35 2019 +1030

    breakpoint trigger off by default on start-up

[BREAKPOINT] commit 14312e76d991cbee78082fbf31379fa58d1b4fd1
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Wed Oct 30 22:19:25 2019 +1030

    fix possible problem in hardware breakpoint control

[BREAKPOINT] commit 0d994d40f267402e52ab2bd0a37457e72b431a3e
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Wed Oct 30 21:29:31 2019 +1030

    try to fix CPU hardware breakpoints

[SIDFIXINGS] commit bd8b17cb77061be505f849bd92fef3983c3a9694
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Wed Oct 30 20:12:51 2019 +1030

    add missing sid_coeffs_mux file to nexys4ddr-widget target

[SIDFIXINGS] commit e98d6c4f25fceb14ba8bf7dd20c177f98b4bffcf
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Oct 29 18:42:56 2019 +1030

    fix more errors with shared SID coeff table

[SIDFIXINGS] commit 2802af1a3d909c1859d713ea71808b027299568f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Oct 29 18:38:46 2019 +1030

    case needs end case, not end if

[SIDFIXINGS] commit 4809a36e477f7e7e104b555bf4e84758c6d00163
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Oct 29 18:35:16 2019 +1030

    add missing end if

[SIDFIXINGS] commit 2273162e9cd1000873f8084b9c27a76a2e1875ae
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 28 21:55:51 2019 +1030

    remove duplicate port map (

[SIDFIXINGS] commit fd9f7d26cba8a2d2227197864aa546d6ddb28f36
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 28 21:54:30 2019 +1030

    fix more errors

[SIDFIXINGS] commit 3aee7a136dc87ac40b17be97c02319acafe2a734
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 28 21:50:52 2019 +1030

    fix more errors

[SIDFIXINGS] commit 9de02b9a59d86aa70bfff5c63ecf2b2ce27f7f99
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 28 21:29:33 2019 +1030

    fix missing end entity

[SIDFIXINGS] commit b3b58166892f3c0b613517c1e3564adb0e09d531
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 28 21:25:30 2019 +1030

    add missing end entity

[SIDFIXINGS] commit e485d0f1edf86fec68436b9cfc782ec0ef7bbee4
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 28 21:19:20 2019 +1030

    add missing source file

[SIDFIXINGS] commit eb2670c8fef46b45d3404b1fe913ab76fad40b0c
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 28 21:18:06 2019 +1030

    share SID coefficient table among all SID instances.

[SIDFIXINGS] commit 70f339747116953edf9957684fdf519804248565
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 26 10:49:22 2019 +1030

    go back to 2 sids, due to lack of BRAMs

[SIDFIXINGS] commit a67e9f8e7bc4306012aabf929f9ddbb9e337762b
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 26 06:14:05 2019 +1030

    disable 4th SID to free up a BRAM

[SIDFIXINGS] commit 119d0cf8628d754817e5d745f1745e30fbcbb9ba
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 26 05:51:39 2019 +1030

    fix combining SID pairs

[stable] commit 2c92d9c09ccce48172cca4ca5fa64660de2f14c3
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 26 05:48:07 2019 +1030

    fix bug in IO mode 2 key gating logic

[SIDFIXINGS] commit c756398a8e14c3c480eadba9421f9f8caf61330e
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 26 05:22:44 2019 +1030

    fix silly typo

[stable] commit 9ca06618413772ee202538684d2946eda2b6f055
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 26 05:15:33 2019 +1030

    update iomap.txt

[stable] commit 466675e19809bbd580c7d12be0a060e1d9a30b47
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 26 05:15:11 2019 +1030

    update VIC-IV auto-documentation lines

[SIDFIXINGS] commit b297f9c01157dc7b7eb79ff20a4b6471a6e909b7
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 26 05:14:49 2019 +1030

    try implenting 4SID in response to request from Camelot

[stable] commit 2f533630b7fc624bab45f4f33a43ac0b5f328db9
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 16:05:30 2019 -0700

    use unused fourth IO mode to make it easier to map the ethernet frame buffer

[stable] commit 7c295cd2ce00e93aa3743adcc27431a3c5976053
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 15:42:30 2019 -0700

    fix two ethernet documentation lines

[stable] commit b2e2e2ae00d79fabb09d439bb3393f51b96f7a3f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 15:29:29 2019 -0700

    complete documentation of ethernet command resigter magic values

[BREAKPOINT] commit 7f9a49cb1d96b8a9efdaf65cdce6d0ba246d4893
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 13:00:35 2019 -0700

    try to fix multiple driver problem

[BREAKPOINT] commit 9d6640a5b552d39a86f27a97cad01fa022173a8f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 12:31:52 2019 -0700

    add missing definition for request_monitor_halt for uart_monitor wrapper

[BREAKPOINT] commit 6414029b6a2b2be7e637cd1454dc068441161e97
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 12:29:28 2019 -0700

    fix more type casts

[BREAKPOINT] commit 631053487c54ade06b7142da3c7eaeb22f286482
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 12:27:18 2019 -0700

    use correct type casts

[BREAKPOINT] commit 3362670b5fe148534e7889bb8aa289f0ba2231da
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 12:23:26 2019 -0700

    (hopefully) make CPU instigated breakpoints work

[BREAKPOINT] commit 38b6927a8cf15b77e5d34e6a84f1e2494023ffd9
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 12:16:10 2019 -0700

    plumb new CPU breakpoint halt request line into the uart monitor

[stable] commit 95459a19e611d24e01b02427b2950c11cd28ddca
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 12:15:58 2019 -0700

    why does this keep changing?

[stable] commit fa472b615ca0128af194e8e3f4ebc0dcb4e9d6a2
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 12:09:07 2019 -0700

    begin reworking auto-documentation of ethernet commands

[BREAKPOINT] commit cb458cd8713798a0b0ee444e1c721b6c539c5e46
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 12:07:56 2019 -0700

    begin implementing new CPU breakpoint mechanism.

[stable] commit 1ce15bd7f8dbde9a4c73516892f1628c41aebb91
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 21 08:01:35 2019 -0700

    implement switching between 1kb and 2kb ethernet frames for debug streams

[HDMI] commit d0f70b61616365fe33edbf826361281e37c904f2
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Oct 18 09:54:44 2019 -0700****

    fix more errors and clean out some deprecated signals

[HDMI] commit b0ab2a39563025eb2c623eb2dbc6058120e6caf7
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Oct 18 09:51:39 2019 -0700

    fix a typo in signal name

[HDMI] commit 18e33e02da02a8f2546a3bd50d3f589315ef552c
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Oct 18 09:30:49 2019 -0700

    add missing signals

[HDMI] commit e2c76140c3bcef02f21887c144040638e9964952
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Oct 18 09:25:52 2019 -0700

    begin implementing fall-back VGA-compatible(ish) mode

[FLOPPY2] commit 41d33a862d90de57b971f43544e048d6913865fb
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Oct 17 09:08:58 2019 +1030

    begin adding support for using real floppy drive as 2nd 1565

[MEGAFLOPPY] commit 3bab7ec3e852b497698c4e894235478dbfa2a112
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 21:15:47 2019 +1030

    fix field width when setting disk image offsets

[MEGAFLOPPY] commit b0ed8d7701aa60df860074d743c1946dab651fd4
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 21:10:56 2019 +1030

    fix another typo

[MEGAFLOPPY] commit d52085b5dcc0c6758ed8ef697f7f70f18d7454c5
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 21:09:36 2019 +1030

    fix typo in meega floppy signal names

[MEGAFLOPPY] commit 81c284ca81d01acc8379a12f1b14d405eff9f596
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 21:07:39 2019 +1030

    fix error in MEGAfloppy detection

[MEGAFLOPPY] commit 3aa6e40a645afdc7911b85a81adc57b3a844eec9
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 21:06:17 2019 +1030

    correct size of MEGAfloppies to 64MiB.

[MEGAFLOPPY] commit 86b8cc440b90ce394f38e532905e43e878d3302b
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 21:00:19 2019 +1030

    make MEGAfloppies 32MB instead of 16MiB.

[stable] commit a6a0cf110263d12229aaba2f7e4c890a0ef26054
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 20:45:47 2019 +1030

    update iomap.txt

[stable] commit 9a02aac5c2c68d745083c7fe7104cdaf1b70986a
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 20:45:41 2019 +1030

    update auto docs

[MEGAFLOPPY] commit 50ffe37e9fe85a3f87a706796b96e8118fae13d9
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Oct 14 20:45:12 2019 +1030

    add support for 16MiB "MEGA floppies" with 256 tracks and 256 sectors.

[stable] commit 7da2949ebeed53a2c1613847b11d4d18de03986b
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Oct 13 13:35:54 2019 +1030

    update auto doc to make table fit on page in user guide

[stable] commit c64f89610b19c5203f6e30487f1e58ce9e3df428
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 12 23:41:03 2019 +1030

    update auto-doc lines for ethernet controller

[stable] commit 0acdcd4f06654d84874b54fa15626362844167d3
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Oct 12 10:04:47 2019 +1030

    correct documentation of $D6E0.6

[stable] commit 455171c5c948d1309761524473ea22b1de65cf26
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Oct 3 06:33:22 2019 +0930

    found inverted "clearing" of f_wgate line #110

[stable] commit 05630b3c3cae39ed400852054a84dc8a7f54b9e4
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 29 15:02:51 2019 +0930

    add missing dependency on version.asm for HYPPO.BIN

[HDMI] commit ac0cad49384d2bedbc3e925f58bd4a079fccf94b
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 29 15:01:01 2019 +0930

    try to fix pixel output during HSYNC bug

[HDMI] commit f98218e278983465a15efedffb045ac496a07c5f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Wed Sep 25 20:54:23 2019 +0930

    try to fix VIC-IV char/sprite/bitplane fetch logic with new video modes

[HDMI] commit 05f3dbd1f18b41ef3c84d5888d7e4b3dec726cd8
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Wed Sep 25 20:03:56 2019 +0930

    debug blank display with real targets and new video driver.

[HDMI] commit d812dd58a3c5f3f983eb57ef04d81c335bdf57d1
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Wed Sep 25 20:03:44 2019 +0930

    fix synthesis error with new video driver

[HDMI] commit bbab36bd159cf25e0b31dd59c508f731212b64f0
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Wed Sep 25 16:11:29 2019 +0930

    move megaphone and mega65 targets to new video driver stuff

[HDMI] commit 2759a80de0af76dd7cb49bda9af0aea5a2d72bc5
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Wed Sep 25 14:56:14 2019 +0930

    begin adapting mega65 machine to use modified pixel driver setup

[stable] commit af5130de3febdb46b7026b648cd1096291958447
Merge: 771bca1e 6d328f83
Author: gardners <paul@servalproject.org>
Date:   Sun Sep 29 15:00:27 2019 +0930

    Merge pull request #109 from andrewoesten/feature/hyppo-kickass-port-on-development
    
    Hyppo KickAssembler port

[stable] commit 6d328f839aab6c09d948447c90bb5c58b79e6454
Author: André Wösten <andre@woesten.com>
Date:   Sat Sep 28 23:17:52 2019 +0200

    feat(hyppo): port to kickass on development branch

[HDMI] commit 771bca1e11be9dc8acc74aca95c2fa2b47b8a9b5
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Sep 24 23:28:42 2019 +0930

    get video frames in 576p PAL/NTSC pretty much right

[HDMI] commit bbefac9a793c977d59fb38c2442aa23ed2285e08
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Sep 24 21:46:49 2019 +0930

    begin simplifying frame generator and pixel driver to use new clock relationships

[HDMI] commit 3d91a35343a83941b72b4c0596fce99fb68354e3
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 23:52:05 2019 +0930

    try to debug pixel writing

[HDMI] commit 0d9335e985f6d7d26005c586128a6b6c664b22b3
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 23:51:01 2019 +0930

    more work shifting to native 27MHz video output clock.

[HDMI] commit 89bac9d8567b30306983cfc4fb35afc957492371
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 22:50:53 2019 +0930

    fix synthesis error

[HDMI] commit 2d1ae5c629c5ceabb662a07da9bbcc102f655068
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 22:44:20 2019 +0930

    use only 27MHz pixel clock in frame generator

[HDMI] commit 783c3bc0576ad6404eaaf486db0feabe85be271f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 22:28:35 2019 +0930

    fix synthesis errors

[HDMI] commit 08a55f4135f564d0353b472234330d36486fd67e
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 22:12:41 2019 +0930

    begin replacing FIFO with a simple raster buffer in pixel_driver

[HDMI] commit 83d22dac2d7f51dd90ab7525dec80934d0d0fad5
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 21:57:41 2019 +0930

    further tweaking the display position

[HDMI] commit a69327e4900ea51a18861db9a6447acc1ca761d2
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 21:50:34 2019 +0930

    fix HSYNC position for 50Hz mode

[HDMI] commit e7f5c79e35a1a2cdc308d6f5642a8eebf58d324e
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 21:43:02 2019 +0930

    make PAL and NTSC video modes more closely match official mode lines

[HDMI] commit f48fb9309ac0063e76515aa88b9500ed95f52674
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 21:35:21 2019 +0930

    try to synchronise green pattern to frame output

[HDMI] commit 52320557036526af01c284e768761e797950e1da
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 21:30:12 2019 +0930

    try to use exactly 720x480 60Hz

[HDMI] commit 9cdaf506a08eef6bc33aaef1270e8a2a7150c4c7
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 21:21:56 2019 +0930

    begin refactoring pixel_driver to use explicit pixel numbers

[stable] commit 5de44217c144cd57adb0a628c88bc166c24e34c7
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Mon Sep 23 15:34:48 2019 +0930

    add joystick driven pointer for i2c status program

[HDMI] commit e322fe23d3620d2ff02bd1e747f34b03254385e2
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 23:26:54 2019 +0930

    begin reworking mega65r2 target to use HDMI video modes

[HDMI] commit dd071f0458d9c0ad8353dca6191ae9d887cea83b
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 22:26:41 2019 +0930

    first cut at moving to HDMI compatible video modes.

[HDMI] commit aa44b56dcc4602bcd0c8fa69134d763847ab198f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 22:11:35 2019 +0930

    move to HDMI / 27MHz pixel clock video modes in clock generation

[HDMI] commit a0bc6b29b57f649208f886c6dea9eb550ab96d1d
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 01:08:52 2019 +0930

    fix problems with 60Hz video mode on route towards using 27MHz PAL/NTSC modes

[HDMI] commit cdcb66a5c47edb67894efe721620cd951767ed67
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 00:35:10 2019 +0930

    and really fix it

[HDMI] commit 843ec846a76b0331df3fa8cc6e04481b97d85553
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 00:32:42 2019 +0930

    fix problems with last commmit

[HDMI] commit c63ddd3f5067b2eb1bf6d80eecd54783bef635d3
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 00:30:07 2019 +0930

    try to use HDMI PAL/NTSC video modes more correctly.

[HDMI] commit 9c2e8cb46d0c9bf87e6e5c69b7d2a9db44990fd1
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 00:29:48 2019 +0930

    play around with vertical raster bars

[stable] commit 4d394acfe6bc69a6da2f2a6b10d60cea7d14afbb
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sun Sep 22 00:29:37 2019 +0930

    run etherload at 40mhz

[HDMI] commit 9238544ec08521ca209bb62141c8269a231e8b37
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Sep 21 23:55:24 2019 +0930

    move HSYNC pulses to end of raster lines

[stable] commit f5ca67264b5730e5c3bf398cbf509e43dbe8f28d
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Sep 21 22:29:23 2019 +0930

    fix typo with fast key.

[stable] commit 22b50191327e6351e2ec73e23e6ebb27f9766ceb
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Sep 21 22:09:49 2019 +0930

    implement holding CAPS LOCK down to momentarily force CPU to 40MHz

[stable] commit 490054f886bd6b523019956c302db098366413dc
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Sep 21 21:43:53 2019 +0930

    use new ethernet buffer handling logic

[stable] commit 691cc97fd4bb00bd80cb7d8cb29a1150b77082cc
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Sep 21 21:43:22 2019 +0930

    move internal 1541 drive emulation memory mapping so that it doesn't clash with ethernet buffer

[stable] commit 99a507b5afe2171bf52348abe782dced4bdbbff1
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Sep 21 21:07:26 2019 +0930

    fix ethertest to support new buffer flip logic

[stable] commit 6be099f883aaea3a3800a507a7762d2bb5059d96
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Sep 20 23:36:59 2019 +0930

    provide bit to indicate when ethernet RX buffers need rotating

[stable] commit 52eedcaf8e67f90090e40e2cb0b9969e8c16950e
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Sep 20 22:19:25 2019 +0930

    add test program for ethernet MDIO interface

[stable] commit d1f1ed899d194045adbc7af26fe53cf0a9a70a35
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Sep 20 22:08:02 2019 +0930

    try to fix stuck eth_mdio line

[stable] commit 2189635fece9a0437175edb922c4381066c10268
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Sep 20 21:36:41 2019 +0930

    fix ethernet clock for N4DDR target (40->50MHz)

[stable] commit 7e591b60228224cbab7aea03fab84037dc3e7c75
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Sep 20 21:20:26 2019 +0930

    revert incorrect fix for N4DDR keyboard input

[stable] commit 5496a0b21bc34336ecce579cb470a857088b17f7
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Sep 20 20:21:07 2019 +0930

    try to fix n4ddr board keyboard problem

**[stable] commit 301bf74d6d5be17f426cebcba0422d6baee3e4ed**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Sep 20 16:16:41 2019 +0930**

    **fix some synthesis errors for n4ddr target**

**[stable] commit 232afe2700bcbef04e4dd5a2e1e473806bc6d495**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Sep 20 10:24:40 2019 +0930**

    **fix stupid error #104**

**[stable] commit 81a22daf2eb3b21e230e6441409fecc06009721c**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Sep 20 10:20:16 2019 +0930**

    **Fix CIA timer b counting modes #104**

**[stable] commit 3c94ce620dc93bb196573dd1e4b27d36ec57b8bc**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Sep 20 09:35:52 2019 +0930**

    **actually turn floppy motor on**

**[stable] commit 02b76ea6bfb737c37209b212afa3f0388b18e0e9**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Sep 20 09:30:30 2019 +0930**

    **add simple floppy status diagnostic program.**

**[stable] commit 1608ce1838ec02f4d9b0f62810e8705f07972431**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Sep 20 09:30:15 2019 +0930**

    **add volume wheels and touch status to i2cstatus display**

**[stable] commit 3d1ba5db86564da1237131426bdd724ec10814dc**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Wed Sep 18 16:23:16 2019 +0930**

    **add missing file**

**[stable] commit 80b69fa366fa85acc72108432efcba9c6bfc30c9**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 16 21:58:51 2019 +0930**

    **fix more errors with volume knob plumbing**

**[stable] commit 19fce0e1f09e8713bc6ddabcb0b6fc3770501840**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 16 21:51:28 2019 +0930**

    **fix more errors**

**[stable] commit accf39aa986b14b032e0e8ebaf289f31b2105fb0**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 16 21:46:43 2019 +0930**

    **fix various problems with volume knobs**

**[stable] commit 10f626721257d42b881eee30e588dcb59539d839**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 16 21:36:46 2019 +0930**

    **plumb volume knob levels into audio mixer and LCD PWM generator**

**[stable] commit 54f8d4c0819eb5c55eafa5cce3a4012402de216b**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 16 17:30:07 2019 +0930**

    **begin creating smoothed ADC readings from I2C wrapper**

**[stable] commit 2679af53da9c3cd88b5b4503ad7c1cdeed7146ed**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 16 11:47:38 2019 +0930**

    **add missing power_down plumbing**

**[stable] commit 0d0f37e2f7382e65bc96768b57d9e5b765b0204f**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 16 11:42:23 2019 +0930**

    **work on MEGAphone r2, including power down control**

**[stable] commit 0e9929b52b4bcc34e2f3f1d6b00582e076f35b54**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Thu Sep 12 22:14:58 2019 +0930**

    **fix error in supported hardware list**

**[stable] commit 4778dfa8583df1ef9c56a70202455051572d8927**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Thu Sep 12 10:13:57 2019 +0930**

    **update supported hardware**

**[stable] commit 7408d734352ca68d62ef901f7e17bd33808834b8**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Tue Sep 10 11:01:59 2019 +0930**

    **fix documentation of SPL**

**[stable] commit 1565e355e5ee0914b83885aebb47d6ac4d1521d2**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 9 19:59:20 2019 +0930**

    **try to fix buffered UART RX buffer empty flag handling**

**[stable] commit 94a61c40668ea5c7ad659a6d4fd2eeed4659a855**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 9 12:17:04 2019 +0930**

    **remove debug output**

**[stable] commit 372b9334b49193c304a801fb106b897e454f5fd6**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Mon Sep 9 12:15:29 2019 +0930**

    **add test program for pulseoximeter on buffered uart**

**[stable] commit 85449bfc9b50e9b8922e496855e237914a0f5f94**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Thu Sep 5 07:07:42 2019 +0930**

    **Make 32-bit ADC and SBC use C flag. Issue #96**

**[stable] commit 9159db49a02d8551b1b8aac76b57e9fb2efc05d5**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Tue Aug 27 20:39:50 2019 +0200**

    **try reducing bit stream load rate from 66 to 33 for Nexys4DDR+widget board**

**[stable] commit 1fda5a822bcddb692bbdd2892b8ecada882ec3e5**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Aug 16 06:42:41 2019 +0930**

    **remove duplicated initialisation**

**[stable] commit ba578f2ff430c68fc792305ffcca68d63850b058**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Aug 2 06:19:22 2019 +0930**

    **add missing generic values for target selection**

**[stable] commit 6bf8f09d291e8d685b6d5d282ff6db4344a8bac3**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Aug 2 05:18:07 2019 +0930**

    **add missing enum definition for more targets.**

**[stable] commit 4f596f96e9b06a66805d42efba29d3a0990e5e78**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Thu Aug 1 07:31:25 2019 +0930**

    **Fix issues #94 and #95**

**[stable] commit 9869fea227c89380d4789de8ec7e4b1ce729665d**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Wed Jul 31 09:13:10 2019 +0930**

    **include module for target enum**

**[stable] commit bd0829e558daf51d707bf9f23c0f9e8b61db47af**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Sat Jul 13 21:08:39 2019 +0930**

    **make M65 target required for machine.vhdl. set target in M65R1 and megaphone r1 targets**

**[stable] commit ce3f37378f5a4ee628961e89e95e8a9bc73941ba**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Sat Jul 13 21:08:31 2019 +0930**

    **a little more work on GIF parser**

**[stable] commit a8a9116a83500841be3ab6417d5c3a6bd82eed46**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Sat Jul 13 20:25:03 2019 +0930**

    **fix hyper_xface reference**

**[stable] commit d40f71f4feb9d9e6d352a1c00d807ff0a9c1f805**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Sat Jul 13 20:23:35 2019 +0930**

    **add missing hyperram component to megaphoner1 target**

**[stable] commit a02268a71de115aca2b5406cc7fb570396fa0df3**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 12 17:04:48 2019 +0930**

    **add missing hyperram signals for megaphonee target**

**[stable] commit af77838db1a887902e86135cd0231d4473b100f8**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 12 16:24:22 2019 +0930**

    **add reset line to hyperram interface in megaphone r1 target**

**[stable] commit 7f6a0a1227678bec68c429b5d72f703dd1179c4d**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 12 15:50:51 2019 +0930**

    **and lack of CS1 for hyperram...**

**[stable] commit 99e30686d65a64aa785c08f6407a584984cb6b99**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 12 15:49:17 2019 +0930**

    **fix hyperram lack of negative clock**

**[stable] commit 6913ebee6b50e8b7b510c3531be2da413169a46f**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 12 15:46:12 2019 +0930**

    **plumb signals to modem 1 (nearest edge of PCB) for megaphone r1**

[HDMI] commit fe9d917ab0ac0fd8d33ad91684c5413e59d528dc
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Jul 12 10:00:20 2019 +0930

    and yet more horizontal position fine-tuning.

[HDMI] commit 55dba043752d0b567afa7ab92917847d412b589f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Jul 12 06:11:25 2019 +0930

    more fine adjusting horizontal position

[HDMI] commit 98e791bd6f72cc51bd92233d41fd099bacc28c7e
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Jul 12 02:34:05 2019 +0930

    shift screen a little to the left.

[HDMI] commit 75c3cec857dd762a5d5f5109f4b80b991f1f5acf
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Jul 12 00:23:03 2019 +0930

    shift 60hz display down somewhat.

[HDMI] commit 956822afa64a52a1f3f1ec9ee970319c6feff4e9
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Jul 12 00:11:54 2019 +0930

    get rid of black line in vsync and simplify.

[HDMI] commit d141e74bbe490678ce2779078e303c77f6fd1185
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 23:01:05 2019 +0930

    try to shove screen left a bit to correct centreing.

[HDMI] commit f87a9c81788266cbe0b2aa21830fac0c9e493792
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 22:59:21 2019 +0930

    fix right border position for 40 column mode.

[HDMI] commit 4b1695b78d1bc1184463297c46c8358a36ee2eee
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 22:12:54 2019 +0930

    don't make 40 column border start earlier than 80 column one

[HDMI] commit ae55fb266f7710fbbb3ecd0732087a22de11865e
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 22:10:21 2019 +0930

    move 50hz char display up a bit.

[HDMI] commit 41efc70b9b4e57bf2e0236c713d00c0f29f05d0d
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 21:38:11 2019 +0930

    try to get rid of horizontal line at bottom of 60hz screen

[HDMI] commit 98cacf8cfb021d76744ebc5f0cbeb014f356343e
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 21:37:14 2019 +0930

    correct position of char display in 40 column mode: move right one pixel.

[HDMI] commit 69f1f2c7b5590f8fdb8ea1d0408542d9c1a63df8
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 20:30:54 2019 +0930

    more finetuning frame positions.

[HDMI] commit 241afa4040f9347ec6e25aa3bfa3b92865ccf266
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 19:43:33 2019 +0930

    further tweaking video mode parameters.

[HDMI] commit c85b9734684210b8d8312c43331ccc28bcde1c7d
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 11:27:24 2019 +0930

    add missing signal

**[stable] commit 653a3ec54012b4b160cb86f89195a47d63bf3843**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Thu Jul 11 11:27:05 2019 +0930**

    **allow more time with reset low on cart port.**

**[stable] commit 5f25f3acabee9e38a4d8e02a340bd8e83df0121d**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Thu Jul 11 11:26:31 2019 +0930**

    **don't probe $DF00 on startup (only was needed for R1 PCB)**

[HDMI] commit 5d36a20519df566e5d6d45ec1faf6d6ac15b9d44
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Thu Jul 11 11:25:54 2019 +0930

    adjust frame positions for 50 and 60hz video modes.

[HDMI] commit 39eb11af7cfd35c8874e949b4ee6142a4e9ee992
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Jul 9 23:16:06 2019 +0930

    fix some problems with phi2 generation

[HDMI] commit c1a79a2fde330b4b1667fb2040e26d637c869c83
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Jul 9 22:56:50 2019 +0930

    add 40mhz clock inputs to pixel driver

[HDMI] commit 06bfeccebfc6413c8d25e20f1f661410566de2e5
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Jul 9 22:46:40 2019 +0930

    begin implementing phi2 clock pulse output from video frame generator.

[HDMI] commit 08168339c4acca1407c66b2aad90a6e2f6367691
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Jul 9 22:19:41 2019 +0930

    fix display height for PAL and NTSC

[HDMI] commit c52a38dcce5e1feb0102a690e8965295d441d80a
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Jul 9 21:59:25 2019 +0930

    try 640x480 60Hz NTSC simulation mode with more exact timing.

[HDMI] commit 3d929cb91da97986e3202d7fb167b5ef08337d5f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Jul 9 21:22:56 2019 +0930

    try to match PAL and NTSC video modes more closely.

[HDMI] commit 4462924e8ae4f6ff50c372c3d7e740216adf4f52
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Jul 9 21:21:23 2019 +0930

    correct end of chargen delay to 3 raster lines

[HDMI] commit 73ddb43962f91b1ccc7db06184996362817b214d
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Tue Jul 9 20:51:56 2019 +0930

    make chargen end raster delay counter variable via $D07D for debugging.

[HDMI] commit a8a8731f98c4c78c952a9f2fd02df9190e69f0ad
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Jul 6 01:14:26 2019 +0930

    try to fix erasure of last physical raster of chargen

[HDMI] commit 58418087d132d3c9d560f5c4a48ad14318574518
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Sat Jul 6 00:29:29 2019 +0930

    fix number of displayed rows of text

[HDMI] commit c308a1a50263b01777e5f6963e5c944eebcae61f
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Jul 5 22:52:01 2019 +0930

    make $D07B effective for limiting number of char rows displayed

[HDMI] commit 76496406e58668fa00cc6b9781c22c384803c6f8
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Jul 5 22:47:52 2019 +0930

    begin implmenting limiting number of text lines displayed

**[stable] commit ca29e84d67ea7af5023974919b448226d5a8cf34**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 5 22:16:33 2019 +0930**

    **count /EXROM and /GAME transitions also**

[HDMI] commit 01994698ca6ecf6d495c43a1f978dedbb4820c11
Author: Paul Gardner-Stephen <paul@servalproject.org>
Date:   Fri Jul 5 22:01:48 2019 +0930

    add video output to test target.

**[stable] commit 9b0542f10f079e458f7efa8421dcf966aefbc712**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 5 21:09:16 2019 +0930**

    **enable cartridge-initiated IRQ and NMI and count DMAs**

**[stable] commit 2d6dee5ff8e2ed3049f4134e815db1eb6c17c7e2**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 5 20:37:22 2019 +0930**

    **update freeze menu.**

**[stable] commit 8bc6c2cb02a02e797bff97110fa9f6c5a34f3819**
**Author: Paul Gardner-Stephen <paul@servalproject.org>**
**Date:   Fri Jul 5 04:30:18 2019 +0930**

    **implement fake reset sequence to cartridge port.**

