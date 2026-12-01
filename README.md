<h1 align="center">
  MVSP: Motion-Grounded Satellite Video Object Tracking<br>
  with Verified State Propagation
</h1>

<p align="center">
  <img src="figure/gif/satsot_car_55.gif" alt="satsot_car_55" width="19.9%"><img src="figure/gif/satsot_car_60.gif" alt="satsot_car_60" width="19.9%"><img src="figure/gif/satsot_car_58.gif" alt="satsot_car_58" width="19.9%"><img src="figure/gif/satsot_car_61.gif" alt="satsot_car_61" width="19.9%"><img src="figure/gif/satsot_train_19.gif" alt="satsot_train_19" width="19.9%">
  <br>
  <img src="figure/gif/legend_row1.png" alt="Legend of row 1" width="100%">
</p>

<p align="center">
  <img src="figure/gif/sv248s_04_000036.gif" alt="sv248s_04_000036" width="19.9%"><img src="figure/gif/sv248s_03_000029.gif" alt="sv248s_03_000029" width="19.9%"><img src="figure/gif/ootb_ship_16.gif" alt="ootb_ship_16" width="19.9%"><img src="figure/gif/ootb_car_40.gif" alt="ootb_car_40" width="19.9%"><img src="figure/gif/ootb_plane_21.gif" alt="ootb_plane_21" width="19.9%">
  <br>
  <img src="figure/gif/legend_row2.png" alt="Legend of row 2" width="100%">
</p>

<p align="center">Tracking results of MVSP (red), the ground truth (green), and the compared trackers of the qualitative figures in the paper, on SatSOT (top) and on SV248S and OOTB (bottom). Each example shows the frame and a zoom window around the target, and yellow numbers give frame indices.</p>

<p align="center">
  <img src="figure/gif/attention_satsot_train_20.gif" alt="Attention of MVSP on SatSOT train_20" width="100%">
  <img src="figure/gif/attention_satsot_train_24.gif" alt="Attention of MVSP on SatSOT train_24" width="100%">
  <img src="figure/gif/attention_satsot_car_31.gif" alt="Attention of MVSP on SatSOT car_31" width="100%">
  <img src="figure/gif/attention_satsot_plane_09.gif" alt="Attention of MVSP on SatSOT plane_09" width="100%">
</p>

<p align="center">Template-to-search attention of MVSP at depths 1, 4, 8, and 12 over frames 2 to 100 of SatSOT sequences. Each row shows the frame with a zoom window, the search region with the ground truth (green) and MVSP (red), and the attention at each depth.</p>

## News

- We created the project page of MVSP.
- We released the tracking results of MVSP on SatSOT, SV248S, and OOTB in <code>results/</code>.
- We released the model weights of MVSP (<a href="https://drive.google.com/file/d/1tjO24fKMzNPMyHjpaOmbZnSS3gVhpBYn/view?usp=sharing">MVSP_weights.zip</a>).
- The code will be released.

## Results

| Benchmark | Pre | NPR | Suc |
| :--- | :---: | :---: | :---: |
| SatSOT | 0.748 | – | 0.595 |
| SV248S | 0.912 | – | 0.636 |
| OOTB | 0.906 | 0.875 | 0.732 |

<p align="justify">The <code>results/</code> folder holds the tracking results of all 463 sequences, with one text file per sequence and one <code>x,y,w,h</code> box per frame. In the tables below, bold marks the best value of each column.</p>

### Comparison with generic video trackers on SatSOT

| Tracker | Venue | Cue/Backbone | Setting | Pre | Suc |
| :--- | :--- | :--- | :--- | :---: | :---: |
| TransT | CVPR 2021 | Static/ResNet-50 | 256-Default | 0.487 | 0.379 |
| STARK | ICCV 2021 | Temporal/ResNet-50 | 320-ST50 | 0.387 | 0.328 |
| OSTrack | ECCV 2022 | Static/ViT-Base | 256-Default | 0.475 | 0.390 |
| SeqTrack | CVPR 2023 | Temporal/ViT-Base | 256-Default | 0.490 | 0.408 |
| AQATrack | CVPR 2024 | Temporal/HiViT-Base | 256-Default | 0.533 | 0.417 |
| EVPTrack | AAAI 2024 | Temporal/HiViT-Base | 224-Default | 0.501 | 0.406 |
| ARTrackV2 | CVPR 2024 | T+M/ViT-Base | 256-Default | 0.626 | 0.478 |
| AVTrack | ICML 2024 | Static/ViT-Tiny | 256-Default | 0.444 | 0.381 |
| SSTrack | AAAI 2025 | Temporal/ViT-Base | 256-Default | 0.514 | 0.405 |
| ORTrack | CVPR 2025 | Static/DeiT-Tiny | 256-Default | 0.460 | 0.380 |
| FARTrack | ICLR 2026 | T+M/ViT-Tiny | 224-Default | 0.565 | 0.432 |
| LETrack | CVPR 2026 | Temporal/DeiT-Tiny | 256-Default | 0.498 | 0.386 |
| UTPTrack | CVPR 2026 | Temporal/ViT-Base | 384-Default | 0.523 | 0.420 |
| TGTrack | CVPR 2026 | Temporal/Fast-iTPN-B | 256-Default | 0.490 | 0.412 |
| UETrack | CVPR 2026 | Static/Fast-iTPN-T | 224-Base | 0.551 | 0.444 |
| RELO | ICML 2026 | Temporal/Fast-iTPN-L | 256-Default | 0.543 | 0.443 |
| **MVSP** | Ours | Motion/ViT-Base | 256-Default | **0.748** | **0.595** |

### Comparison with satellite video trackers on SatSOT

| Tracker | Venue | Cue/Framework | Rep./Device | Pre | Suc |
| :--- | :--- | :--- | :--- | :---: | :---: |
| CFME | TGRS 2020 | Motion/CF | HC/CPU | 0.564 | 0.422 |
| CPKF | TGRS 2022 | Motion/CF | HC/CPU | 0.595 | 0.466 |
| RAMC | RS 2022 | Motion/CF | HC/CPU | 0.510 | 0.372 |
| DF | JSTARS 2022 | Motion/CF | HC/CPU | 0.560 | 0.436 |
| SiamMDM | TGRS 2023 | T+M/Siamese | DL/GPU | 0.592 | 0.461 |
| SiamTM | RS 2023 | Static/Siamese | DL/GPU | 0.598 | 0.466 |
| DOCPF | TGRS 2024 | Motion/CF | HC/CPU | 0.611 | 0.481 |
| TATrans | TGRS 2024 | Static/Transformer | DL/GPU | 0.556 | 0.448 |
| MACF | TGRS 2024 | Motion/CF | HD/GPU | 0.637 | 0.495 |
| SiamS<sup>2</sup>F | TGRS 2025 | Temporal/Siamese | DL/GPU | 0.602 | 0.487 |
| SiamTITP | TIP 2025 | T+M/Siamese | DL/GPU | 0.649 | 0.513 |
| STAR | TGRS 2025 | T+M/ViT | DL/GPU | 0.639 | 0.537 |
| MemTrack | ISPRS J. 2025 | T+M/ViT | DL/GPU | 0.716 | 0.570 |
| RDTracker | TMM 2026 | Temporal/DiMP | DL/GPU | 0.646 | 0.501 |
| SPTrack | JSTARS 2026 | T+M/ViT | DL/GPU | 0.632 | 0.499 |
| SiamGM | arXiv 2026 | Motion/Siamese | DL/GPU | 0.644 | 0.476 |
| **MVSP** | Ours | Motion/ViT | DL/GPU | **0.748** | **0.595** |

<p align="justify">Cue is what a tracker uses besides the current frame, a static template (Static), temporal appearance (Temporal), target motion (Motion), or both (T+M). Setting is the search size and configuration, CF a correlation filter, and HC, DL, and HD handcrafted, deep, and hybrid features.</p>

### Comparison on SV248S and OOTB

| Tracker | Venue | SV248S Pre | SV248S Suc | OOTB Pre | OOTB NPR | OOTB Suc |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| *Generic video trackers* |  |  |  |  |  |  |
| TransT | CVPR 2021 | 0.381 | 0.173 | 0.711 | 0.698 | 0.550 |
| STARK | ICCV 2021 | 0.257 | 0.130 | 0.610 | 0.601 | 0.477 |
| OSTrack | ECCV 2022 | 0.314 | 0.152 | 0.665 | 0.650 | 0.515 |
| SeqTrack | CVPR 2023 | 0.366 | 0.161 | 0.726 | 0.720 | 0.550 |
| AQATrack | CVPR 2024 | 0.465 | 0.200 | 0.773 | 0.741 | 0.579 |
| EVPTrack | AAAI 2024 | 0.461 | 0.194 | 0.741 | 0.722 | 0.562 |
| ARTrackV2 | CVPR 2024 | 0.524 | 0.224 | 0.823 | 0.782 | 0.598 |
| AVTrack | ICML 2024 | 0.364 | 0.177 | 0.647 | 0.665 | 0.519 |
| SSTrack | AAAI 2025 | 0.474 | 0.198 | 0.755 | 0.751 | 0.530 |
| ORTrack | CVPR 2025 | 0.382 | 0.175 | 0.668 | 0.666 | 0.524 |
| FARTrack | ICLR 2026 | 0.456 | 0.196 | 0.735 | 0.722 | 0.566 |
| LETrack | CVPR 2026 | 0.455 | 0.189 | 0.700 | 0.682 | 0.557 |
| UTPTrack | CVPR 2026 | 0.365 | 0.164 | 0.754 | 0.735 | 0.613 |
| TGTrack | CVPR 2026 | 0.308 | 0.164 | 0.761 | 0.730 | 0.609 |
| UETrack | CVPR 2026 | 0.393 | 0.177 | 0.770 | 0.749 | 0.626 |
| RELO | ICML 2026 | 0.334 | 0.163 | 0.772 | 0.731 | 0.604 |
| *Satellite video trackers* |  |  |  |  |  |  |
| CFME | TGRS 2020 | 0.426 | 0.290 | 0.753 | 0.714 | 0.610 |
| CPKF | TGRS 2022 | 0.829 | 0.537 | 0.796 | 0.772 | 0.512 |
| RAMC | RS 2022 | 0.707 | 0.384 | 0.781 | 0.703 | 0.598 |
| DF | JSTARS 2022 | 0.837 | 0.525 | 0.758 | 0.747 | 0.623 |
| DOCPF | TGRS 2024 | 0.830 | 0.547 | 0.804 | 0.776 | 0.514 |
| TATrans | TGRS 2024 | 0.618 | 0.339 | 0.664 | 0.695 | 0.518 |
| SiamS<sup>2</sup>F | TGRS 2025 | 0.757 | 0.506 | 0.807 | 0.795 | 0.486 |
| SiamTITP | TIP 2025 | 0.826 | 0.544 | 0.827 | 0.798 | 0.605 |
| STAR | TGRS 2025 | 0.774 | 0.523 | 0.846 | 0.826 | 0.678 |
| MemTrack | ISPRS J. 2025 | 0.829 | 0.543 | 0.887 | 0.848 | 0.694 |
| SPTrack | JSTARS 2026 | 0.776 | 0.475 | 0.834 | 0.834 | 0.567 |
| **MVSP** | Ours | **0.912** | **0.636** | **0.906** | **0.875** | **0.732** |

<p align="justify">The satellite video trackers are those with results on both benchmarks.</p>

### Precision and success plots

<p align="center">
  <img src="figure/curves_satsot.png" alt="Precision and success plots on SatSOT" width="100%">
  <br>SatSOT, with the satellite video trackers
</p>

<p align="center">
  <img src="figure/curves_sv248s.png" alt="Precision and success plots on SV248S" width="100%">
  <br>SV248S, with the generic and satellite video trackers
</p>

<p align="center">
  <img src="figure/curves_ootb.png" alt="Precision and success plots on OOTB" width="100%">
  <br>OOTB, with the generic and satellite video trackers
</p>

### Attribute-based evaluation on SatSOT

<p align="center">
  <img src="figure/attributes_satsot.png" alt="Attribute-based results on SatSOT" width="100%">
</p>

<p align="justify">Pre and Suc on the 11 attributes of SatSOT for MVSP and the compared satellite video trackers. Each attribute axis runs from the lowest to the highest value of all trackers.</p>

### Qualitative results

<p align="center">
  <img src="figure/qualitative_satsot.jpg" alt="Tracking examples on SatSOT" width="100%">
</p>

<p align="justify">Tracking examples on five SatSOT sequences, car_55, car_60, car_58, car_61, and train_19 from top to bottom. Yellow numbers give frame indices. Panels without a ground truth box show full occlusions.</p>

<p align="center">
  <img src="figure/qualitative_sv248s_ootb.jpg" alt="Tracking examples on SV248S and OOTB" width="100%">
</p>

<p align="justify">Tracking examples on SV248S (04_000036 and 03_000029) and OOTB (ship_16, car_40, and plane_21). Yellow numbers give frame indices.</p>

## Citation

If you find MVSP useful in your research, please consider citing our paper. This entry will be updated after publication:

```bibtex
@article{mvsp2026,
  title   = {MVSP: Motion-Grounded Satellite Video Object Tracking with Verified State Propagation},
  year    = {2026},
  note    = {Under review}
}
```

## Acknowledgements

<p align="justify"><b>Compared trackers.</b> We thank the authors of the trackers compared in this work. The generic video trackers are TransT, STARK, OSTrack, SeqTrack, AQATrack, EVPTrack, ARTrackV2, AVTrack, SSTrack, ORTrack, FARTrack, LETrack, UTPTrack, TGTrack, UETrack, and RELO. The satellite video trackers are CFME, CPKF, RAMC, DF, SiamMDM, SiamTM, DOCPF, TATrans, MACF, SiamS<sup>2</sup>F, SiamTITP, STAR, MemTrack, RDTracker, SPTrack, and SiamGM.</p>

<p align="justify"><b>Benchmarks.</b> We thank the creators of <a href="https://doi.org/10.1109/TGRS.2022.3140809">SatSOT</a>, <a href="https://github.com/xdai-dlgvv/SV248S">SV248S</a>, <a href="https://github.com/YZCU/OOTB">OOTB</a>, and <a href="https://doi.org/10.1109/TGRS.2024.3501380">SatSOT-train</a> for providing the benchmarks and their evaluation toolkits.</p>

