## Hi, I'm Rifat

I'm a Senior iOS Engineer at Kite Games Studio in Dhaka, Bangladesh. I've been building photo and video apps for the App Store since 2020. Most of my work sits below the UI: Metal render pipelines, AVFoundation compositing, and keeping large media within an iPhone's memory budget.

### What I work on

- **GPU rendering with Metal.** Face retouch, reshape and makeup shaders. Per-frame compositing of video, image and text layers. A theme renderer driven by After Effects exports.
- **Video with AVFoundation.** Custom `AVVideoCompositing` compositors, `AVMutableComposition` timelines, and `AVAssetReader`/`AVAssetWriter` pipelines, such as reversing a video together with its audio.
- **Concurrency and memory.** Actor-isolated renderers and Swift 6 strict concurrency. Proxies and texture budgets so 4K editing doesn't run older devices out of memory.
- **On-device ML in editing pipelines.** Core ML, TensorFlow Lite, MediaPipe and Vision for segmentation, face parsing and landmarks.
- **Shipping.** 10+ App Store apps in UIKit and SwiftUI, with StoreKit 2 subscriptions, Firebase and SwiftData.

### Open source

| Project | |
|---|---|
| [PersistentAVPlayerItem](https://github.com/rifat072/PersistentAVPlayerItem) | A drop-in `AVPlayerItem` that saves progressive and HLS media to disk while it plays. It serves byte-range requests from a sparse cache file, rewrites HLS playlists through a local proxy, shares one download between players and evicts least-recently-used entries. Swift 6, iOS/macOS/tvOS/visionOS, 49 tests. |
| [WordsOfGod](https://github.com/rifat072/WordsOfGod) | A Quran reader for iPhone, iPad and Mac built from one SwiftUI target. It highlights each word as it's recited, and has tajweed colors, verse looping for memorization, tafsir and offline audio. |
| [reelay](https://github.com/rifat072/reelay) | An Android TV player you control from your phone's browser. Media3/ExoPlayer, Compose for TV, and an embedded HTTP/WebSocket server with QR-code pairing. |

### Products

- **[Document Studio](https://document-studio-tau.vercel.app)** is a browser-based document scanner and PDF toolkit I build with a partner. I wrote its WebGL2 computer-vision engine, which runs Canny edge detection, adaptive thresholding, convex-hull page detection and perspective (homography) correction on the GPU.

### At Kite Games Studio

- **Beauty Editor:** face and body retouching. I started the 2024 codebase, built most of its Metal makeup, reshape and relighting tools, and moved its renderer to Swift actors.
- **Slideshow:** a video slideshow maker. I rewrote it in 2026 around a Metal renderer that plays back themes exported from After Effects.
- **Video Editor:** a multi-track timeline editor. I wrote its custom compositor, moved its rendering from OpenGL to Metal, and built reverse playback with audio.

I've led a team of six on Beauty Editor and Video Editor, and I gave an internal talk on modern Swift concurrency.

### Background

B.Sc. in Computer Science and Engineering from KUET. I competed in three ACM ICPC regionals, placed 10th in the 2020 National Collegiate Programming Contest, and have solved 2,000+ algorithm problems.

### Contact

[LinkedIn](https://www.linkedin.com/in/rifat072/) · rifat2704@gmail.com

I'm happy to talk about senior iOS roles, or freelance work on video, camera and graphics-heavy apps.
