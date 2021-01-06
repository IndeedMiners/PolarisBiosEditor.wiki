## What GPUs can you mod with PBE
<details>
<summary>What GPUs can you mod with PBE - click to expand</summary>

* You can mod pretty much **99% of AMD GPUs with Polaris architecture**.
* That means **RX460, RX470, RX480, RX550, RX560, RX570, RX580, RX590**
* With 2GB, 4GB or 8GB memory, there are some with 16GB that aren't supported ([https://github.com/IndeedMiners/PolarisBiosEditor/issues/10](https://github.com/IndeedMiners/PolarisBiosEditor/issues/10))
</details>

## Can you mod RX5700, RX6700, RX6800, Vega etc?
<details>
<summary>Can you mod RX5700, RX6700, RX6800, Vega etc? - click to expand</summary>

**NOPE**
</details>

## How to save bios from your GPU card
<details>
<summary>How to save bios from your GPU card - click to expand</summary>

1. Download the latest ATIWinflash and run it as Administrator - [https://www.techpowerup.com/download/ati-atiflash/](https://www.techpowerup.com/download/ati-atiflash/)
1. Pick your card and save the bios with (*.rom)
<img src="https://i.imgur.com/Gjw1znA.png" width=50%>
**Always keep your stock bios file saved!**
</details>

## How to mod bios with PolarisBiosEditor
<details>
<summary>How to mod bios with PolarisBiosEditor - click to expand</summary>

1. Download the latest version of PBE or build on your own - [https://github.com/IndeedMiners/PolarisBiosEditor/releases](https://github.com/IndeedMiners/PolarisBiosEditor/releases)
1. Start the Polarisbioseditor.exe
1. <img src="https://i.imgur.com/aXtivFW.png" width=50%>
1. Click on "OPEN BIOS" and find your save bios from ATIFLASH
1. Once you load the bios you can simply hit the "ONE CLICK TIMING PATCH" button. It will apply appropriate timings for your GPU card or ask if you want this timing or not. If it ask for timing to be applied or not, I suggest you to click on "Yes" and try mining with that. If the performance of the card is not as expected, then load the stock bios again and instead of clicking on "Yes" when it ask click on "No" and it will apply second timing.
1. After that you can save your modded bios file. **Never overwrite your stock bios file! Always keep your stock bios file saved!**
1. This is pretty much everything you need to do in PBE. You can change clocks and voltages, but you can do that in Afterburner or other utilities.

### If you want better and faster timings with automatic overclocking and undervolting features you need PBE 3 PRO
[https://mining-bios.eu/product/polaris-bios-editor-3-pro-pbe-3-pro-performance-timings/](https://mining-bios.eu/product/polaris-bios-editor-3-pro-pbe-3-pro-performance-timings/)

**I do not recommend changing voltages from dynamical values (65286) to static values (950)**
</details>

## How to flash modded bios to your GPU
<details>
<summary>How to flash modded bios to your GPU- click to expand</summary>

1. Run the latest ATIWinflash as Administrator
1. Pick your card
1. Load bios
1. Click program. Your PC will freeze for few seconds so patiently wait!
1. It's recommended to wipe drivers with DDU (with reboot), you may do it even twice - [https://www.guru3d.com/files-details/display-driver-uninstaller-download.html](https://www.guru3d.com/files-details/display-driver-uninstaller-download.html)
1. After reboot install the latest AMD drivers or drivers recommended by the miner you use. **Do not install those old (2017) Blockchain drivers!**
1. You will probably need apply ATI Pixel Patch, rename the file to "atikmdag-patcher-bios.exe" first to only patch signature - [https://www.monitortests.com/forum/Thread-AMD-ATI-Pixel-Clock-Patcher](https://www.monitortests.com/forum/Thread-AMD-ATI-Pixel-Clock-Patcher)
1. Switch cards to compute workload - [https://www.amd.com/en/support/kb/faq/dh-024](https://www.amd.com/en/support/kb/faq/dh-024)
1. Reboot
1. Make sure you don't have any OC enabled, run all cards witch stock values and start miner to see if it's working good
1. After that you can start to tweak core and memory clocks also voltages

</details>

## My card is unstable when mining
<details>
<summary>My card is unstable when mining - click to expand</summary>

1. You probably have too high memory clocks
1. If you use Windows, simply download HWINFO and check if your card has memory errors - [https://www.hwinfo.com/download/](https://www.hwinfo.com/download/)
1. <img src="https://i.imgur.com/AKK2rWc.jpg" width=50%>
</details>
