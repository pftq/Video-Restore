# Video-Restore
Repairs deterioration in video based on reference images or starting frames.

Download here: https://github.com/pftq/Video-Restore/releases/tag/20261230<br>
You may also find these useful (one-click to download all [here](https://drive.google.com/drive/folders/1nvQFC5uwsZlf-82LuskCP-qut9xHw-lt?usp=sharing)):\
• [Video Player](https://github.com/pftq/Video-Player) (extremely fast, no bloat, stripped-down from other tools)\
• [Video Compare](https://github.com/pftq/Video-Compare) (to check export errors, differences, etc)\
• [MP4 Audio Delay Fix](https://github.com/pftq/MP4-Audio-Delay-Fix) (20ms delay at start of file)\
• [Video Frame Sync](https://github.com/pftq/Video-Frame-Sync) (syncing 2 files that drift out of sync)\
• [Video Color Match](https://github.com/pftq/VideoColorMatch) (correcting color grading drift)\
• [Video Mask](https://github.com/pftq/Video-Mask) (mask, sync, color-correct, and merge changes in one tool)\
• [Video Splicer](https://github.com/pftq/Video-Splicer) (trim or join MP4s without re-encoding)\
• [Video To Selective Color](https://github.com/pftq/Video-To-Selective-Color) (selectively leave things in color on black-and-white video)\
• [Video Freckles Remover](https://github.com/pftq/Video-Freckles-Remover) (basic skin airbrushing/cleanup)\
• [Video Debanding](https://github.com/pftq/Video-Debanding) (fixes jagged banding from overprocessing/compression)\
• [Adobe CS5 MP4 Fix for Color Tint](https://github.com/pftq/Adobe-CS5-MP4-Fix-for-Color-Tint) (fixes the pink tint old Premiere adds to MP4s)\
• [Screencaps Generator](https://github.com/pftq/Screencaps-Generator) (smart screencaps selection + gallery grid sheet)

This fixes degradation to a video in various forms - color tinging, loss of detail, fuzziness, color drift, oversaturation, color burn, etc.  A lot of this happens particularly if you keep trying to edit the same video clip repeatedly with AI tools like Seedance or WAN VACE.


The below video clip starts off ok on both sides but the original gradually deteriorates while the repaired version restores the neutral color of the walls, skin tone, details, etc.

https://github.com/user-attachments/assets/82b4d65e-cdd8-434b-9f56-9dc12087d458


<img width="1298" height="645" alt="image" src="https://github.com/user-attachments/assets/cbc3264a-1107-48a4-a45e-3ceac6102cf7" />

<img width="546" height="248" alt="image" src="https://github.com/user-attachments/assets/21acf916-9c03-48d4-8962-163651ea7d7a" />

<img width="548" height="243" alt="image" src="https://github.com/user-attachments/assets/3b20e3ac-94c2-4ba0-a2cf-ccda68ddffa6" />

<img width="1296" height="584" alt="image" src="https://github.com/user-attachments/assets/51b2a73a-4963-4049-a10c-774836363ba4" />


<img width="1296" height="584" alt="image" src="https://github.com/user-attachments/assets/4aad795f-3731-4249-a4cf-eb2fa71cf243" />


Credits:

Microsoft Visual C++, native application and processing engine

Windows API / GDI+, desktop interface and video previews

OpenCV, image processing, motion tracking, and optical flow

FFmpeg, video and audio decoding, encoding, and export

[GFPGAN 1.4](https://github.com/TencentARC/GFPGAN) by Tencent ARC, facial detail restoration

[FaceFusion](https://github.com/facefusion/facefusion-assets), ONNX conversion of GFPGAN, further optimized for VideoRestore

[YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) by Shiqi Yu, face detection

Microsoft ONNX Runtime / DirectML, GPU-accelerated model inference

NumPy / PCG, adapted random number generation for film grain synthesis

JSON for Modern C++ / zlib, embedded project settings and compression
