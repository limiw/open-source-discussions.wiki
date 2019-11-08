![](https://images.pexels.com/photos/1092671/pexels-photo-1092671.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=750&w=1260)

According to [Kinsta](https://kinsta.com/blog/optimize-images-for-web/), media makes up around 80% of an average website. This means that most of the storage and bandwidth that a site requires is taken up by media. Storing and delivering this much media can quickly become expensive. If your website is unable to deliver media quickly, this cost can include loss of customers as well. 

The easiest solution to this problem is to compress your media. In this article, you’ll learn how media compression can reduce your costs. You’ll also learn about some tools that you can use to compress and optimize your media.

### Why Compress Digital Media?
The primary reasons to compress your media are to consume less storage space and use less bandwidth during file transfers. Smaller file sizes cost less to store in cloud storage and require less hardware on-premises. Requiring less bandwidth means faster transfer speeds for backup, when serving media to website users, and when processing data. 

You can achieve speed and size benefits without any apparent difference in quality and without loss of data. You can also compress almost any media type, including images, video, and audio files. By compressing your media, you can store higher quality media files in the same amount of storage space. You can also deliver [website optimized images](https://cloudinary.com/features/optimization_fast_delivery) and video for a better user experience on your sites. 

### What are Codecs and Compression?
Codecs are devices or programs used to encode or decode media streams or signals. You use codecs to convert media signals so that they can be viewed, played or stored on the devices of your choice. You also use codecs to compress media and gain the benefits detailed above.

There are two types of compression, lossless and lossy. Lossless compression retains all data present in the media. It is often used for archiving or if data will be further processed. Lossy compression eliminates some of the original data. It is often used for web sources and write-once-read-many media, like CDs and DVDs. 

Both types of compression use algorithms to determine how data can be compressed. Lossless algorithms work to reduce file sizes by eliminating unneeded data, like headers and metadata. These algorithms can also identify patterns of duplication in files and replace repetitions with variables to reduce overall size. Lossy algorithms evaluate data based on neighboring values and eliminate details to comply with a user defined quality level.

### 7 Tools for Compressing Digital Media
The following are free, open-source tools that can be used to compress a variety of media. Some are stand alone programs and some are codecs that can be used with applications.

1. [Handbrake](https://handbrake.fr/)

   Handbrake is a video transcoder that you can use on Windows, Mac OS, Linux. When you transcode, you take compressed 
   media, decode it, alter it, and then recompresse it. Alterations can include changing file formats, changing the video 
   size, or changing the bitrate. You use transcoding to optimize video for streaming.

   It includes profiles optimized for specific devices and universal profiles that you can customize. You can use 
   Handbrake to process most video files, including DVD and BluRay, as long as they don’t include copy protection.

   Handbrake can output files as MP4 or MKV employing H.265, h.264, VP8, VP9, or Thedora codecs for video. You can 
   compress audio using MP3, Flac, AC3, Vorbis, or AAC/HE-AAC codecs.

2. [FLAC](https://xiph.org/flac/)

   Free Lossless Audio Codec (FLAC) is a tool that can encode and decode media. You can use it on Windows, Unix-based 
   systems, BeOS, OS/2, and Amiga systems. FLAC has features supporting streaming and archival compression and can be used 
   with additional plug-ins. It is one of the fastest and most widely supported codecs.

   You can use FLAC for real-time decoding. It includes a C and C++ based API that allows you to use the codec with other 
   tools. 

3. [Audacity](https://www.audacityteam.org/)

   Audacity is an audio tool that you can use to record, edit, and compress or decompress audio streams. It includes 
   features for adjusting audio quality and performing spectrogram analysis. You can use Audacity on Windows, Mac OS, and 
   Linux systems.
   With Audacity, you can import and export WAV, AIFF, AU, FLAC, and Ogg Vorbis encoded files. You can also export MP3 
   files using the LAME codec and import or export AC3, M4A/ACC, and WMA files using the FFmpeg library.

4. [WebM](https://www.webmproject.org/about/)

   WebM is a video codec designed for the web. It was created by Google as part of the Alliance for Open Media, an 
   organization dedicated to open-source media technology. With WebM, you can compress video streams with VP8 or VP9 video 
   codecs. You can compress audio streams with Vorbis or Opus audio codecs. 

   WebM is good for preparing media for a wide range of machines since it requires minimal resources for playback. 
   Additionally, it is designed to work with HTML5, making it a good choice for adapting media for future use. HTML5 does 
   not use plugins for media like HTML4 does, meaning that some codecs might become incompatible with web use.

5. [Cineform](https://gopro.github.io/cineform-sdk/)

   Cineform is a 12-bit compression codec for video, designed by GoPro. It was designed to prioritize speed and quality 
   over compression size. With it, you can achieve compression ratios between 10:1 and 4:1. Unlike other video codecs, 
   with Cineform, the bitrate of a video varies according to scene to maintain a standard quality.

   Cineform is used to compress high quality video and is one of the only codecs that can support stereoscopic or 3D 
   media.

6. [ ImageOptim](https://imageoptim.com/api)

   ImageOptim is a tool for compressing and optimizing images for web use. You can use it on Windows, Linux, or Mac OS 
   systems, or via API on web. ImageOptim includes features for progressive rendering and responsive images. Progressive 
   rendering fully loads an image at low quality and then resolves detail according to the available bandwidth. Responsive 
   images are used to adapt images to a variety of screen sizes and resolutions.

   ImageOptim is backwards compatible with JPEG and PNG. You can use it to remove EXIF metadata, including GPS location 
   and camera serial number, embedded thumbnails, comments, and unneeded color profiles. It uses a combination of MozJPEG, 
   pngquant, Pngcrush, 7zip, SVGO, and Zopfli codecs.

7. [FFmpeg](https://www.ffmpeg.org/about.html)

   FFmpeg is a multimedia framework for decoding, encoding, and transcoding media. You can use it with Linux, Mac OS X, 
   and Windows systems. It includes an array of libraries and programs for use with both video and audio. 

   FFmpeg is designed to be used from the command line but you can also use it in combination with other tools. 

### Conclusion
Hopefully, this article clarified how media compression can benefit you and provided you with some useful tools for compression. Even if you aren’t concerned about website optimization, compression can save you space and time. The amount of media being created and consumed on a daily basis is huge. Compression can help you make this volume manageable.
