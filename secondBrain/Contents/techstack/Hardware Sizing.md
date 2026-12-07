---
Creation_date: 2026-12-08 02:00
Modification_date: 2026-12-08
Indexes:
  - "[[hardware_sizing]]"
---

----

## Purpose

Size and price the two-machine Eagle-Eyes site (Windows VMS PC plus Ubuntu AI edge server) for 8, 16, 32 and 64 AI cameras, for a buyer in Vung Tau, Vietnam. The note gives the arithmetic (storage, network, AI throughput, decode), a named bill of materials per scenario, and a total in VND. Every price carries a source URL and the date checked (all checked 2026-12-08). Anything not verified is labelled "not verified" and listed under Open questions. No number was invented to fill a gap.

Read the GPU throughput figures as estimates from published benchmarks, not measurements. Read the bitrate figures as an engineering assumption that must be confirmed against the real cameras.

## Responsibilities

- Define the sizing rules (bitrate, fps budget, GPU headroom) that turn a camera count into hardware.
- Give a concrete, priced BOM for each of the four scenarios.
- Say whether one machine can do both roles at 8 cameras, and what breaks.
- Size the UPS.
- Compare GPU families and flag the NVIDIA GeForce driver licence restriction.
- Record what could not be verified so nobody buys against a guessed price.

Out of scope: the AI software itself (supplied by a third party; hardware only), the cameras, cabling, Windows licence, monitors.

## Inputs / outputs

**Inputs** (from the brief):

- 3 streams per camera: main (1080p to 4MP, 15-25 fps, H.265, recorded 24/7 with `-c copy`), sub (D1/720p, 10-15 fps, camera wall), third (640-1280 px, AI).
- AI fps per camera: 5 fps (presence/intrusion) or 12-15 fps (counting, line-crossing, dwell). Below about 10 fps the tracker loses IDs.
- Recording volume is a dedicated surveillance HDD or RAID, separate from the OS disk.
- Exchange rate used for USD conversions: 26,280 VND per USD (Vietcombank sell rate, webgia.com page for 2026-12-05, which was updated 2026-12-04 18:55; no table for 2026-12-08 was found). Source: https://webgia.com/ty-gia/vietcombank/05-12-2026.html (checked 2026-12-08).

**Outputs** (all totals are VND, VAT included as listed by the retailer, excluding Windows licence, cameras, cabling, and the items marked "not verified"):

| Scenario | Verified total (VND) | Approx. USD at 26,280 | Not in the total |
|---|---|---|---|
| 8 cameras | 97,599,000 | about 3,714 | Windows licence |
| 16 cameras | 133,818,000 | about 5,092 | Windows licence |
| 32 cameras | 210,907,000 | about 8,025 | Windows licence, 6-bay+ chassis, extra SATA ports/HBA |
| 64 cameras | 353,291,000 | about 13,444 | Windows licence, 10-bay+ chassis, SATA HBA, 1000 W PSU |

The 32 and 64 totals are floors, not full prices. Storage is the dominant cost, and the chassis that holds 5 to 10 HDDs was not priced.

## Interfaces / tech choices

All BOM prices below are Vietnamese retail (An Phat PC, GearVN), VND, checked 2026-12-08, read from the product page's structured data (JSON-LD `price`) or the page's listed price. The "Source" column is the URL; the date checked is 2026-12-08 for every row unless stated.

### 1. Storage arithmetic

**Bitrate: the design number, and what a vendor actually publishes.** The BOM below is sized at 4 Mbps for a 4MP H.265 main stream and 2 Mbps for 1080p H.265. That is the design number, and it is deliberately conservative.

Hikvision's own recommended-bitrate table gives, for 4MP (2560×1440) H.265+, a **target of about 2 Mbps and a maximum of about 4 Mbps**, and notes the figures are approximate and should be raised 20–30% above the recommendation in practice ([Hikvision recommended bit rates, PDF](https://www.hikvision.com/content/dam/hikvision/ca/faq-document/H.2645-&-H.2645-Recommended-Bit-Rate-at-General-Resolutions.pdf), checked 2026-12-08). A third-party vendor sheet lists 3.5 Mbps for 4MP H.265 at 25 fps as a cross-check.

So the 4 Mbps used here sits at the vendor's **maximum**, not its target. Read it as roughly double the vendor target, which is where the headroom for busy scenes and smart-codec fallback lives.

**This is the single most expensive assumption in the note.** Surveillance HDDs are about 42% of the 64-camera total, and disk cost scales linearly with it. Halving the bitrate to the vendor target halves the disk bill. Do not take either number as settled: record 24 hours from the actual camera model on the actual scene and measure, before any disk is bought. Scene motion, CBR against VBR and the camera's smart codec move this more than any other factor.

Arithmetic per camera, decimal units:

- 4 Mbps = 0.5 MB/s. 0.5 MB/s x 86,400 s = 43,200 MB = 43.2 GB/day.
- 2 Mbps = 21.6 GB/day.

4MP at 4 Mbps (design case):

| Cameras | GB/day (N x 43.2) | 15 days | 30 days | 60 days |
|---|---|---|---|---|
| 8 | 345.6 | 5.18 TB | 10.37 TB | 20.74 TB |
| 16 | 691.2 | 10.37 TB | 20.74 TB | 41.47 TB |
| 32 | 1,382.4 | 20.74 TB | 41.47 TB | 82.94 TB |
| 64 | 2,764.8 | 41.47 TB | 82.94 TB | 165.89 TB |

1080p at 2 Mbps (half of the above):

| Cameras | GB/day | 15 days | 30 days | 60 days |
|---|---|---|---|---|
| 8 | 172.8 | 2.59 TB | 5.18 TB | 10.37 TB |
| 16 | 345.6 | 5.18 TB | 10.37 TB | 20.74 TB |
| 32 | 691.2 | 10.37 TB | 20.74 TB | 41.47 TB |
| 64 | 1,382.4 | 20.74 TB | 41.47 TB | 82.94 TB |

BOM sizing target: 30 days at 4MP, plus 15% headroom for filesystem free space, MinIO clips and bitrate peaks.

| Cameras | 30 d x 1.15 | Drives (WD Purple Pro 10 TB each) | Raw capacity |
|---|---|---|---|
| 8 | 11.9 TB | 2 | 20 TB |
| 16 | 23.9 TB | 3 | 30 TB |
| 32 | 47.7 TB | 5 | 50 TB |
| 64 | 95.4 TB | 10 | 100 TB |

These are JBOD (cameras sharded across independent volumes), with NO redundancy. A failed drive loses its share of cameras until replaced. RAID5/6 adds 1-2 drives plus a controller (controller price not verified). Disk bandwidth is not the constraint: 64 cameras x 4 Mbps = 256 Mbps = 32 MB/s total, about 3.2 MB/s per drive across 10 drives. The constraint is the number of concurrent write streams, which is why a surveillance-rated drive (rated for 64 simultaneous streams in the WD/Seagate spec) is chosen over a desktop drive.

### 2. Network arithmetic

Per-camera ingest (assumptions: main 4 Mbps, sub 1 Mbps for 720p, third 1.5 Mbps for 1280 px at 12-15 fps; sub and third rates are assumptions, not measured):

- Camera to MediaMTX: 4 + 1 + 1.5 = 6.5 Mbps per camera, 3 RTSP pulls per camera.
- MediaMTX pulls each stream once from the camera, then fans out to readers.

| Cameras | Camera pulls (3 x N) | Ingest at MediaMTX (6.5 x N) | Recorder readers (N, loopback on the VMS PC) | AI server pulls the third stream (N pulls) | Wall sub-stream readers per client (N) |
|---|---|---|---|---|---|
| 8 | 24 | 52 Mbps | 8 (main, 32 Mbps, loopback) | 8 pulls, 12 Mbps over LAN | 8 Mbps per client |
| 16 | 48 | 104 Mbps | 16 (64 Mbps, loopback) | 16 pulls, 24 Mbps | 16 Mbps per client |
| 32 | 96 | 208 Mbps | 32 (128 Mbps, loopback) | 32 pulls, 48 Mbps | 32 Mbps per client |
| 64 | 192 | 416 Mbps | 64 (256 Mbps, loopback) | 64 pulls, 96 Mbps | 64 Mbps per client |

Fan-out, counted separately from ingest: readers per site = N recorders + N AI pulls + N wall tiles = 3N reader sessions on MediaMTX. Only the AI and client traffic leaves the VMS PC's NIC; the recorder reads over loopback. A fullscreen view adds one main stream, 4 Mbps per viewer.

Why the NIC and switch follow:

- Ingest at 64 cameras is 416 Mbps, 42% of a 1 GbE link in one direction. A single 1 GbE NIC on the VMS PC is enough up to 64 cameras, but keep below 60% sustained, which is why the 64-camera case also needs the AI feed (96 Mbps) and a client (64 Mbps) on a second NIC or a separate VLAN port. The motherboard's onboard NIC speed was not verified.
- Cameras are 1 GbE PoE (assumption: 8 W average per 4MP camera, not sourced). 64 cameras is about 512 W of PoE across three 24-port switches. The PoE budget of the Ruijie switch is not verified.
- Access switches uplink to a gigabit core. Each access switch carries about 21 cameras x 6.5 Mbps = 137 Mbps, so gigabit uplinks suffice.

### 3. AI throughput arithmetic

Inference frames per second needed = cameras x fps per camera.

| Cameras | Worst case, all at 15 fps | Typical mix, 50% at 5 fps and 50% at 13 fps (avg 9) |
|---|---|---|
| 8 | 120 inf/s | 72 inf/s |
| 16 | 240 inf/s | 144 inf/s |
| 32 | 480 inf/s | 288 inf/s |
| 64 | 960 inf/s | 576 inf/s |

BOMs are sized for the worst case. Cameras on 5 fps rules free capacity but you cannot rely on that mix.

What a GPU delivers (ESTIMATES from published benchmarks, NOT measurements; no GPU here was tested):

- Anchor benchmark: Ultralytics YOLO11 documentation, T4 GPU, TensorRT10 FP16, 640 px, batch 1: YOLO11n 1.5 ms, YOLO11s 2.5 ms, YOLO11m 4.7 ms, YOLO11l 6.2 ms. Source: https://docs.ultralytics.com/models/yolo11/ (checked 2026-12-08). YOLO11s at 2.5 ms is about 400 fps on a T4.
- RTX 5060 Ti: a hosting vendor's blog (GigaGPU, Ultralytics 8.3, TRT FP16, 640, batch 1) lists about 1,000 fps for YOLOv8s/YOLO11s and about 1,400 fps for the nano model. It is a single vendor blog and I could not verify it independently. It is consistent with roughly 2.5x a T4. Source found via search: https://gigagpu.com/yolov8-on-rtx-4060-benchmark/ (checked 2026-12-08, the page that came back was the RTX 4060 YOLOv8 page; the 5060 Ti table was in the search summary, not re-read on the page).
- My derating rule: real pipeline throughput (RTSP decode, letterbox resize, NMS, ByteTrack, queueing) is about 50% of the raw TensorRT figure. This 50% is an assumption.

Sustained throughput I use for YOLO11s at 640 (estimate):

| GPU | Raw TRT FP16 (estimate) | Sustained at 50% | Utilisation at 120 / 240 / 480 / 960 inf/s |
|---|---|---|---|
| RTX 4060 8 GB | about 700 (about 1.75x T4, from bandwidth and tensor ratio; my interpolation, not a published figure) | about 350 | 34% / 69% / over 100% / over 100% |
| RTX 5060 Ti 16 GB | about 1,000 (vendor blog above) | about 500 | 24% / 48% / 96% / over 100% |
| RTX 5070 Ti 16 GB | about 1,900 (about 1.9x the 5060 Ti from memory bandwidth, 896 vs 448 GB/s; my interpolation) | about 950 | 13% / 25% / 51% / 101% |
| 2 x RTX 5070 Ti | about 3,800 | about 1,900 | 6% / 13% / 25% / 51% |

Rule: keep utilisation at or below 60% of sustained, because camera streams arrive in bursts. This gives: 8 cameras RTX 4060, 16 cameras RTX 5060 Ti, 32 cameras RTX 5070 Ti, 64 cameras 2 x RTX 5070 Ti. Switching to the nano model roughly doubles headroom but costs accuracy; that is the AI provider's call.

### 4. VMS PC CPU and RAM

- Recording is `-c copy`, so FFmpeg demuxes and muxes only. Assumption: about 0.5-1% of one core per stream at 4 Mbps, so 64 streams is under one core. This is an estimate, not measured.
- MediaMTX remuxes and fans out 3N sessions. At 416 Mbps ingest the load is mostly syscall/copy cost, a couple of cores at most (estimate).
- Wall decoding is on the GPU (D3D11VA / NVDEC), not the CPU.
- The .NET Worker, SQLite and MinIO are small steady loads. MinIO's cost is mainly memory and disk I/O.
- Therefore an Intel Core i5-14400 (10 cores: 6P + 4E, 16 threads, LGA1700, with Intel UHD 730 iGPU for QuickSync) is enough for all four scenarios. More cores buy nothing for a stream-copy recorder.
- RAM estimate: OS and .NET services 4 GB, MinIO 1-2 GB, MediaMTX under 1 GB, FFmpeg about 50 MB per camera (3 GB at 64), WPF wall with decoded surfaces 3-6 GB. So 16 GB for 8 and 16 cameras, 32 GB for 32 and 64 cameras. These are estimates; check with a soak test.
- DDR5 is expensive right now (32 GB kit 13.9M VND vs 16 GB kit 6.6M VND), so do not over-provision RAM.

### 5. Client GPU and decode tiles

- Source for limits: NVIDIA Video Encode and Decode GPU Support Matrix, https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new (checked 2026-12-08). It lists NVENC concurrent sessions of 12 for every GeForce card that has NVENC, and has no concurrent-session column for NVDEC. So NVDEC has no published session cap; the practical limit is decode throughput (frames per second) and VRAM. It lists the NVDEC engine count: RTX 4060 = 1, RTX 4070 = 1, RTX 4000 Ada = 2, L4 = 4, RTX A2000 = 1.
- Tile load: 64 tiles x 12 fps = 768 decoded fps of 720p (0.92 MP each) = 0.71 Gpixel/s. In 1080p-equivalent that is about 341 fps.
- Reference throughput I can cite: NVIDIA's Jetson Orin page lists AGX Orin decode of 22 x 1080p30 H.265 (about 660 fps at 1080p), https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/ (checked 2026-12-08). A desktop Ada NVDEC engine is faster than the Orin one, so one engine on an RTX 4060 should cover 64 sub-stream tiles. The desktop NVDEC fps number itself is NOT verified; I did not find the Video Codec SDK decode throughput table.
- 8 and 16 cameras: the i5-14400's Intel UHD 730 decodes 8-16 sub-streams by QuickSync (D3D11VA). I did not find a published tile count for it. Not verified; test before relying on it, add a GPU if the wall drops frames.
- 32 and 64 cameras: add an RTX 4060 8 GB to the VMS PC (1 NVDEC engine, 8.99M VND). Consider tiling more than 16 on the wall in a paged view rather than all 64 at once.
- Keep each tile on the sub stream. Fullscreen switches to the main stream (4MP H.265) for the one selected camera.

### 6. BOMs

All parts are retail Vietnam unless marked. "VND" are VAT-inclusive listed prices.

**Common parts (same in all scenarios where used):**

| Part | Model | Price (VND) | Source and date checked |
|---|---|---|---|
| CPU | Intel Core i5-14400 (10C/16T, LGA1700) | 5,190,000 | https://www.anphatpc.com.vn/cpu-intel-core-i5-14400-intel-lga1700-10-core-16-thread-base-2.5ghz-turbo-4.7ghz-cache-20mb.html, 2026-12-08. Cross-check: GearVN https://gearvn.com/products/bo-vi-xu-ly-intel-core-i5-14400 shows 5,990,000, 2026-12-08 |
| CPU (64-cam AI server) | Intel Core i7-14700 (20C/28T) | 10,090,000 | https://www.anphatpc.com.vn/cpu-intel-core-i7-14700-intel-lga1700-20-core-28-thread-base-2.1ghz-turbo-5.4ghz-cache-33mb.html, 2026-12-08 |
| Motherboard | Gigabyte B760M DS3H DDR5 | 3,399,000 | https://www.anphatpc.com.vn/mainboard-gigabyte-b760m-ds3h-ddr5.html, 2026-12-08 |
| RAM 16 GB | Kingston FURY Beast RGB 16 GB (2x8 GB) DDR5-5600 | 6,599,000 | https://www.anphatpc.com.vn/ram-pc-kingston-fury-beast-16gb-2x8gb-ddr5-bus-5600-rgb-k2-kf556c40bbak2-16.html, 2026-12-08 |
| RAM 32 GB | Corsair Vengeance RGB 32 GB (2x16 GB) DDR5-5600 CMH32GX5M2B5600C40K | 13,899,000 | https://www.anphatpc.com.vn/ram-corsair-vengeance-rgb-32gb-2x16gb-ddr5-bus-5600mhz-black-cmh32gx5m2b5600c40k.html, 2026-12-08 |
| OS SSD | Kingston NV3 1 TB NVMe PCIe 4.0 (SNV3S/1000G) | 4,289,000 | https://www.anphatpc.com.vn/o-cung-ssd-kingston-nv3-1tb-pcie-4.0-x4-m.2-nvme-snv3s/1000g.html, 2026-12-08 |
| PSU | Corsair RM750e 750 W 80 Plus Gold | 2,690,000 | https://www.anphatpc.com.vn/nguon-may-tinh-corsair-rm750e-750w-atx-3.0-80-plus-gold-full-modul-cp-9020262-na.html, 2026-12-08 |
| Case | Corsair 5000D TG White (CC-9011209-WW) | 3,499,000 | https://www.anphatpc.com.vn/vo-case-may-tinh-corsair-5000d-tg-white-cc-9011209-ww.html, 2026-12-08. Number of 3.5-inch bays NOT verified; check before buying for 3 or more HDDs |
| Recording HDD | WD Purple Pro 10 TB 7200 rpm 512 MB (WD102PURP) | 14,999,000 | https://www.anphatpc.com.vn/o-cung-western-digital-purple-pro-10tb-3.5-inch-sata-3-512mb-cache-7200rpm-wd102purp.html, 2026-12-08. Cross-check: Phong Vu lists the 12 TB WD122PURP at 17,990,000 ("contact" stock), https://phongvu.vn/o-cung-hdd-wd-purple-pro-12tb-3-5-sata3-512mb-cache-7200rpm-wd122purp-tim--s241205223, 2026-12-08. Alternative: Seagate SkyHawk AI 8 TB ST8000VE001 at 12,999,000, https://www.anphatpc.com.vn/o-cung-seagate-skyhawk-ai-8-tb-3.5-st8000ve001-chuyen-dung-cho-camera_id39884.html, 2026-12-08 (1.62M VND/TB vs 1.50M for WD) |
| GPU, RTX 4060 8 GB | MSI GeForce RTX 4060 Ventus 2X White 8G OC | 8,990,000 | https://gearvn.com/products/card-man-hinh-msi-geforce-rtx-4060-ventus-2x-white-8g-oc, 2026-12-08, in stock. The ASUS Dual 4060 EVO OC at 7,990,000 was OUT OF STOCK at https://gearvn.com/products/card-man-hinh-asus-dual-geforce-rtx-4060-evo-oc-8gb-gddr6, 2026-12-08 |
| GPU, RTX 5060 Ti 16 GB | Gigabyte RTX 5060 Ti Windforce OC 16 GB GDDR7 (N506TWF2OC-16GD) | 24,689,000 | https://www.anphatpc.com.vn/vga-gigabyte-rtx-5060-ti-windforce-oc-16gb-gddr7-n506twf2oc-16gd.html, 2026-12-08. Page text also shows 24,999,000; the structured price is used. Search snippets for this card showed about 16.5M; that was stale |
| GPU, RTX 5070 Ti 16 GB | Gigabyte RTX 5070 Ti Windforce SFF 16 GB (N507TWF3-16GD) | 41,689,000 | https://www.anphatpc.com.vn/vga-gigabyte-rtx-5070-ti-windforce-sff-16gb-n507twf3-16gd.html, 2026-12-08. Other 5070 Ti pages on the same retailer show conflicting prices (28-48M); this one is consistent in its structured data |
| PoE switch 16-port | TP-Link TL-SG1016PE (16 ports, 8 PoE+, 110 W) | 4,489,000 | https://www.anphatpc.com.vn/smart-switch-tp-link-tl-sg1016pe-poe-16-cong-voi-8-cong-poe_id25965.html, 2026-12-08 |
| PoE switch 24-port | Ruijie RG-NBS3100-24GT4SFP-P-V2 (24 PoE ports + 4 SFP) | 7,150,000 | https://www.anphatpc.com.vn/thiet-bi-chuyen-mach-ruijie_rg-nbs3100-24gt4sfp-p-v2.html, 2026-12-08. PoE power budget NOT verified |
| Core switch 24-port | TP-Link TL-SG1024D | 2,850,000 | https://www.anphatpc.com.vn/switch-tp-link-tl-sg1024d-24-port-gigabit.html, 2026-12-08 |
| UPS 650 W | APC Easy UPS BVX1200LI-MS 1200 VA / 650 W | 2,790,000 | https://www.anphatpc.com.vn/bo-luu-dien-apc-bvx1200li-ms-easy-ups-1200va.html, 2026-12-08 |
| UPS 1200 W | APC Back-UPS BX2200MI-MS 2200 VA / 1200 W | 5,650,000 | https://www.anphatpc.com.vn/bo-luu-dien-apc-back-ups-bx2200mi-ms-2200va-230v-avr-universal-sockets.html, 2026-12-08 |
| UPS 1980 W | APC SmartConnect SMT2200IC 2200 VA / 1980 W | 21,990,000 | https://www.anphatpc.com.vn/bo-luu-dien-apc-smart-ups-2200va-lcd-rm-2u-230v-smt2200ic.html, 2026-12-08 |

**Scenario A: 8 cameras (4MP, 30 days)**

| Machine | Parts | VND |
|---|---|---|
| VMS PC | i5-14400 5,190,000; B760M DS3H 3,399,000; 16 GB DDR5 6,599,000; NV3 1 TB 4,289,000; RM750e 2,690,000; 5000D 3,499,000; 2 x WD Purple Pro 10 TB 29,998,000 (iGPU for the wall) | 55,664,000 |
| AI server | i5-14400 5,190,000; B760M DS3H 3,399,000; 16 GB DDR5 6,599,000; NV3 1 TB 4,289,000; RM750e 2,690,000; 5000D 3,499,000; RTX 4060 8,990,000 | 34,656,000 |
| Network | TP-Link TL-SG1016PE | 4,489,000 |
| UPS | APC BVX1200LI-MS | 2,790,000 |
| **Total** | | **97,599,000** |

Check: 55,664,000 + 34,656,000 + 4,489,000 + 2,790,000 = 97,599,000.

**Scenario B: 16 cameras**

| Machine | Parts | VND |
|---|---|---|
| VMS PC | same base as A (25,666,000) + 3 x WD Purple Pro 44,997,000 | 70,663,000 |
| AI server | base 25,666,000 + RTX 5060 Ti 24,689,000 | 50,355,000 |
| Network | Ruijie 24-port PoE | 7,150,000 |
| UPS | APC BX2200MI-MS | 5,650,000 |
| **Total** | | **133,818,000** |

Check: 70,663,000 + 50,355,000 + 7,150,000 + 5,650,000 = 133,818,000. (Base 25,666,000 = CPU + board + 16 GB RAM + NV3 + PSU + case = 5,190,000 + 3,399,000 + 6,599,000 + 4,289,000 + 2,690,000 + 3,499,000.)

**Scenario C: 32 cameras**

| Machine | Parts | VND |
|---|---|---|
| VMS PC | i5-14400 5,190,000; B760M DS3H 3,399,000; 32 GB DDR5 13,899,000; NV3 4,289,000; RM750e 2,690,000; RTX 4060 8,990,000; 5 x WD Purple Pro 74,995,000. Chassis with 6+ x 3.5 in bays and extra SATA ports or an HBA: not verified, excluded | 113,452,000 |
| AI server | i5-14400 5,190,000; B760M DS3H 3,399,000; 32 GB DDR5 13,899,000; NV3 4,289,000; RM750e 2,690,000; 5000D 3,499,000; RTX 5070 Ti 41,689,000 | 74,655,000 |
| Network | 2 x Ruijie 24-port PoE 14,300,000 + TL-SG1024D 2,850,000 | 17,150,000 |
| UPS | APC BX2200MI-MS | 5,650,000 |
| **Total (floor)** | | **210,907,000** |

Check: 113,452,000 + 74,655,000 + 17,150,000 + 5,650,000 = 210,907,000.

**Scenario D: 64 cameras**

| Machine | Parts | VND |
|---|---|---|
| VMS PC | same non-storage parts as C (38,457,000) + 10 x WD Purple Pro 149,990,000. Chassis with 10+ x 3.5 in bays and a SATA HBA (a B760M board has few SATA ports): not verified, excluded | 188,447,000 |
| AI server | i7-14700 10,090,000; B760M DS3H 3,399,000; 32 GB DDR5 13,899,000; NV3 4,289,000; 5000D 3,499,000; 2 x RTX 5070 Ti 83,378,000. A 1000 W PSU: not verified, excluded (the 750 W RM750e is too small for two 300 W cards) | 118,554,000 |
| Network | 3 x Ruijie 24-port PoE 21,450,000 + TL-SG1024D 2,850,000 | 24,300,000 |
| UPS | APC SMT2200IC | 21,990,000 |
| **Total (floor)** | | **353,291,000** |

Check: 188,447,000 + 118,554,000 + 24,300,000 + 21,990,000 = 353,291,000. Two cards at x16 plus a chipset x4 slot on the B760M DS3H: slot layout NOT verified. Inference runs fine at x4, but check that two 2-slot cards physically fit.

If the cameras are 1080p at 2 Mbps instead of 4MP at 4 Mbps, drive counts halve: 1, 2, 3 and 5 drives. That saves 14,999,000 / 14,999,000 / 29,998,000 / 74,995,000 VND respectively.

Hard to source in Vietnam: workstation cards (see below), 10+ bay chassis, SAS/SATA HBAs, 20+ TB surveillance drives, and anything for Jetson modules. Consumer RTX cards go in and out of stock at GearVN (the ASUS 4060 was out of stock the day it was checked).

### 7. Single machine at 8 cameras

Technically possible, not recommended for production. Parts: i7-14700 class CPU, 32 GB RAM, RTX 4060 or 5060 Ti, 2 recording HDDs. What breaks:

1. OS conflict: the VMS stack is Windows (WPF client, D3D11VA, FFmpeg, MinIO) and the AI stack is Ubuntu. One box means WSL2 CUDA, Hyper-V GPU partitioning, or dual boot. The third-party AI provider supports Ubuntu; WSL2 would need their written support.
2. GPU contention: the AI model and the wall decoder share the GPU. Inference bursts stall the wall; WSL2 GPU sharing adds jitter. Tracking IDs are sensitive to dropped frames.
3. Single point of failure: an OS update or driver crash on the Windows host stops recording and AI at the same time. On two machines, a failed AI server does not stop recording.
4. Unclean shutdown risk is doubled: a CUDA/driver hang forces a hard reset, which loses the open recording segment.
5. Power/thermal: about 400 W peak in one case with the HDDs next to a GPU.
6. Saving: only about 25-30M VND (the second CPU, board, case, PSU, NVMe). Acceptable for a pilot or demo; not for a customer site.

### 8. UPS sizing

An unclean power-off costs the last segment (and can corrupt the open MP4/TS). The UPS is for orderly shutdown, not for long outages.

Method: sum peak watts, divide by 0.7 for headroom, then check VA. Target at least 10 minutes at typical load for shutdown. Load figures are my estimates, not measured:

| Scenario | VMS PC peak | AI server peak | Switch(es), PCs side only | Sum | UPS chosen |
|---|---|---|---|---|---|
| 8 | about 150 W | about 250 W (4060 115 W TGP + CPU + board) | about 30 W | about 430 W | BVX1200LI-MS, 650 W (peak at 66% of capacity; runtime is short at peak) |
| 16 | about 170 W | about 350 W | about 40 W | about 560 W | BX2200MI-MS, 1200 W |
| 32 | about 280 W | about 480 W | about 90 W | about 850 W | BX2200MI-MS, 1200 W (71% at peak; step up to SMT2200IC if the load is higher) |
| 64 | about 400 W | about 900 W (2 x 300 W cards) | about 150 W | about 1,450 W | SMT2200IC, 1980 W |

- Runtime figures from APC's runtime charts were NOT verified. Check them for the exact model.
- PoE cameras: they can run on a separate UPS if you want recording to continue during an outage; the 64-camera PoE load is about 500 W and would need its own UPS. That is not priced here.
- Configure NUT or APC's own agent on both machines, with shutdown at 30% battery. Set Windows to flush and close recording segments on shutdown event.
- Use a line-interactive UPS with a pure-sine output if the PSU has active PFC (the RM750e does). BX2200MI-MS is a stepped-approximation unit as far as I know; that point was not verified, and APC's spec sheet should be checked.

### 9. GPU options compared

| Family | Examples | VRAM | NVENC/NVDEC | Licence for datacentre | Size / power | In or out |
|---|---|---|---|---|---|---|
| Consumer RTX | RTX 4060, 5060 Ti, 5070 Ti | 8 / 16 / 16 GB | NVENC capped at 12 sessions; NVDEC has no listed cap (support matrix). NVDEC engines: 4060 = 1, 4070 = 1 | Restricted: see warning below | 4060 about 115 W; 5060 Ti about 180 W; 5070 Ti about 300 W (NVIDIA published TGPs, from memory, not re-checked). Dual- to triple-slot, 240-300 mm cards need a normal ATX case | In on price. Out if the licence is read strictly |
| NVIDIA workstation (RTX A / Ada / PRO Blackwell) | RTX A2000 12 GB; RTX 4000 SFF Ada 20 GB; RTX PRO 4000 SFF Blackwell 24 GB | 12 / 20 / 24 GB | RTX 4000 Ada has 2 NVDEC engines; A2000 has 1 | Workstation driver, no GeForce datacentre clause | 70 W class, low-profile, no extra power connector (A2000 and 4000 SFF Ada, from NVIDIA spec, not re-checked) | In for licence and size. Out on price and availability: RTX PRO 4000 SFF Blackwell is 72,699,000 VND; ECC and 24 GB add nothing for YOLO-class models |
| NVIDIA datacentre | L4 (24 GB, 72 W, passive) | 24 GB | 4 NVDEC engines | Datacentre driver | Passive card, needs server airflow | In on licence, decode and power. Out: not sold retail in Vietnam, price not verified |
| Jetson Orin | Orin NX 16 GB (157 TOPS), AGX Orin 64 GB (275 TOPS) | 16 / 64 GB shared | AGX Orin decodes 22 x 1080p30 H.265 (NVIDIA page) | Embedded licence, no datacentre clause | 10-40 W (NX), 15-60 W (AGX) | In for power and size at 8-16 cameras. Out: arm64 JetPack Ubuntu, not an x86 server, so the third-party AI software must be built for aarch64; unified memory shared with the CPU |

Prices for the workstation and Jetson options:

| Item | Price | Source and date |
|---|---|---|
| Leadtek RTX PRO 4000 SFF Blackwell 24 GB | 72,699,000 VND (about 2,766 USD at 26,280) | https://www.anphatpc.com.vn/vga-leadtek-nvidia-rtx-pro-4000-sff-blackwell-24gb-gddr7.html, 2026-12-08 |
| Leadtek RTX 4000 SFF Ada 20 GB | Reported 45,290,000 VND at chinhnhan.vn; page would not load when I re-fetched, so NOT verified. An Phat page shows "contact" | https://chinhnhan.vn/vga-leadtek-nvidia-rtx-4000-sff-ada-generation, 2026-12-08 |
| RTX A2000 12 GB | Hacom reported 15,999,000 online (bulk); I did not fetch the page. NOT verified. An Phat shows "contact" | https://hacom.vn/card-man-hinh-nvidia-rtx-a2000-12gb-bulk, 2026-12-08 |
| Jetson AGX Orin 64 GB dev kit (INTERNATIONAL) | Conflicting: 1,999 USD at SparkFun, 2,199 USD at Stereolabs, 3,499 USD at NVIDIA marketplace per a CNX Software price-change report. NOT verified. At 26,280 the range is about 52.5M to 92M VND | https://www.sparkfun.com/nvidia-jetson-agx-orin-64gb-developer-kit.html, https://stereolabs.com/store/products/nvidia-jetson-agx-orin-developer-kit, 2026-12-08 |
| Jetson Orin NX 16 GB module (INTERNATIONAL) | 1KU price reported as 999 USD (up from 599) by CNX Software; single-unit retailer listing 1,279.99 USD. NOT verified | search result, 2026-12-08 |

WARNING, NVIDIA consumer driver licence: the NVIDIA GeForce software licence, section 2.8, states the software "is not licensed for datacenter deployment." Source: https://www.nvidia.com/en-us/drivers/geforce-license/ (checked 2026-12-08). Eagle-Eyes sells a customer-premise AI server running a GeForce driver around the clock, so the consumer-card BOMs above may fall under that clause. Whether a locked cabinet in a customer's office counts as a "datacenter" is a legal question I cannot settle. The AI server is the exposed machine; the VMS PC's GeForce card is a workstation/client use. Before shipping GeForce cards in a product, get written confirmation from NVIDIA or a local distributor, or use workstation cards (RTX A / Ada / PRO) or Jetson, which carry no such clause. The consumer BOMs here are the cheap option and carry this licensing risk; the workstation option costs 1.7 to 3 times as much per GPU.

## Key design decisions

1. **Bitrate rule.** Design at 4 Mbps per 4MP H.265 main stream (43.2 GB/day per camera) and 2 Mbps per 1080p stream (21.6 GB/day). Always add 15% headroom. Hikvision publishes about 2 Mbps target and 4 Mbps maximum for 4MP H.265+, so this designs at the vendor maximum and the headroom is real. Replace it with a measured value from the real cameras anyway, because it drives roughly half of the total price.
2. **Retention rule.** Disk count = ceil(cameras x 43.2 GB x days x 1.15 / 10,000 GB). At 4MP / 30 days: 2, 3, 5, 10 drives for 8, 16, 32, 64 cameras.
3. **FPS budget rule.** inference fps = sum of per-camera analysis fps. Size for all cameras at 15 fps (120, 240, 480, 960 inf/s), not the average. Do not drop below about 10 fps for line-crossing, counting or dwell rules or the tracker loses IDs.
4. **GPU rule of thumb.** Take a published TensorRT FP16 figure for YOLO11s at 640, halve it for pipeline losses, and pick the smallest card whose sustained rate puts demand at or below 60%. On this basis: RTX 4060 for 8 cameras, RTX 5060 Ti for 16, RTX 5070 Ti for 32, 2 x RTX 5070 Ti for 64. VRAM at 8 GB is enough for a YOLO-class detector at 8-16 cameras; use 16 GB from 32 cameras up (engine contexts and batch buffers).
5. **VMS PC is storage-bound, not CPU-bound.** A mid-range 6P+4E CPU is enough at every size because recording is stream copy. Spend on drives and the chassis that holds them.
6. **Fan-out counting.** MediaMTX pulls 3 streams per camera once (ingest 6.5 Mbps per camera) and serves 3N reader sessions. Count camera-side pulls and reader-side fan-out separately; the recorder reads over loopback and costs the LAN nothing.
7. **Client decode.** NVDEC has no published session cap; the limit is engine throughput. One RTX 4060 NVDEC engine should decode 64 sub-stream tiles (about 341 fps in 1080p-equivalent against a 660 fps Jetson Orin reference). Use the iGPU for 8-16 tiles.
8. **Two machines, not one.** A single box fails on OS mismatch, GPU contention and shared fate; keep one only for pilots.
9. **Licensing before price.** The consumer RTX BOMs are the cheapest and carry the GeForce datacentre clause risk; get written clearance or switch to workstation cards.
10. **JBOD with sharding.** The BOMs use independent volumes with no redundancy to keep cost down. A failed drive loses its cameras. Add RAID only if the customer pays for it.

## Open questions

Prices and facts I could not verify (do not treat as known):

- **Windows 11 Pro licence** for the VMS PC: not looked up. Needs a Phong Vu or GearVN price (or customer volume licence).
- **Chassis with 6+ and 10+ 3.5-inch bays** for the 32 and 64 camera VMS PCs: not priced. The Corsair 5000D's 3.5-inch bay count (used for 8 and 16 cameras) is also not verified. Need a manufacturer spec page and a retailer price.
- **SATA ports / HBA / RAID controller** for 5 and 10 drives (B760M boards have few SATA ports): not priced.
- **1000 W PSU** for the 64-camera AI server: not priced (the Corsair RM850 page returned no usable price).
- **Switch PoE budget** of the Ruijie RG-NBS3100-24GT4SFP-P-V2: not verified; need the Ruijie datasheet. PoE camera power draw of 8 W is an assumption.
- **Onboard NIC speed** of the B760M DS3H and the PCIe slot layout for two GPUs: not verified; need the Gigabyte spec page.
- **RTX 4000 SFF Ada** (45,290,000 VND at chinhnhan.vn per search, page not reloadable), **RTX A2000** (Hacom 15,999,000 per search, page not fetched), **NVIDIA L4** (no Vietnamese retail price), **Jetson Orin NX / AGX Orin** (conflicting international USD prices): all not verified.
- **Cross-retailer check:** only An Phat PC, GearVN and one Phong Vu page were read. Memory Zone, Ha Noi Computer and the Phong Vu GPU, RAM and SSD pages were not checked directly, so the cheapest Vietnamese price per part is unknown. Several search-engine snippets showed lower prices (for example 16.5M VND for the 5060 Ti, 6.5M for a SkyHawk AI 8 TB) that did not match the live product pages, so the retail pages were used.
- **Seagate SkyHawk AI 16 TB and 20 TB, WD Purple Pro 12 TB+:** An Phat shows "contact" for the 16 TB; 20 TB price (28,999,000 per search) not fetched. Larger drives would cut bay counts and could lower the total.
- **RTX 4060 availability:** the ASUS variants were out of stock; only the MSI Ventus 2X White was in stock.
- **GPU throughput:** all fps figures per GPU are estimates from the Ultralytics T4 table and one vendor blog (RTX 5060 Ti); the RTX 4060 and 5070 Ti figures are my interpolation. Needs a measurement on real hardware with the AI provider's actual model and input size.
- **Desktop NVDEC decode throughput** (fps per engine) and the Intel UHD 730 tile count: not found. Needs the NVIDIA Video Codec SDK performance table or a soak test.
- **Bitrate** (4 / 2 Mbps main, 1 Mbps sub, 1.5 Mbps third): the main-stream figure now has a vendor anchor — Hikvision publishes about 2 Mbps target and 4 Mbps maximum for 4MP H.265+, so 4 Mbps is the vendor maximum rather than a guess. The sub and third figures still have none. All of them must be replaced with 24 hours of measurement from the chosen camera model on the real scene, because disks are 42% of the 64-camera total and cost scales linearly with this number.
- **UPS runtime** at the stated loads: not verified; need APC runtime charts for the exact model and the measured wall-socket draw.
- **GeForce licence interpretation** for a customer-premise server: needs written NVIDIA or distributor clarification.
- **Whether the AI vendor supports aarch64 (Jetson)** and Windows/WSL2: not asked.

## Links

- [[Recorder]]
- [[Clip Store]]
- [[VMS Client]]
- [[VMS Service]]
- [[Media Server]]
- [[Observability]]
- [[Stack Version Baseline]]
- [[Integration Contract]] — the AI provider's hardware requirements land here, and whether they
  support aarch64 decides if Jetson is even on the table
- [[Architecture Decisions]] — D17 makes the AI software a purchase, so this note sizes the box it
  runs on, not the software
