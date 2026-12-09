# Computer vision and OCR

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** OpenCV, Pillow or Tesseract.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**realtime_ndt_scan_matcher (TIER IV's Rust port of Autoware's NDT scan matcher)**](tier4-realtime-core.md) | ROS-free, no_std-capable Rust port of Autoware's NDT lidar scan matcher; 0.08x-0.77x the C++ kernel's worst-case align time and a 5x lower median on real on-map frames. | A | ✅ Holds up |
| [**ultrafast-pycocotools (bit-exact Rust replacement for pycocotools' COCO evaluation)**](developer0hye-ultrafast-pycocotools.md) | A drop-in COCO/COCOeval replacement whose Rust core reproduces pycocotools' metric arrays bit for bit, 25-91x faster on COCO val2017 with far less memory. | A | ✅ Holds up |
| [**augrs (Rust image augmentation for Python, Albumentations-style)**](dat-cool-repo-augrs.md) | Rust image-augmentation library for Python that runs an Albumentations-style detection pipeline about 2x faster per thread and scales across threads without worker processes. | C | ✅ Holds up |
| [**digitopo (Rust digital-topology library for Python: simple points, skeletons, topological watershed)**](alainlebret-digitopo.md) | A Rust port of the Pink digital-topology library with identical results; point classification is about 25x faster single-threaded and up to 156x on 11 cores. | C | ✅ Holds up |
| [**EventCV (event-camera processing library)**](eventlab-team-eventcv.md) | Rust-backed Python library for event cameras; builds frame representations 2.8-3.7x faster than Tonic or evlib and decodes files 1.1-3.2x faster than the best reader per format. | C | ✅ Holds up |
| [**hotcoco (Rust drop-in replacement for pycocotools, with LVIS, panoptic and tracking metrics)**](derekallman-hotcoco.md) | A Rust COCO evaluator with pycocotools' API and bit-identical metric arrays, 58-133x faster than pycocotools on COCO val2017, plus LVIS, Open Images, panoptic, semantic and tracking metrics. | C | ✅ Holds up |
| [**visloc-rs (structure from motion and visual SLAM in Rust)**](rsasaki0109-visloc-rs.md) | A pure-Rust structure-from-motion and SLAM stack whose COLMAP-port mapper maps the ETH3D DSLR scenes about 7x faster than COLMAP 4.2 on the same matches, at the same accuracy. | C | ✅ Holds up |
| [**kornia-rs (computer vision library, Rust with Python bindings)**](kornia-kornia-rs.md) | Rust computer vision library with Python bindings whose own Jetson benchmarks beat cv2 by 1.4x-4x on most image ops, tie it on JPEG and color conversion, and overstate the rest. | A | 🟡 Holds up in part |
| [**Faint Light (plate solver)**](fschuindt-faint-light.md) | Rust plate solver serving astrometry.net's Nova API from the same index files; 32x faster than astrometry.net as installed, about 6x faster than its solver alone. | C | 🟡 Holds up in part |
| [**fast_morphology (image erosion/dilation, against OpenCV)**](awxkee-fast-morphology.md) | Pure-Rust morphology with arbitrary structuring elements; 3-7.5x faster than IPP-less OpenCV on large kernels, slower on x86 at 9x9. | C | 🟡 Holds up in part |
| [**Vidformer (drop-in cv2 video rendering accelerator)**](ixlab-vidformer.md) | A cv2-compatible shim that records an OpenCV video script and renders it in a parallel Rust engine; its paper shows 2-3x faster full renders and playback that starts in under half a second. | C | 🟡 Holds up in part |
| [**nude-rs (nude crate: skin-region nudity detection)**](kpcyrd-nude-rs.md) | Rust port of the nude.js/nude.py skin-region heuristic; the README's chart shows it classifying images far faster than both, with no published figures. | D | 🟡 Holds up in part |
| [**RapidTag (Rust ArUco / AprilTag marker detector for Python)**](sujithchristopher-rapidtag.md) | An OpenCV-free Rust ArUco/AprilTag detector with pixel-identical corners; about 1.6x faster than OpenCV per frame, with the larger batch figure coming from multi-core vs one-at-a-time. | D | 🟡 Holds up in part |
| [**SpectRust (locate an image on screen)**](bullesta-spectrust.md) | Pure-Rust template search on screenshots, 53 ms vs 150 ms for PyAutoGUI on one icon search. | D | 🟡 Holds up in part |
| [**RustO! (pure-Rust OCR on PaddleOCR models, against Python PaddleOCR)**](byrizki-rusto-rs.md) | Pure-Rust OCR on PaddleOCR models: far smaller binary and memory, but with the same model its published latency is 1.8x Python PaddleOCR's. | C | ❌ Doesn't hold up |
