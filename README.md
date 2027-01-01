# PC Deal Tracker 🖥️

A Python project that checks Australian prices for the parts in my next gaming
PC **twice a day** (7:37am and 7:37pm Brisbane time), using GitHub Actions. It looks at:

- **[StaticICE](https://www.staticice.com.au)** - a price-comparison site covering ~15 stores
  (PC Case Gear, Scorptec, Umart, MSY, JB Hi-Fi, Computer & Parts Land, JW Computers,
  CCPU, Computer Alliance, PLE, I-Tech, MegaBuy...)
- **[Mwave](https://www.mwave.com.au)** - checked directly, since it isn't on StaticICE
- **[OzBargain](https://www.ozbargain.com.au)** - community-posted deals from the last 30 days

✅ = at or below my target price · 🟢 in stock · 🟡 pre-order · 🔴 out of stock · ⚪ store doesn't say

## Today's prices

<!-- PRICES:START -->
_Last checked: 2027-01-01 12:05 (Brisbane time) · Sources: StaticICE (~15 stores), Mwave, OzBargain_

### Summary

| | Part | Best price | Target | Deal? | Store |
|---|---|---:|---:|:---:|---|
| <img src="https://cdn.shopify.com/s/files/1/0708/6633/7923/files/xfx_amd_radeon_rx_9070xt_swift_triple_fan_gaming_edition_16gb_gddr6_video_card_ac87627_35009.jpg?v=1787748341" width="40"> | [RX 9070 XT](#rx-9070-xt) | **$1,227** | $1,099 | — | SkyComp Technology |
| <img src="https://www.mwave.com.au/cdn/shop/files/msi_geforce_rtx_5070_ti_mlg_edition_oc_16gb_gddr7_video_card_ac92600_42512.jpg?v=1793160643" width="40"> | [RTX 5070 Ti](#rtx-5070-ti) | **$1,799** | $1,199 | — | Mwave Australia |
| <img src="https://www.mwave.com.au/cdn/shop/files/palit_geforce_rtx_5080_infinity_3_16gb_video_card_ac98937_47714.jpg?v=1787798052" width="40"> | [RTX 5080](#rtx-5080) | **$2,795** | $1,799 | — | Austin Computers |
| <img src="https://cdn.shopify.com/s/files/1/0708/6633/7923/files/inno3d_geforce_rtx_5090_x3_oc_32gb_gddr7_video_card_ac83010_42691.jpg?v=1787797064" width="40"> | [RTX 5090](#rtx-5090) | **$7,999** | $4,200 | — | PCDIY |
| <img src="https://assets.msy.com.au/newsite/images/202411/goods_img/AMD-CPU-AMD-Ryzen-7-9800X3D-8-Core-AM5-5-2GHz-CPU-Processor-100-100001084WOF-2.jpg" width="40"> | [Ryzen 7 9800X3D](#ryzen-7-9800x3d) | **$595** | $549 | — | CCPU Computers |
| <img src="https://www.mwave.com.au/cdn/shop/files/amd_ryzen_7_9850x3d_am5_56ghz_cpu_processor_ac94847_33169.jpg?v=1787795180" width="40"> | [Ryzen 7 9850X3D](#ryzen-7-9850x3d) | **$675** | $699 | ✅ | CCPU Computers |
| <img src="https://assets.msy.com.au/newsite/images/202503/goods_img/AMD-CPU-AMD-Ryzen-9-9950X3D-16-Core-AM5-5-7GHz-CPU-Processor-100-100000719WOF-2.jpg" width="40"> | [Ryzen 9 9950X3D](#ryzen-9-9950x3d) | **$935** | $899 | — | MSY |
| <img src="https://assets.umart.com.au/newsite/images/202307/goods_img/Corsair-32GB-2x16GB-CMK32GX5M2B6000C30-Vengeance-6000MHz-CL30-DDR5-RAM-3.jpg" width="40"> | [DDR5 32GB (2x16GB) 6000MHz CL30](#ddr5-32gb-2x16gb-6000mhz-cl30) | **$359** | $349 | — | Computer & Parts Land |
| <img src="https://www.mwave.com.au/cdn/shop/files/adata_xpg_lancer_rgb_64gb_2_x_32gb_ddr5_6000mhz_memory_black_ac61075_45786.jpg?v=1787744427" width="40"> | [DDR5 64GB (2x32GB) 6000MHz CL30](#ddr5-64gb-2x32gb-6000mhz-cl30) | **$959** | $899 | — | Computer & Parts Land |
| <img src="https://assets.umart.com.au/newsite/images/202508/goods_img/SSD-Hard-Drives-Transcend-2TB-TS2TMTE260S-NVMe-PCIe-Gen5-M-2-2280-SSD-5.jpg" width="40"> | [2TB NVMe SSD](#2tb-nvme-ssd) | **$226.70** | $219 | — | Computer & Parts Land |
| <img src="https://www.mwave.com.au/cdn/shop/files/hp_fx700_4tb_pcie_gen_4x4_nvme_m2_2280_ssd_ac78281_69915.jpg?v=1787746077" width="40"> | [4TB NVMe SSD](#4tb-nvme-ssd) | **$449** | $429 | — | Computer & Parts Land |
| <img src="https://www.mwave.com.au/cdn/shop/files/lexar_nm790_8tb_pcie_40_nvme_m2_ssd_lnm790x008trnnnu_ac80859_85102.jpg?v=1787786209" width="40"> | [8TB NVMe SSD](#8tb-nvme-ssd) | **$1,799** | $1,199 | — | Scorptec |

## Graphics cards

### RX 9070 XT
Target: **$1,099**

![Price history for RX 9070 XT](charts/rx-9070-xt.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| 🎮 | **$1,227** | SkyComp Technology | 1. [(R907XGAMING-OC-ICE-16GD) Radeon Rx 9070 Xt Gaming Oc Ice 16g- 512 M …](https://www.skycomp.com.au/catalog/product/view/id/1115519/s/radeon-rx-9070-xt-gaming-oc-ice-16g-512-m-x32-gddr6-hdmi-gold-paltedx2-dp-gold-paltedx2wf3xpsu850-tgp-424real-1115519/category/31/) | ⚪ check site |
| 🎮 | **$1,302** | SkyComp Technology | 2. [(11348-03-20G(RX9070XT-PULSE-16G)) Sapphire Pulse Amd Radeon Rx 9070 …](https://www.skycomp.com.au/catalog/product/view/id/1115552/s/sapphire-pulse-amd-radeon-rx-9070-xt-gaming-16gb-dual-hdmi-dual-dp-1115552/category/31/)<br><sub>Also: [$1,430 CCPU Computers](https://www.ccpu.com.au/product/sapphire-pulse-radeon-rx-9070-xt-gaming-16gb-11348-03-20g/) · [$1,449 Scorptec](https://www.scorptec.com.au/product/graphics-cards/amd/116940-11348-03-20g)</sub> | 🟢 in stock |
| 🎮 | **$1,324** | SkyComp Technology | 3. [(11348-02-20G(RX9070XT-PURE-16G)) Sapphire Pure Amd Radeon Rx 9070 Xt…](https://www.skycomp.com.au/catalog/product/view/id/1122492/s/sapphire-pure-amd-radeon-rx-9070-xt-gaming-oc-16gb-dual-hdmi-dual-dp-1122492/category/31/)<br><sub>Also: [$1,490 CCPU Computers](https://www.ccpu.com.au/product/sapphire-pure-redeon-rx-9070-xt-gaming-oc-16gb-11348-02-20g-white/)</sub> | 🟢 in stock |
| 🎮 | **$1,349** | Scorptec | 4. [[RX9070XT 16GB-A] PowerColor Reaper Radeon RX 9070 XT 16GB-A, 16GB GD…](https://www.scorptec.com.au/product/graphics-cards/amd/115802-rx9070xt-16gb-a) | ⚪ check site |
| 🎮 | **$1,379** | SkyComp Technology | 5. [(11348-01-20G) Sapphire Nitro+ Amd Radeon Rx 9070 Xt Gaming Oc 16gb D…](https://www.skycomp.com.au/catalog/product/view/id/1096668/s/sapphire-nitro-amd-radeon-rx-9070-xt-gaming-oc-16gb-dual-hdmi-dual-dp-11348-01-20g-1096668/category/31/) | 🟢 in stock |

<details>
<summary>OzBargain deal history, last 12 months (31)</summary>

- 26 Dec · $1,349 · Shopping Express · [XFX Swift Radeon RX 9070 XT Triple Fan Gaming Edition 16GB GDDR6 Graphics Card $1,349 + Free Shippi…](https://www.ozbargain.com.au/node/990519) (expired)
- 23 Nov · $1,349 · Scorptec · [ASRock Radeon RX 9070 XT Taichi 16GB OC Video Card $1349 + Delivery ($0 to Metro/ C&C) @ Scorptec](https://www.ozbargain.com.au/node/985081) (expired)
- 18 Sep · $999 · Centre Com · [Sapphire Pulse Radeon RX 9070 XT 16GB GDDR6 Graphics Card $999 Delivered ($0 VIC, QLD, NSW C&C/ in-…](https://www.ozbargain.com.au/node/975577) (expired)
- 18 Jul · $929 · Mwave · [Sapphire Radeon RX 9070 XT PURE 16GB Video Card $929 Delivered / NSW C&C @ Mwave](https://www.ozbargain.com.au/node/968322) (expired)
- 07 Jul · $869 · KS Computer Amazon AU · [[Prime] XFX Mercury AMD Radeon RX 9070XT OC Magnetic Air Edition GPU $869 Delivered @ KS Computer A…](https://www.ozbargain.com.au/node/966535) (expired)
- 29 Jun · $854.05 · Mwave · [Gigabyte Radeon RX 9070 XT GAMING OC 16GB GDDR6 Video Card $854.05 Delivered ($0 NSW C&C) @ Mwave](https://www.ozbargain.com.au/node/965531) (expired)
- 20 Jun · $900 · Mwave · [XFX Mercury Radeon RX9070 XT OC Gaming Edition 16GB GDDR6 Video Card $900 + Delivery ($0 to Metro/ …](https://www.ozbargain.com.au/node/964343) (expired)
- 01 Jun · $809.10 · Computer Alliance eBay · [XFX RX 9070 XT Swift Triple Fan 16GB GDDR6 Graphics Card $809.10 Delivered @ Computer Alliance eBay](https://www.ozbargain.com.au/node/961459) (expired)
- 25 May · $854.05 · Mwave · [AMD Radeon RX 9070 XT 16GB GDDR6 GPU: XFX Swift Triple Fan Gaming Edition $854.05, Sapphire Pulse $…](https://www.ozbargain.com.au/node/960519) (expired)
- 25 Apr · $845 · Shopping Express · [XFX Swift Radeon RX 9070 XT Triple Fan Gaming Edition Graphics Card $845 + Shipping @ Shopping Expr…](https://www.ozbargain.com.au/node/956878) (expired)
- 31 Mar · $998 · All Needs Computers · [XFX Mercury AMD Radeon RX 9070 XT OC Magnetic Air Edition RGB 16GB GDDR6 Black $998 + Delivery ($0 …](https://www.ozbargain.com.au/node/953978) (expired)
- 29 Mar · $899 · Computer Alliance · [Gigabyte Radeon RX 9070 XT Gaming OC 16GB GPU $899 + Delivery @ Computer Alliance](https://www.ozbargain.com.au/node/953793) (expired)
- 28 Mar · $999 · Umart · [Sapphire Radeon RX 9070 XT Pure Gaming 16GB OC Graphics Card $999 + Delivery ($0 C&C / in-Store) @ …](https://www.ozbargain.com.au/node/953723) (expired)
- 20 Mar · $839 · Mwave · [Sapphire RX 9070 XT Pulse Gaming 16GB OC $839 + Del (Exp), XFX RX 9070 XT Swift Triple Fan Gaming E…](https://www.ozbargain.com.au/node/952783) (expired)
- 19 Mar · $829.60 · Centre Com eBay · [[Afterpay] PowerColor Radeon Reaper RX 9070 XT 16GB GDDR6 Graphics Card $829.60 Delivered @ Centre …](https://www.ozbargain.com.au/node/952499) (expired)
- 15 Mar · $899 · Umart · [Gigabyte Radeon RX 9070 XT Gaming OC Ice 16GB Graphics Card $899 + Delivery ($0 C&C) @ Umart](https://www.ozbargain.com.au/node/951788) (expired)
- 14 Mar · $869 · Mwave · [XFX AMD Radeon RX 9070 XT Swift Triple Fan Gaming Edition 16GB GDDR6 GPU $869 Delivered @ Mwave](https://www.ozbargain.com.au/node/951718) (expired)
- 11 Mar · $877.50 · Smart Home Store eBay · [Gigabyte Radeon RX 9070 XT GAMING OC 16GB GPU $877.50 Delivered @ Smart Home Store eBay](https://www.ozbargain.com.au/node/951337) (expired)
- 05 Mar · $879 · Centre Com · [PowerColor Radeon Reaper RX 9070 XT 16GB GDDR6 Graphics Card $879 Delivered ($874 Elite Club Signup…](https://www.ozbargain.com.au/node/950501) (expired)
- 04 Mar · $899 · Centre Com · [XFX Swift AMD Radeon RX 9070 XT Triple Fan Gaming Edition 16GB GPU $899 Delivered / VIC/NSW/QLD/SA …](https://www.ozbargain.com.au/node/950323) (expired)
- 04 Mar · $901.55 · PC Case Gear · [5% off Graphics Cards (e.g. PowerColor 9070 XT Reaper $901.55 delivered) @ PC Case Gear](https://www.ozbargain.com.au/node/950408) (expired)
- 04 Mar · $899 · Mwave · [XFX AMD Radeon RX 9070 XT Swift Triple Fan Gaming Edition 16GB GDDR6 GPU $899 Delivered @ Mwave](https://www.ozbargain.com.au/node/950412) (expired)
- 04 Mar · $889 · Umart · [Sapphire Radeon RX 9070 XT Pulse Gaming 16GB OC Graphics Card $889 + Delivery ($0 C&C) @ Umart](https://www.ozbargain.com.au/node/950419) (expired)
- 28 Feb · $901.55 · PC Case Gear · [5% off Graphics Cards (e.g. PowerColor 9070 XT Reaper $901.55 Delivered / VIC C&C) @ PC Case Gear](https://www.ozbargain.com.au/node/949801) (expired)
- 27 Feb · $949 · Centre Com · [Powercolor Hellhound AMD Radeon RX 9070 XT 16GB GDDR6 GPU $949 Delivered / C&C / in-Store @ Centre …](https://www.ozbargain.com.au/node/949745) (expired)
- 26 Feb · $934.15 · Good Games Pavilion eBay · [XFX Swift AMD Radeon RX 9070 XT 16GB GDDR6 Graphics Card $934.15 ($912.17 eBay Plus) Delivered @ Go…](https://www.ozbargain.com.au/node/949662) (expired)
- 21 Feb · $949 · Centre Com · [PowerColor Radeon Reaper RX 9070 XT 16GB Graphics Card $949 Delivered / C&C / in-Store @ Centre Com](https://www.ozbargain.com.au/node/949063) (expired)
- 20 Feb · $959 · PC Case Gear · [ASRock Radeon RX 9070 XT Challenger 16GB GDDR6 Graphics Card $959 Delivered / VIC C&C / in-Store @ …](https://www.ozbargain.com.au/node/948949) (expired)
- 20 Feb · $949 · PC Case Gear · [PowerColor Radeon RX 9070 XT Reaper 16GB Graphics Card $949 Delivered / VIC C&C / in-Store @ PC Cas…](https://www.ozbargain.com.au/node/948983) (expired)
- 02 Feb · $944 · Centre Com · [PowerColor Radeon Reaper RX 9070 XT GPU $944 Delivered ($0 C&C/ in-Store) @ Centre Com](https://www.ozbargain.com.au/node/946534) (expired)
- 01 Jan · $989 · Centre Com · [Powercolor Hellhound AMD Radeon RX 9070 XT 16GB GDDR6 GPU $989 Delivered ($0 C&C/ in-Store) @ Centr…](https://www.ozbargain.com.au/node/942740) (expired)

</details>

### RTX 5070 Ti
Target: **$1,199**

![Price history for RTX 5070 Ti](charts/rtx-5070-ti.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| <img src="https://www.mwave.com.au/cdn/shop/files/msi_geforce_rtx_5070_ti_mlg_edition_oc_16gb_gddr7_video_card_ac92600_42512.jpg?v=1793160643" width="60"> | **$1,799** | Mwave Australia | 1. [MSI GeForce RTX 5070 Ti MLG EDITION OC 16GB GDDR7 Video Card](https://www.mwave.com.au/products/msi-geforce-rtx-5070-ti-mlg-edition-oc-16gb-gddr7-video-card-ac92600?variant=68125599137923&currency=AUD) | ⚪ check site |
| <img src="https://cdn.shopify.com/s/files/1/0708/6633/7923/files/gigabyte_geforce_rtx_5070_ti_windforce_oc_sff_16gb_video_card_ac82566_45253.jpg?v=1787796655" width="60"> | **$2,199** | Mwave | 2. [Gigabyte GeForce RTX 5070 Ti WINDFORCE OC 16GB Video Card](https://www.mwave.com.au/products/gigabyte-geforce-rtx-5070-ti-windforce-oc-16gb-video-card-ac82566) | 🟢 in stock |
| <img src="https://cdn.shopify.com/s/files/1/0708/6633/7923/files/gigabyte_geforce_rtx_5070_ti_gaming_oc_16gb_video_card_ac82565_41890.jpg?v=1787796650" width="60"> | **$2,249** | Mwave | 3. [Gigabyte GeForce RTX 5070 Ti GAMING OC 16GB Video Card](https://www.mwave.com.au/products/gigabyte-geforce-rtx-5070-ti-gaming-oc-16gb-video-card-ac82565) | 🟢 in stock |
| <img src="https://cdn.shopify.com/s/files/1/0708/6633/7923/files/gigabyte_geforce_rtx_5070_ti_eagle_oc_ice_sff_16gb_video_card_ac82613_26124.jpg?v=1787796646" width="60"> | **$2,249** | Mwave | 4. [Gigabyte GeForce RTX 5070 Ti EAGLE OC ICE 16GB Video Card](https://www.mwave.com.au/products/gigabyte-geforce-rtx-5070-ti-eagle-oc-ice-16gb-video-card-ac82613) | 🟢 in stock |
| <img src="https://cdn.shopify.com/s/files/1/0708/6633/7923/files/msi_geforce_rtx_5070_ti_ventus_3x_oc_16gb_video_card_ac82567_67718.jpg?v=1787797754" width="60"> | **$2,333.16** | Mwave | 5. [MSI GeForce RTX 5070 Ti VENTUS 3X OC 16GB Video Card](https://www.mwave.com.au/products/msi-geforce-rtx-5070-ti-ventus-3x-oc-16gb-video-card-ac82567) | 🟢 in stock |

<details>
<summary>OzBargain deal history, last 12 months (6)</summary>

- 26 Dec · $1,899 · Shopping Express · [Palit GeForce RTX 5070 Ti GamingPro-S 16GB GDDR7 Graphics Card $1,899 + Free Shipping @ Shopping Ex…](https://www.ozbargain.com.au/node/990483) (expired)
- 11 Nov · $1,441 · Centre Com · [MSI GeForce RTX 5070 Ti 16G VENTUS 3X PZ OC Graphics Card $1,441 Delivered / VIC, QLD C&C @ Centre …](https://www.ozbargain.com.au/node/982611) (expired)
- 16 Oct · $1,449 · Umart · [PNY GeForce RTX 5070 Ti ARGB Triple Fan Plus OC 16G Graphics Card $1,449 + Delivery ($0 C&C) @ Umart](https://www.ozbargain.com.au/node/979226) (expired)
- 11 Jun · $1,149 · Shopping Express · [MSI GeForce RTX 5070 Ti 16G Shadow 3X OC 16GB GDDR7 Graphics Card $1,149 Delivered @ Shopping Expre…](https://www.ozbargain.com.au/node/963007) (expired)
- 24 May · $1,269 · Umart / MSY · [MAXSUN iCraft GeForce RTX 5070 Ti OC 16GB Graphics Card $1269 + Delivery ($0 C&C) @ Umart / MSY](https://www.ozbargain.com.au/node/960410) (expired)
- 02 Feb · $1,262 · Centre Com · [Zotac Gaming GeForce RTX 5070 Ti Solid SFF OC GPU $1262 Delivered ($0 C&C/ in-Store) @ Centre Com](https://www.ozbargain.com.au/node/946535) (expired)

</details>

### RTX 5080
Target: **$1,799**

![Price history for RTX 5080](charts/rtx-5080.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| 🎮 | **$2,795** | Austin Computers | 1. [MSI GeForce RTX 5080 16G VENTUS 3X OC Gaming Graphics Card](https://www.austin.net.au/products/msi-geforce-rtx-5080-16g-ventus-3x-oc-gaming-graphics-card) | ⚪ check site |
| 🎮 | **$2,999** | Scorptec | 2. [[NE75080019T2-GB2031Y] Palit GeForce RTX 5080 GamingPro V1, 16GB](https://www.scorptec.com.au/product/graphics-cards/nvidia/118318-ne75080019t2-gb2031y) | ⚪ check site |
| 🎮 | **$3,030** | CCPU Computers | 3. [Palit NE75080019T2-GB2035S RTX 5080 Infinity 3 16GB](https://www.ccpu.com.au/product/palit-ne75080019t2-gb2035s-rtx-5080-infinity-3-16gb-ne75080019t2-35/)<br><sub>Also: [$3,049 Scorptec](https://www.scorptec.com.au/product/graphics-cards/nvidia/126954-ne75080019t2-gb2035s) · [$3,299 PC Case Gear](https://www.pccasegear.com/products/73434/palit-geforce-rtx-5080-infinity-3-gddr7-16gb)</sub> | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/palit_geforce_rtx_5080_infinity_3_16gb_video_card_ac98937_47714.jpg?v=1787798052" width="60"> | **$3,049** | Mwave Australia | 4. [Palit GeForce RTX 5080 Infinity 3 16GB Video Card](https://www.mwave.com.au/products/palit-geforce-rtx-5080-infinity-3-16gb-video-card-ac98937?variant=47995397243011&currency=AUD)<br><sub>Also: [$3,049 Mwave](https://www.mwave.com.au/products/palit-geforce-rtx-5080-infinity-3-16gb-video-card-ac98937)</sub> | ⚪ check site |
| 🎮 | **$3,080** | CCPU Computers | 5. [PNY Geforce RTX 5080 16GB VCG508016TFXPB1](https://www.ccpu.com.au/product/pny-geforce-rtx-5080-16gb-vcg508016tfxpb1/) | ⚪ check site |

<details>
<summary>OzBargain deal history, last 12 months (5)</summary>

- 02 Nov · $2,399 · Scorptec · [Palit GeForce RTX 5080 GamingPro OC V1 16GB GPU $2399 + Delivery ($0 to Metro Areas/ VIC C&C) @ Sco…](https://www.ozbargain.com.au/node/981356) (expired)
- 20 Jun · $1,600 · Mwave · [Inno3D GeForce RTX 5080 X3 16GB Graphics Card $1600 Delivered / NSW C&C @ Mwave](https://www.ozbargain.com.au/node/964340) (expired)
- 20 May · $1,699 · KS Computer via Amazon AU · [Palit GeForce RTX 5080 GamingPro OC 16GB GDDR7 Graphics Card $1,699 Delivered @ KS Computer via Ama…](https://www.ozbargain.com.au/node/960008) (expired)
- 28 Feb · $1,709.05 · PC Case Gear · [Zotac Gaming GeForce RTX 5080 Solid Core 16GB GDDR7 Graphics Card $1709.05 Delivered / VIC C&C @ PC…](https://www.ozbargain.com.au/node/949815) (expired)
- 02 Feb · $1,726 · Centre Com · [Palit GamingPro GeForce RTX 5080 16GB GDDR7 Graphics Card $1726 Delivered ($0 C&C/ in-Store) @ Cent…](https://www.ozbargain.com.au/node/946539) (expired)

</details>

### RTX 5090
Target: **$4,200**

![Price history for RTX 5090](charts/rtx-5090.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| 🎮 | **$7,999** | PCDIY | 1. [ASUS ROG Astral GeForce RTX 5090 32GB GDDR7 OC Edition Video Card](https://pcdiy.com.au/product/ASUS-ROG-Astral-GeForce-RTX-5090-32GB-GDDR7-OC-Edition-Video-Card-kkkfv)<br><sub>Also: [$13,499 Mwave Australia](https://www.mwave.com.au/products/asus-rog-astral-geforce-rtx-5090-32gb-gddr7-oc-edition-video-card-ac81843?variant=47994715668611&currency=AUD) · [$13,499 Mwave](https://www.mwave.com.au/products/asus-rog-astral-geforce-rtx-5090-32gb-gddr7-oc-edition-video-card-ac81843)</sub> | ⚪ check site |
| 🎮 | **$11,006** | D&D Computer Technology | 2. [Gigabyte GV-N5090GAMING OC-32GD, GeForce RTX 5090, CUDA 21760, 32GB. …](https://www.ddcomputer.com.au/parts-VIDEO_Graphics-Card.html)<br><sub>Also: [$13,999 Computer Alliance](https://www.computeralliance.com.au/product/gigabyte-rtx-5090-gaming-oc-32g-graphics-card/)</sub> | ⚪ check site |
| 🎮 | **$11,010** | D&D Computer Technology | 3. [Palit RTX5090 GAMEROCK OC 32GB GDDR7 512bit 3-DP HDMI ARGB NE75090S19…](https://www.ddcomputer.com.au/parts-VIDEO_Graphics-Card.html) | ⚪ check site |
| 🎮 | **$11,109** | D&D Computer Technology | 4. [Gigabyte AORUS GeForce RTX5090 XTREME WATERFORCE 32G GDDR7 Video Card…](https://www.ddcomputer.com.au/parts-VIDEO_Graphics-Card.html)<br><sub>Also: [$11,999 PC Case Gear](https://www.pccasegear.com/products/68294/gigabyte-aorus-geforce-rtx-5090-xtreme-waterforce-gddr7-32gb)</sub> | ⚪ check site |
| <img src="https://cdn.shopify.com/s/files/1/0708/6633/7923/files/inno3d_geforce_rtx_5090_x3_oc_32gb_gddr7_video_card_ac83010_42691.jpg?v=1787797064" width="60"> | **$11,400** | D&D Computer Technology | 5. [Inno3D nVidia GeForce RTX 5090 X3 OC 32GB GDDR7 Video Card](https://www.ddcomputer.com.au/parts-VIDEO_Graphics-Card.html)<br><sub>Also: [$12,499 JW Computers](https://www.jw.com.au/product/inno3d-geforce-rtx-5090-x3-oc-gfxcard) · [$12,499 Mwave](https://www.mwave.com.au/products/inno3d-geforce-rtx-5090-x3-oc-32gb-gddr7-video-card-ac83010) · [$12,999 Mwave Australia](https://www.mwave.com.au/products/inno3d-geforce-rtx-5090-x3-oc-32gb-gddr7-video-card-ac83010?variant=47995198079107&currency=AUD) · [$13,642.30 TechBuy](https://www.techbuy.com.au/searchcat/VIDEOCARDS_GEFORCE_PCI-EX_50XX_SERIES/3.asp)</sub> | ⚪ check site |

## Processors

### Ryzen 7 9800X3D
Target: **$549**

![Price history for Ryzen 7 9800X3D](charts/ryzen-7-9800x3d.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| <img src="https://assets.msy.com.au/newsite/images/202411/goods_img/AMD-CPU-AMD-Ryzen-7-9800X3D-8-Core-AM5-5-2GHz-CPU-Processor-100-100001084WOF-2.jpg" width="60"> | **$595** | CCPU Computers | 1. [AMD RYZEN 7 9800X3D CPU 100-100001084WOF](https://www.ccpu.com.au/product/amd-ryzen-7-9800x3d-cpu-100-100001084wof/) | ⚪ check site |
| <img src="https://assets.msy.com.au/newsite/images/202411/goods_img/AMD-CPU-AMD-Ryzen-7-9800X3D-8-Core-AM5-5-2GHz-CPU-Processor-100-100001084WOF-2.jpg" width="60"> | **$608** | MSY | 2. [100-100001084WOF AMD Ryzen 7 9800X3D 8 Core AM5 5.2GHz CPU Proces(In …](https://www.msy.com.au/product/amd-ryzen-7-9800x3d-8-core-am5-5-2ghz-cpu-processor-100-100001084wof-80125) | 🟢 in stock |
| <img src="https://assets.msy.com.au/newsite/images/202411/goods_img/AMD-CPU-AMD-Ryzen-7-9800X3D-8-Core-AM5-5-2GHz-CPU-Processor-100-100001084WOF-2.jpg" width="60"> | **$609** | Computer & Parts Land | 3. [AMD 100-100001084WOF Ryzen 7 9800X3D Desktop Processor](https://cplonline.com.au/amd-100-100001084wof-ryzen-7-9800x3d-desktop-processor.html) | ⚪ check site |
| <img src="https://assets.msy.com.au/newsite/images/202411/goods_img/AMD-CPU-AMD-Ryzen-7-9800X3D-8-Core-AM5-5-2GHz-CPU-Processor-100-100001084WOF-2.jpg" width="60"> | **$609** | PCDIY | 4. [AMD Ryzen 7 9800X3D Processor [100-100001084WOF]](https://pcdiy.com.au/product/AMD-Ryzen-7-9800X3D-Processor-100-100001084WOF-kkklb) | ⚪ check site |
| <img src="https://assets.msy.com.au/newsite/images/202411/goods_img/AMD-CPU-AMD-Ryzen-7-9800X3D-8-Core-AM5-5-2GHz-CPU-Processor-100-100001084WOF-2.jpg" width="60"> | **$609** | Scorptec | 5. [[100-100001084WOF] AMD Ryzen 7 9800X3D Desktop Processor](https://www.scorptec.com.au/product/cpu/amd-socket-am5/114321-100-100001084wof) | ⚪ check site |

<details>
<summary>OzBargain deal history, last 12 months (14)</summary>

- 28 Nov · $575.03 · Amazon DE via AU · [AMD Ryzen 7 9800X3D CPU $575.03 (RRP $821) Delivered @ Amazon DE via AU](https://www.ozbargain.com.au/node/986180) (expired)
- 02 Nov · $462.39 · Yeah Magic Flagship Store · [AMD Ryzen 7 9800X3D CPU US$324.23 (~A$462.39) with PayPal AU Stock Delivered @ Yeah Magic Flagship …](https://www.ozbargain.com.au/node/981214) (expired)
- 04 Oct · $581.99 · Amazon DE via AU · [AMD Ryzen 7 9800X3D 8-Core, 16-Thread Desktop Processor $581.99 (RRP $821) Delivered @ Amazon DE vi…](https://www.ozbargain.com.au/node/977686) (expired)
- 11 Sep · $555.60 · Mwave · [AMD Ryzen 7 9800X3D $555.60 Delivered @ Mwave](https://www.ozbargain.com.au/node/974670) (expired)
- 23 Aug · $569.54 · Amazon DE via AU · [AMD Ryzen 7 9800X3D 8-Core, 16-Thread Desktop Processor $569.54 Delivered @ Amazon DE via AU](https://www.ozbargain.com.au/node/972376) (expired)
- 17 Aug · $478.04 · AuroraSilicon Store AliExpress · [AMD Ryzen 7 9800X3D CPU US$337.02 (~A$478.04) with PayPal Delivered @ AuroraSilicon Store AliExpress](https://www.ozbargain.com.au/node/971685) (expired)
- 01 Jun · $503.28 · JS-Computer via AliExpress · [AMD R7 9800X3D 8-Core 16-Thread 5.2GHz CPU US$348.82 (~A$503.28) with PayPal Delivered @ JS-Compute…](https://www.ozbargain.com.au/node/961487) (expired)
- 20 May · $599 · Computer Alliance · [AMD AM5 Ryzen 7 9800X3D 8 Core 5.2GHz Tray CPU $599 + Shipping ($0 QLD C&C) @ Computer Alliance](https://www.ozbargain.com.au/node/960001) (expired)
- 22 Mar · $649 · Centre Com · [AMD Ryzen 7 9800X3D CPU $649 Delivered / C&C @ Centre Com](https://www.ozbargain.com.au/node/953023) (expired)
- 16 Mar · $510.53 · Yeah Magic Flagship Store AliExpress · [AMD Ryzen 7 9800X3D CPU US$357.37 (~A$510.53) AU Stock Delivered @ Yeah Magic Flagship Store AliExp…](https://www.ozbargain.com.au/node/952061) (expired)
- 09 Mar · $631.80 · Smart Home Store eBay · [AMD Ryzen 7 9800X3D CPU $631.80 Delivered @ Smart Home Store eBay](https://www.ozbargain.com.au/node/951043) (expired)
- 16 Feb · $581 · AuroraSilicon Store AliExpress · [AMD Ryzen 7 9800X3D CPU US$411.86 (~A$581) Delivered @ AuroraSilicon Store AliExpress](https://www.ozbargain.com.au/node/948398) (expired)
- 04 Feb · $661 · Centre Com · [AMD Ryzen 7 9800X3D CPU $661 Delivered ($0 C&C/ in-Store) @ Centre Com](https://www.ozbargain.com.au/node/946865) (expired)
- 19 Jan · $539.10 · Hub by Triforce · [[Box Damaged] AMD Ryzen 7 9800X3D Processor $539.10 Delivered @ Hub by Triforce](https://www.ozbargain.com.au/node/944835) (expired)

</details>

### Ryzen 7 9850X3D
Target: **$699**

![Price history for Ryzen 7 9850X3D](charts/ryzen-7-9850x3d.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| <img src="https://www.mwave.com.au/cdn/shop/files/amd_ryzen_7_9850x3d_am5_56ghz_cpu_processor_ac94847_33169.jpg?v=1787795180" width="60"> | **$675** ✅ | CCPU Computers | 1. [AMD RYZEN 7 9850X3D CPU 100-100001973WOF](https://www.ccpu.com.au/product/amd-ryzen-7-9850x3d-cpu-100-100001973wof/) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/amd_ryzen_7_9850x3d_am5_56ghz_cpu_processor_ac94847_33169.jpg?v=1787795180" width="60"> | **$679** ✅ | Computer & Parts Land | 2. [AMD 100-100001973WOF Ryzen 7 9850X3D 8 Core AM5 up to 5.6GHz Unlocked…](https://cplonline.com.au/amd-100-100001973wof-ryzen-7-9850x3d-8-core-am5-up-to-5-6ghz-unlocked-cpu-processor.html) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/amd_ryzen_7_9850x3d_am5_56ghz_cpu_processor_ac94847_33169.jpg?v=1787795180" width="60"> | **$699** ✅ | Scorptec | 3. [[100-100001973WOF] AMD Ryzen 7 9850X3D Desktop Processor](https://www.scorptec.com.au/product/cpu/amd-socket-am5/123647-100-100001973wof) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/amd_ryzen_7_9850x3d_am5_56ghz_cpu_processor_ac94847_33169.jpg?v=1787795180" width="60"> | **$730.55** | MegaBuy | 4. [[100-100001973WOF] AMD Ryzen 7 9850X3D 8 Cores/16 Threads 5.6GHz AM5 …](https://www.megabuy.com.au/amd-ryzen-7-9850x3d-8-cores16-threads-56ghz-am5-processor-zen-5-up-to-56ghz-boost-pcie-50-p1425531.html) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/amd_ryzen_7_9850x3d_am5_56ghz_cpu_processor_ac94847_33169.jpg?v=1787795180" width="60"> | **$731.10** | EYO Technologies | 5. [100-100001973WOF AMD Ryzen 7 9850X3D 8 Core Processor](https://www.eyo.com.au/673487_amd-ryzen-7-9850x3d-8-core-processor-100-100001973wof.html) | ⚪ check site |

### Ryzen 9 9950X3D
Target: **$899**

![Price history for Ryzen 9 9950X3D](charts/ryzen-9-9950x3d.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| <img src="https://assets.msy.com.au/newsite/images/202503/goods_img/AMD-CPU-AMD-Ryzen-9-9950X3D-16-Core-AM5-5-7GHz-CPU-Processor-100-100000719WOF-2.jpg" width="60"> | **$935** | MSY | 1. [100-100000719WOF AMD Ryzen 9 9950X3D 16 Core AM5 5.7GHz CPU Proce(In …](https://www.msy.com.au/product/amd-ryzen-9-9950x3d-16-core-am5-5-7ghz-cpu-processor-100-100000719wof-81996) | 🟢 in stock |
| <img src="https://assets.msy.com.au/newsite/images/202503/goods_img/AMD-CPU-AMD-Ryzen-9-9950X3D-16-Core-AM5-5-7GHz-CPU-Processor-100-100000719WOF-2.jpg" width="60"> | **$935** | CCPU Computers | 2. [AMD RYZEN 9 9950X3D CPU 100-100000719WOF](https://www.ccpu.com.au/product/amd-ryzen-9-9950x3d-cpu-100-100000719wof/) | ⚪ check site |
| <img src="https://assets.msy.com.au/newsite/images/202503/goods_img/AMD-CPU-AMD-Ryzen-9-9950X3D-16-Core-AM5-5-7GHz-CPU-Processor-100-100000719WOF-2.jpg" width="60"> | **$937** | Scorptec | 3. [[100-100000719WOF] AMD Ryzen 9 9950X3D Desktop Processor](https://www.scorptec.com.au/product/cpu/amd-socket-am5/116832-100-100000719wof) | ⚪ check site |
| <img src="https://assets.msy.com.au/newsite/images/202503/goods_img/AMD-CPU-AMD-Ryzen-9-9950X3D-16-Core-AM5-5-7GHz-CPU-Processor-100-100000719WOF-2.jpg" width="60"> | **$999** | Computer & Parts Land | 4. [AMD 100-100000719WOF Ryzen 9 9950X3D Desktop Processor](https://cplonline.com.au/amd-100-100000719wof-ryzen-9-9950x3d-desktop-processor.html) | ⚪ check site |
| <img src="https://assets.msy.com.au/newsite/images/202503/goods_img/AMD-CPU-AMD-Ryzen-9-9950X3D-16-Core-AM5-5-7GHz-CPU-Processor-100-100000719WOF-2.jpg" width="60"> | **$1,004.67** | EYO Technologies | 5. [100-100000719WOF AMD Ryzen 9 9950X3D Gaming and Content Creation Proc…](https://www.eyo.com.au/665167_amd-ryzen-9-9950x3d-gaming-and-content-creation-processor-100-100000719wof.html) | ⚪ check site |

<details>
<summary>OzBargain deal history, last 12 months (4)</summary>

- 28 Nov · $877.39 · Amazon AU via Amazon UK · [AMD Ryzen 9 9950x3d Box $877.39 Delivered @ Amazon AU via Amazon UK](https://www.ozbargain.com.au/node/986262) (expired)
- 09 Oct · $848.50 · Amazon UK via AU · [AMD Ryzen 9 9950X3D CPU $848.50 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/978308) (expired)
- 15 Feb · $959 · Computer Alliance · [AMD Ryzen 9 9950X3D CPU $959 + Delivery ($0 QLD C&C, Redeem Crimson Desert via AMD) @ Computer Alli…](https://www.ozbargain.com.au/node/948287) (expired)
- 03 Feb · $960 · Centre Com · [AMD Ryzen 9 9950X3D CPU $960 Delivered ($0 C&C/ in-Store) @ Centre Com](https://www.ozbargain.com.au/node/946582) (expired)

</details>

## Memory (RAM)

### DDR5 32GB (2x16GB) 6000MHz CL30
Target: **$349**

![Price history for DDR5 32GB (2x16GB) 6000MHz CL30](charts/ddr5-32gb-2x16gb-6000mhz-cl30.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| 💾 | **$359** | Computer & Parts Land | 1. [Team CTCED532G6000HC30DC01 T-CREATE EXPERT DDR5 32GB (16GBx2) 6000MHz…](https://cplonline.com.au/team-ctced532g6000hc30dc01-t-create-expert-ddr5-32gb-16gbx2-6000mhz-cl30-memory.html) | ⚪ check site |
| <img src="https://assets.umart.com.au/newsite/images/202307/goods_img/Corsair-32GB-2x16GB-CMK32GX5M2B6000C30-Vengeance-6000MHz-CL30-DDR5-RAM-3.jpg" width="60"> | **$689** | UMart | 2. [CMK32GX5M2B6000C30 Corsair Vengeance 32GB (2x16GB) 6000MHz CL30 DDR5 …](https://www.umart.com.au/product/corsair-vengeance-32gb-2x16gb-6000mhz-cl30-ddr5-ram-cmk32gx5m2b6000c30-71933)<br><sub>Also: [$689 MSY](https://www.msy.com.au/product/corsair-vengeance-32gb-2x16gb-6000mhz-cl30-ddr5-ram-cmk32gx5m2b6000c30-71933) · [$799 PCDIY](https://pcdiy.com.au/product/Team-T-Force-Delta-RGB-32GB-2x16GB-6000MHz-CL30-DDR5-Black-FF3D532G6000HC30DC01-kkk5i) · [$799 JW Computers](https://www.jw.com.au/product/klevv-fit-v-32gb-2x16gb-ddr5-6000-cl30-ram-black)</sub> | ⚪ check site |
| <img src="https://assets.umart.com.au/newsite/images/202307/goods_img/Corsair-32GB-2x16GB-CMK32GX5M2B6000C30-Vengeance-6000MHz-CL30-DDR5-RAM-3.jpg" width="60"> | **$699** | PC Case Gear | 3. [Klevv Fit V 32GB (2x16GB) 6000MHz CL30 DDR5 White [KD5AGU880-60A300F]](https://www.pccasegear.com/products/72155/klevv-fit-v-32gb-2x16gb-6000mhz-cl30-ddr5-white)<br><sub>Also: [$749 PCDIY](https://pcdiy.com.au/product/Klevv-Fit-V-32GB-2x16GB-6000MHz-CL30-DDR5-White-KD5AGU880-60A300F-kkk79)</sub> | ⚪ check site |
| <img src="https://assets.msy.com.au/newsite/images/202611/goods_img/KLEVV-32GB-2x16GB-KD5AGU880-60A300H-Bolt-V-6000MHz-CL30-DDR5-RAM-5.jpg" width="60"> | **$699** | MSY | 4. [KD5AGU880-60A300H KLEVV 32GB (2x16GB) Bolt V 6000MHz CL30 DDR5 RAM](https://www.msy.com.au/product/klevv-32gb-2x16gb-kd5agu880-60a300h-bolt-v-6000mhz-cl30-ddr5-ram-97133)<br><sub>Also: [$699 UMart](https://www.umart.com.au/product/klevv-32gb-2x16gb-kd5agu880-60a300h-bolt-v-6000mhz-cl30-ddr5-ram-97133) · [$799 PC Case Gear](https://www.pccasegear.com/products/73868/klevv-bolt-v-32gb-2x16gb-6000mhz-cl30-ddr5-black)</sub> | ⚪ check site |
| <img src="https://assets.umart.com.au/newsite/images/202307/goods_img/Corsair-32GB-2x16GB-CMK32GX5M2B6000C30-Vengeance-6000MHz-CL30-DDR5-RAM-3.jpg" width="60"> | **$749** | PC Case Gear | 5. [V-COLOR Manta XSky RGB 32GB (2x16GB) 6000Mhz CL30 EXPO DDR5 White [TM…](https://www.pccasegear.com/products/74161/v-color-manta-xsky-rgb-32gb-2x16gb-6000mhz-cl30-expo-ddr5-white) | 🟢 in stock |

<details>
<summary>OzBargain deal history, last 12 months (4)</summary>

- 06 Dec · $669.27 · Amazon UK via AU · [Corsair Vengeance RGB Ddr5 RAM 32GB (2x16gb) up to 6000MHz Cl30 $669.27 (RRP $982) Delivered @ Amaz…](https://www.ozbargain.com.au/node/987581) (expired)
- 21 Apr · $422 · Amazon AU · [Corsair Vengeance DDR5 RAM 32GB (2x16GB) 6000MHz CL30 Intel XMP iCUE Compatible $422 Delivered @ Am…](https://www.ozbargain.com.au/node/956395) (expired)
- 05 Mar · $799 · PC Case Gear · [Corsair Dominator Titanium 64GB (2x32GB) 6000MHz CL30 DDR5 RAM (Grey) $799 Delivered / VIC C&C @ PC…](https://www.ozbargain.com.au/node/950602) (expired)
- 24 Feb · $499 · Mwave · [PNY XLR8 Gaming 32GB (2x 16GB) DDR5 6000MT/s CL30 RGB RAM $499 + Delivery ($0 NSW C&C/ mVIP) @ Mwave](https://www.ozbargain.com.au/node/949314) (expired)

</details>

### DDR5 64GB (2x32GB) 6000MHz CL30
Target: **$899**

![Price history for DDR5 64GB (2x32GB) 6000MHz CL30](charts/ddr5-64gb-2x32gb-6000mhz-cl30.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| 💾 | **$959** | Computer & Parts Land | 1. [G.Skill F5-6000J3040G32GX2-RS5K Ripjaws S5 64GB (2x 32GB) DDR5 6000MH…](https://cplonline.com.au/g-skill-f5-6000j3040g32gx2-rs5k-ripjaws-s5-64gb-2x-32gb-ddr5-6000mhz-cl30-desktop-memory-black.html) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/adata_xpg_lancer_rgb_64gb_2_x_32gb_ddr5_6000mhz_memory_black_ac61075_45786.jpg?v=1787744427" width="60"> | **$1,799** | Scorptec | 2. [[SP064GXLWU60AFDF] Silicon Power XPOWER Zenith RGB 64GB (2x32GB) 6000…](https://www.scorptec.com.au/product/memory/ddr5-desktop-memory/129715-sp064gxlwu60afdf) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/adata_xpg_lancer_rgb_64gb_2_x_32gb_ddr5_6000mhz_memory_black_ac61075_45786.jpg?v=1787744427" width="60"> | **$1,799** | Scorptec | 3. [[SP064GXLWU60AFDH] Silicon Power XPOWER Zenith RGB White 64GB (2x32GB…](https://www.scorptec.com.au/product/memory/ddr5-desktop-memory/129716-sp064gxlwu60afdh) | ⚪ check site |
| 💾 | **$1,823.40** | TechBuy | 4. [Silicon Power 64GB (2 x 32GB) XPower Zenith RGB, UDIMM, DDR5 6000MHz,…](http://www.techbuy.com.au/searchcat/MEMORY_RAMBUS/3.asp) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/klevv_cras_v_rgb_64gb_2x_32gb_ddr5_6000mhz_c30_desktop_memory_black_ac78807_77990.jpg?v=1787797249" width="60"> | **$1,899** | Mwave Australia | 5. [KLEVV CRAS V RGB 64GB (2x 32GB) DDR5 6000MHz CL30 Desktop Memory - Bl…](https://www.mwave.com.au/products/klevv-cras-v-rgb-64gb-2x-32gb-ddr5-6000mhz-cl30-desktop-memory-black-ac78807?variant=48001769373827&currency=AUD)<br><sub>Also: [$1,899 Mwave](https://www.mwave.com.au/products/klevv-cras-v-rgb-64gb-2x-32gb-ddr5-6000mhz-cl30-desktop-memory-black-ac78807)</sub> | ⚪ check site |

<details>
<summary>OzBargain deal history, last 12 months (1)</summary>

- 05 Mar · $799 · PC Case Gear · [Corsair Dominator Titanium 64GB (2x32GB) 6000MHz CL30 DDR5 RAM (Grey) $799 Delivered / VIC C&C @ PC…](https://www.ozbargain.com.au/node/950602) (expired)

</details>

## Storage (SSD)

### 2TB NVMe SSD
Target: **$219**

![Price history for 2TB NVMe SSD](charts/2tb-nvme-ssd.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| 🗄️ | **$226.70** | Computer & Parts Land | 1. [MSI SPATIUM M470 PRO 2TB PCIe 4.0 NVMe M.2 2280 SSD](https://cplonline.com.au/msi-spatium-m470-pro-2tb-pcie-4-0-nvme-m-2-2280-ssd.html) | ⚪ check site |
| 🗄️ | **$259** | Computer & Parts Land | 2. [HP 8U2N5AA# FX700 2TB PCIe Gen 4x4 NVMe M.2 2280 SSD](https://cplonline.com.au/hp-8u2n5aa-fx700-2tb-pcie-gen-4x4-nvme-m-2-2280-ssd.html) | ⚪ check site |
| 🗄️ | **$299** | Scorptec | 3. [[BL.9BWWA.121] Biwin Acer FA100 2TB M.2 2280 NVMe 1.4 PCIe 3.0 SSD](https://www.scorptec.com.au/product/hard-drives-and-ssds/solid-state-drives--ssd/130249-bl.9bwwa.121) | ⚪ check site |
| <img src="https://assets.umart.com.au/newsite/images/202508/goods_img/SSD-Hard-Drives-Transcend-2TB-TS2TMTE260S-NVMe-PCIe-Gen5-M-2-2280-SSD-5.jpg" width="60"> | **$329** | UMart | 4. [TS2TMTE260S Transcend 2TB NVMe PCIe Gen5 M.2 2280 SSD](https://www.umart.com.au/product/transcend-2tb-ts2tmte260s-nvme-pcie-gen5-m-2-2280-ssd-85961)<br><sub>Also: [$329 MSY](https://www.msy.com.au/product/transcend-2tb-ts2tmte260s-nvme-pcie-gen5-m-2-2280-ssd-85961)</sub> | ⚪ check site |
| <img src="https://assets.umart.com.au/newsite/images/202506/goods_img/SSD-Hard-Drives-Gigabyte-2TB-AG4732TB-Aorus-PCIe-4-0-NVMe-M-2-2280-SSD-with-Heatsink-6.jpg" width="60"> | **$329** | UMart | 5. [AG4732TB Gigabyte 2TB Aorus PCIe 4.0 NVMe M.2 2280 SSD with Heatsink](https://www.umart.com.au/product/gigabyte-2tb-ag4732tb-aorus-pcie-4-0-nvme-m-2-2280-ssd-with-heatsink-84128)<br><sub>Also: [$329 MSY](https://www.msy.com.au/product/gigabyte-2tb-ag4732tb-aorus-pcie-4-0-nvme-m-2-2280-ssd-with-heatsink-84128)</sub> | ⚪ check site |

**🔥 OzBargain deals (last 30 days):**

- 24 Dec · 👍 70 · [Lexar NQ7A1 2TB M.2 2280 NVMe PCIe 4.0 SSD $329 Delivered/C&C @ Scorptec](https://www.ozbargain.com.au/node/990317)

<details>
<summary>OzBargain deal history, last 12 months (31)</summary>

- 28 Dec · $430.50 · Amazon Germany via Amazon AU · [Crucial T705 2TB Gen5 M.2 NVMe SSD $430.50 Delivered @ Amazon Germany via Amazon AU](https://www.ozbargain.com.au/node/990823) (expired)
- 24 Dec · $329 · Scorptec · [Lexar NQ7A1 2TB M.2 2280 NVMe PCIe 4.0 SSD $329 Delivered/C&C @ Scorptec](https://www.ozbargain.com.au/node/990317)
- 29 Nov · $369 · MSY · [Team 2TB MP44Q M.2 2280 NVMe PCIe 4.0 SSD $369 + Delivery ($0 C&C) @ MSY](https://www.ozbargain.com.au/node/986378) (expired)
- 22 Nov · $469 · Scorptec · [Kingston Fury Renegade with Heatsink 2TB M.2 2280 NVMe PCIe 4.0 SSD $469 (Free C&C, Metro Delivery)…](https://www.ozbargain.com.au/node/984760) (expired)
- 20 Nov · $375.03 · Amazon AU · [Lexar NM1090 2TB SSD PCle Gen5x4 NVMe, M.2 2280 $375.03 Delivered @ Amazon AU](https://www.ozbargain.com.au/node/984536) (expired)
- 25 Oct · $272.29 · Amazon Germany via AU · [Western Digital WD Black SN850P NVMe M.2 2TB SSD for PS5 $272.29 Delivered @ Amazon Germany via AU](https://www.ozbargain.com.au/node/980297) (expired)
- 23 Oct · $363.18 · Amazon UK via AU · [Crucial P310 2280 PCIe Gen4 3D NAND NVMe M.2 Internal SSD 2TB $363.18 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/980031) (expired)
- 21 Oct · $451.25 · Mwave · [[Back Order] Lexar NM990 2TB PCIe 5.0 NVMe M.2 SSD $451.25 + Free Shipping @ Mwave](https://www.ozbargain.com.au/node/979814) (expired)
- 17 Oct · $389 · MSY · [PNY CS2241 2TB PCIe Gen4 M.2 NVMe SSD $389 + Shipping ($0 C&C) @ MSY](https://www.ozbargain.com.au/node/979321) (expired)
- 12 Oct · $405.02 · Amazon UK via AU · [Corsair MP700 PRO with Air Cooler 2TB M.2 PCIe Gen5 x4 NVMe 2.0 SSD $405.02 Delivered @ Amazon UK v…](https://www.ozbargain.com.au/node/978619) (expired)
- 08 Oct · $333.67 · Amazon AU · [WD_BLACK SN850P 2TB NVMe M.2 SSD for PS5 (with Heatsink) $333.67 Delivered @ Amazon AU](https://www.ozbargain.com.au/node/978162) (expired)
- 06 Oct · $589 · Computer Alliance · [Samsung 990 EVO Plus 2TB M.2 NVMe Gen4 SSD $589 + Delivery ($0 QLD C&C) @ Computer Alliance](https://www.ozbargain.com.au/node/977841) (expired)
- 25 Sep · $231.95 · Mwave · [Silicon Power XS70 2TB PCIe Gen 4 NVMe M.2 SSD $231.95 + Delivery @ Mwave](https://www.ozbargain.com.au/node/976405) (expired)
- 25 Sep · $159 · Mwave · [Kingston NV2 2TB NVMe M.2 2280 SSD $159.00 + Delivery @ Mwave](https://www.ozbargain.com.au/node/976408) (expired)
- 03 Sep · $429.71 · Amazon UK via AU · [Corsair MP600 PRO LPX 2TB M.2 NVMe PCIe X4 Gen4 SSD $429.71 (RRP $908) Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/973729) (expired)
- 24 Aug · $336.79 · Amazon UK via AU · [Crucial P310 2TB 2280 PCIe Gen4 3D Nand NVMe M.2 Internal SSD $336.79 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/972488) (expired)
- 18 Aug · $327.26 · Amazon US via AU · [Crucial T500 2TB PCIe Gen4 NVMe M.2 SSD $327.26 Delivered @ Amazon US via AU](https://www.ozbargain.com.au/node/971819) (expired)
- 17 Aug · $340.50 · Amazon DE via AU · [Crucial P310 2TB 2280 PCIe Gen4 3D NAND NVMe M.2 Internal SSD $340.50 Delivered @ Amazon DE via AU](https://www.ozbargain.com.au/node/971698) (expired)
- 13 Aug · $524.80 · Amazon UK via AU · [Samsung 990 PRO 2TB PCIe 4.0 NVMe M.2 SSD $524.80 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/971250) (expired)
- 24 Jun · $228.23 · Amazon Germany via AU · [Western Digital 2TB WD Blue SN5000 NVMe $228.23 (RRP $385.25) Delivered @ Amazon Germany via AU](https://www.ozbargain.com.au/node/964922) (expired)
- 02 Jun · $224.56 · Amazon Germany via AU · [Western Digital 2TB WD Blue SN5000 M.2 NVMe SSD $224.56 Delivered @ Amazon Germany via AU](https://www.ozbargain.com.au/node/961719) (expired)
- 15 May · $303.55 · Amazon US via AU · [2TB Samsung 970 Evo PLUS NVMe M.2 PCIe SSD MZ-V7S2T0BW $303.55 Delivered @ Amazon US via AU](https://www.ozbargain.com.au/node/959407) (expired)
- 30 Apr · $224.25 · Amazon Germany via AU · [Western Digital 2TB WD Blue SN5000 M.2 NVMe SSD $224.25 Delivered @ Amazon Germany via AU](https://www.ozbargain.com.au/node/957440) (expired)
- 24 Apr · $264.31 · Amazon German via AU · [Samsung 990 PRO 2TB NVMe M.2 SSD $264.31 Delivered @ Amazon German via AU](https://www.ozbargain.com.au/node/956755) (expired)
- 22 Apr · $290 · Amazon AU · [Corsair MP600 PRO LPX 2TB NVMe PCIe X4 Gen4 M.2 (2280) SSD with Heatsink $290 Delivered @ Amazon AU](https://www.ozbargain.com.au/node/956419) (expired)
- 21 Feb · $311 · Centre Com · [[Pre Order] Crucial P510 2TB PCIe Gen5 NVMe 2280 M.2 SSD with Heatsink $311 Delivered @ Centre Com](https://www.ozbargain.com.au/node/949017) (expired)
- 09 Feb · $310.51 · Amazon Germany via AU · [Samsung 990 PRO with Heatsink 2TB PCIe 4.0 NVMe M.2 SSD $310.51 Delivered @ Amazon Germany via AU](https://www.ozbargain.com.au/node/947466) (expired)
- 28 Jan · $159 · PLE · [Silicon Power UD90 2TB PCIe Gen4 NVMe M.2 SSD $159 + Delivery ($0 WA C&C) @ PLE](https://www.ozbargain.com.au/node/945869) (expired)
- 22 Jan · $167.99 · Fanxiang-Official-Store eBay · [Fanxiang S770/S880 NVMe SSD: 1TB $167.99, 2TB $271.99, 4TB $423.99 Delivered @ Fanxiang-Official-St…](https://www.ozbargain.com.au/node/945116) (expired)
- 07 Jan · $300.85 · Amazon UK via AU · [Samsung 990 PRO 2TB PCIe 4.0 NVMe M.2 SSD $300.85 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/943412) (expired)
- 05 Jan · $284.34 · Amazon US via AU · [WD_BLACK SN7100 2TB PCIe Gen4 NVMe M.2 SSD $284.34 Delivered @ Amazon US via AU](https://www.ozbargain.com.au/node/943229) (expired)

</details>

### 4TB NVMe SSD
Target: **$429**

![Price history for 4TB NVMe SSD](charts/4tb-nvme-ssd.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| 🗄️ | **$449** | Computer & Parts Land | 1. [HP 8U2N7AA# FX700 4TB PCIe Gen 4x4 NVMe M.2 2280 SSD](https://cplonline.com.au/hp-8u2n7aa-fx700-4tb-pcie-gen-4x4-nvme-m-2-2280-ssd.html) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/hp_fx700_4tb_pcie_gen_4x4_nvme_m2_2280_ssd_ac78281_69915.jpg?v=1787746077" width="60"> | **$499.95** | Mwave Australia | 2. [HP FX700 4TB PCIe Gen 4x4 NVMe M.2 2280 SSD](https://www.mwave.com.au/products/hp-fx700-4tb-pcie-gen-4x4-nvme-m2-2280-ssd-ac78281?variant=47995158265987&currency=AUD) | ⚪ check site |
| <img src="https://assets.msy.com.au/newsite/images/202411/goods_img/SSD-Hard-Drives-KLEVV-4TB-CRAS-C910-K04TBM2SP0-C91-PCIe-4-0-NVMe-M-2-2280-SSD-4.jpg" width="60"> | **$549** | MSY | 3. [K04TBM2SP0-C91 KLEVV 4TB CRAS C910 PCIe 4.0 NVMe M.2 2280 SSD(In Stoc…](https://www.msy.com.au/product/klevv-4tb-cras-c910-k04tbm2sp0-c91-pcie-4-0-nvme-m-2-2280-ssd-80369)<br><sub>Also: [$549 UMart](https://www.umart.com.au/product/klevv-4tb-cras-c910-k04tbm2sp0-c91-pcie-4-0-nvme-m-2-2280-ssd-80369)</sub> | 🟢 in stock |
| 🗄️ | **$599** | Computer & Parts Land | 4. [MSI SPATIUM M461 4TB PCIe 4.0 NVMe M.2 SSD](https://cplonline.com.au/msi-spatium-m461-4tb-pcie-4-0-nvme-m-2-ssd.html) | ⚪ check site |
| <img src="https://assets.umart.com.au/newsite/images/202606/goods_img/SSD-Hard-Drives-KLEVV-4TB-K04TBM2SP0-10G-CRAS-C910G-PCIe-4-0-NVMe-M-2-2280-SSD-11.jpg" width="60"> | **$719** | UMart | 5. [K04TBM2SP0-10G KLEVV 4TB CRAS C910G PCIe 4.0 NVMe M.2 2280 SSD(In Sto…](https://www.umart.com.au/product/klevv-4tb-k04tbm2sp0-10g-cras-c910g-pcie-4-0-nvme-m-2-2280-ssd-94494)<br><sub>Also: [$719 MSY](https://www.msy.com.au/product/klevv-4tb-k04tbm2sp0-10g-cras-c910g-pcie-4-0-nvme-m-2-2280-ssd-94494)</sub> | 🟢 in stock |

**🔥 OzBargain deals (last 30 days):**

- 22 Dec · 👍 8 · [KLEVV CRAS C910 4TB PCIe 4.0 NVMe M.2 SSD $669 + $10 Delivery @ Radium PCs](https://www.ozbargain.com.au/node/989988)

<details>
<summary>OzBargain deal history, last 12 months (17)</summary>

- 27 Dec · $817.99 · Amazon UK via Amazon AU · [CORSAIR MP700 PRO SE 4TB M.2 PCIe Gen5 x4 NVMe 2.0 SSD $817.99 Delivered @ Amazon UK via Amazon AU](https://www.ozbargain.com.au/node/990745) (expired)
- 22 Dec · $669 · Radium PCs · [KLEVV CRAS C910 4TB PCIe 4.0 NVMe M.2 SSD $669 + $10 Delivery @ Radium PCs](https://www.ozbargain.com.au/node/989988)
- 07 Dec · $551.99 · Fanxiang-Official-Store via eBay · [Fanxiang 4TB M.2 NVMe PCIe 4.0 SSD $551.99 Delivered @ Fanxiang-Official-Store via eBay](https://www.ozbargain.com.au/node/987739) (expired)
- 29 Nov · $642.89 · Amazon UK via AU · [Samsung 990 EVO Plus 4TB PCIe Gen 4 M.2 NVMe SSD $642.89 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/986353) (expired)
- 23 Nov · $537.47 · Amazon US via AU · [Micron Crucial P3 4TB M.2 PCIe 3.0 3D Nand NVMe SSD $537.47 Delivered @ Amazon US via AU](https://www.ozbargain.com.au/node/984990) (expired)
- 20 Nov · $725 · Mwave · [Lexar NM790 4TB PCIe 4.0 NVMe M.2 2280 SSD $725 Delivered (SMS Coupon Code Required) @ Mwave](https://www.ozbargain.com.au/node/984546) (expired)
- 04 Nov · $569 · Mwave · [KLEVV CRAS C910G 4TB PCIe 4.0 NVMe M.2 SSD $569 + Delivery ($0 NSW C&C) @ Mwave](https://www.ozbargain.com.au/node/981619) (expired)
- 30 Oct · $699 · MSY · [Klevv 4TB Cras C910G PCIe 4.0 NVMe M.2 2280 SSD $699, $711 Delivered @MSY](https://www.ozbargain.com.au/node/980907) (expired)
- 28 Sep · $637.43 · Amazon UK via AU · [Corsair MP600 PRO LPX 4TB M.2 NVMe PCIe X4 Gen4 SSD $637.43 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/976703) (expired)
- 07 Sep · $629 · Tech Junction via Kogan · [WD Blue SN5000 4TB PCIe Gen4 M.2 2280 NVMe SSD $629 Delivered @ Tech Junction via Kogan](https://www.ozbargain.com.au/node/974154) (expired)
- 02 Sep · $618.30 · Mwave · [KLEVV CRAS C910G 4TB PCIe 4.0 NVMe M.2 2280 SSD $618.30 Delivered @ Mwave](https://www.ozbargain.com.au/node/973693) (expired)
- 16 Aug · $852.68 · Amazon UK via AU · [Crucial T710 SSD 4TB M.2 NVMe PCIe 5.0 x4 Gen5 $852.68 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/971515) (expired)
- 02 Mar · $575.98 · Amazon UK via AU · [[Prime] Crucial T705 4TB M.2 NVMe SSD with Heatsink $575.98 Delivered @ Amazon UK via AU](https://www.ozbargain.com.au/node/950129) (expired)
- 28 Feb · $399 · PC Case Gear · [Team T-Force Z44A7 M.2 PCIe Gen4 NVMe SSD 4TB $399 + Delivery ($0 VIC C&C) @ PC Case Gear](https://www.ozbargain.com.au/node/949850) (expired)
- 14 Feb · $420.27 · Amazon US via AU · [Crucial P3 Plus 4TB PCIe Gen4 3D NAND NVMe M.2 SSD $420.27 Shipped @ Amazon US via AU](https://www.ozbargain.com.au/node/948270) (expired)
- 11 Feb · $388 · Centre Com · [Biwin M350 4TB PCIe Gen4 NVMe M.2 SSD $388 Delivered ($0 VIC, NSW, SA, QLD C&C/ in-Store) @ Centre …](https://www.ozbargain.com.au/node/947859) (expired)
- 18 Jan · $554.99 · Amazon AU · [Lexar NM790 4TB M.2 2280 PCIe Gen4x4 NVMe 1.4 SSD $554.99 Delivered @ Amazon AU](https://www.ozbargain.com.au/node/944680) (expired)

</details>

### 8TB NVMe SSD
Target: **$1,199**

![Price history for 8TB NVMe SSD](charts/8tb-nvme-ssd.svg)

| | Price | Store | Product | Stock |
|---|---:|---|---|---|
| 🗄️ | **$1,799** | Scorptec | 1. [[AGAMMIXS70B-8T-CS] XPG GAMMIX S70 Blade 8TB M.2 2280 NVMe PCIe Gen4 …](https://www.scorptec.com.au/product/hard-drives-and-ssds/solid-state-drives--ssd/108640-agammixs70b-8t-cs) | ⚪ check site |
| 🗄️ | **$1,966** | VTech Industries | 2. [BIWIN Black Opal X570-8TB PRO SSD M.2 NVMe PCIe Gen5*4 Reading speed …](https://www.vtechindustries.com.au/products/biwin-black-opal-8tb-x570-pro-pcie-gen5x4-nvme-2280-up-to-14000-13000-mb-s-bx570dn08tb-rgx-5-year-warranty-bx570dn08tb-rgx) | ⚪ check site |
| 🗄️ | **$1,994.77** | JW Computers | 3. [Lexar 8TB NM790 M.2 2280 PCIe Gen4x4 NVMe SSD](https://www.jw.com.au/product/lexar-8tb-nm790-m-2-2280-pcie-gen4x4-nvme-ssd) | ⚪ check site |
| <img src="https://www.mwave.com.au/cdn/shop/files/lexar_nm790_8tb_pcie_40_nvme_m2_ssd_lnm790x008trnnnu_ac80859_85102.jpg?v=1787786209" width="60"> | **$1,999** | PC Case Gear | 4. [Lexar NM790 NVMe PCIe Gen4 SSD 8TB [LNM790X008T-RNNNG] [Avail: In Sto…](https://www.pccasegear.com/products/67762/lexar-nm790-nvme-pcie-gen4-ssd-8tb)<br><sub>Also: [$2,049 PLE Computers](https://www.ple.com.au/products/673519/lexar-nm790-pcie-gen4-nvme-m2-ssd-8tb) · [$2,474 SkyComp Technology](https://www.skycomp.com.au/catalog/product/view/id/1046812/s/lexar-8tb-m2-2280-pcie-gen-4x4-nvme-ssd-lnm790x008t-rnnng-1046812/category/31/) · [$2,540 VTech Industries](https://www.vtechindustries.com.au/products/lexar-lnm790x008t-rnnng-internal-ssd-8tb-m-2-2280-pcie-gen-4x4-nvme-ssd-up-to-7400mb-s-read-6500mb-s-write-lnm790x008t-rnnng) · [$2,664 I-Tech](http://www.clixGalore.com/PSale.aspx?BID=14785&AfID=100703&AdID=1632&AffDirectURL=https://www.i-tech.com.au/lnm790x008t-rnnng-lexar-lnm790x008t-rnnng-internal-ssd-8-424782.html)</sub> | 🟢 in stock |
| <img src="https://www.mwave.com.au/cdn/shop/files/xpg_gammix_s70_blade_8tb_pcie_40_nvme_m2_2280_ssd_agammixs70b8000gcs_ac96676_47292.jpg?v=1787748351" width="60"> | **$2,198.78** | Mwave Australia | 5. [XPG GAMMIX S70 BLADE 8TB PCIe 4.0 NVMe M.2 2280 SSD - AGAMMIXS70B-800…](https://www.mwave.com.au/products/xpg-gammix-s70-blade-8tb-pcie-40-nvme-m2-2280-ssd-agammixs70b8000gcs-ac96676?variant=47995800158339&currency=AUD)<br><sub>Also: [$2,198.78 Mwave](https://www.mwave.com.au/products/xpg-gammix-s70-blade-8tb-pcie-40-nvme-m2-2280-ssd-agammixs70b8000gcs-ac96676)</sub> | ⚪ check site |

<details>
<summary>OzBargain deal history, last 12 months (1)</summary>

- 10 Jan · $980 · Amazon DE · [Lexar NM800 PRO 8TB M.2 2280 PCIe Gen4x4 NVMe SSD with Heatsink, 8TB €541.67 (~$980 AUD) Shipped @ …](https://www.ozbargain.com.au/node/943836) (expired)

</details>
<!-- PRICES:END -->

## How it works

1. **`parts.json`** lists each part: what to search, words that must (or must
   not) appear in the product name, and my target price.
2. **`sources.py`** has one function per website. Each one returns listings in
   the same shape (price, title, store, link, stock, picture).
3. **`price_watch.py`** collects listings from every website, filters out the
   wrong products (water blocks, laptops, prebuilt PCs...), sorts them cheapest
   first, finds pictures, and rewrites this page. It also adds the cheapest
   price for each part to **`price_history.csv`**.
4. **`history.py`** keeps the price history. It saves real, dated OzBargain deals
   (including expired ones, from the last ~45 days) into **`deal_history.csv`**
   and draws a 30-day price graph for every part into **`charts/`** (plain SVG
   files written by Python). Every dot is a real price with a real date - nothing
   is estimated or filled in, so a part with few data points just shows few dots.
5. **`.github/workflows/price-watch.yml`** tells GitHub to run it twice a day and
   save the new files back to the repo.

## Run it yourself

You only need Python 3 (no extra packages):

```bash
python price_watch.py
```

## Change what it watches

Edit `parts.json` - add a part, change a target price, or add words to
`exclude` if the wrong product keeps showing up.

## What I learned building this

- Downloading web pages and JSON with `urllib`
- Pulling data out of HTML and RSS feeds with regular expressions
- Splitting a program into modules (`sources.py`)
- Reading/writing JSON and CSV files
- Scheduling code with GitHub Actions (cron)
- Drawing graphs by writing SVG (text) files from Python, with no libraries
- Keeping a history file that can be re-run safely without adding duplicates

_Prices are for my own tracking only and may be out of date - always check the
store's site before buying._
