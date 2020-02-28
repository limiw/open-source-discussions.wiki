![Source](https://cdn.pixabay.com/photo/2016/09/21/11/31/youtube-1684601_960_720.png)
[Source](https://cdn.pixabay.com/photo/2016/09/21/11/31/youtube-1684601_960_720.png)

In this article, you will learn how video encoding works, what are the two main compression types. You’ll also learn about interframe compression, including keyframe, P-frame, and B-frame.

## How Does Video Encoding Work?
Video encoding works via codecs that contain algorithms according to which data is processed. Codecs, short for encode or decode are hardware or software that you use to transform or [compress video](https://cloudinary.com/blog/how_to_automate_compression_of_video_files_with_one_line_of_code). 

When you encode video, the algorithm that you use evaluates the data in your video stream and applies any changes specified within. This could mean changing the structure of data, rearranging data, or removing data depending on the type of encoding you’re performing.

### What are Codecs?
Codecs are effectively containers for video transformation or compression standards. There are a wide variety of codecs available with varying degrees of support. Some of the most common codecs include H.264, RV40, and VP9.

When you encode videos, you use codecs such as those mentioned above to transform your video data. You also typically use audio codecs to transform audio streams tied to your video. Common audio codecs include MP3, FLAC, and WAV.

One thing to keep in mind is that encoded video is enclosed within containers. These containers include video streams, audio streams, metadata, title tracks, and codecs. A container does not determine how videos are encoded or decoded. Instead, it acts as an interface between decoded data and video players. 

Common containers include MOV, AVI, MKV, and MP4. Although some containers have the same name as codecs, such as FLAC, these are two different things.

## Lossy Compression vs Lossless Compression
While you may need to use encoding just to change formats, it is more common that encoding is performed primarily for compression. There are two main methods you can use to compress video, depending on the codec you use.

**Lossy Compression**

Lossy compression reduces file size by permanently removing data that is deemed unnecessary. This data may include metadata, color depth data, or individual frames or pixels. Lossy compression always results in a reduction of video quality but this reduction is typically unnoticeable to viewers. Lossy compression is useful for video streaming, website use, personal storage, and conversion to physical media, such as DVD. Lossy compression is the most commonly used compression method for videos.

Advantages of lossy compression include:

* Significantly reduces file size
* Can be performed relatively quickly

Disadvantages of lossy compression include:

* Compressed information is permanently lost
* Video quality is reduced

**Lossless Compression**

Lossless compression typically reduces file size by replacing repeating data patterns with references. Algorithms in your codec evaluate video data to determine replicating patterns. Algorithms then replace all secondary pattern instances with a reference to the retained pattern.
Alternatively, lossless compression may be performed by changing the format of data to a format that takes up less bit space. Common lossless compression techniques include Lempel-Ziv-Welch, Run Length Encoding, and [Huffman Coding](https://www.techiedelight.com/huffman-coding/).

Unlike lossy compression, lossless compression preserves all data from your original file. This enables you to restore the file to its original format at any time. Lossless compression is useful for archiving or for reducing the size of video masters.

Advantages of lossless compression:

* All data is retained
* Video quality is fully preserved
* Suitable for master copies

Disadvantages of lossless compression:

* Size reduction is smaller than with lossless
* Takes longer to perform

## Interframe Compression
A compression variation that can be either lossy or lossless is interframe compression. This method evaluates videos and identifies data that is redundant between frames. Frames are the individual images that make up video. 

Depending on the framerate (frames per second) of your video, many of your frames are nearly identical. Interframe uses this trait to reduce the amount of data that needs to be stored. You can perform interframe compression with codecs like H.264 or Ogg Theora. 

To better understand how this process works, you should understand the three frame types that are involved—keyframes, p-frames, and b-frames.

**Keyframe**

Keyframes, also known as i-frames, are unmodified video frames. There are multiple keyframes within a video stream, determined by how it is streamed or created.

**P-frame**

P-frames are frames that occur after the keyframe and are predicted from it or another earlier frame. P-frames only contain information that has changed since the previous frame. These frames are expressed as transformation coefficients or motion vectors that are applied during decoding. P-frame prediction typically produces around a 50% reduction in size. 

A good example case for p-frame prediction is a video of a newscaster or presentation. In these videos, the video background is likely to be fairly static with minimal foreground movement. P-frames in these videos are likely to exclude background information and only contain the parts of the presenter that are moving.

**B-frame**

B-frames are frames that are predicted using information from both previous and subsequent frames. These frames contain only information that is unique to that frame. Like p-frames, b-frames are expressed as transformation coefficients or motion vectors. B-frame prediction typically provides an additional 50% reduction from p-frames. Keep in mind, however, b-frames are only used when your [encoding profile](https://en.wikipedia.org/wiki/Advanced_Video_Coding) is set to above baseline. 

## Conclusion
Video encoding is a process that enables file size and format changes. It is typically implemented by codec tools, which can encode and decode files. There are two main compression types: lossy, which reduces file size at the expense of quality, and lossless, which achieves marginal file reduction but maintains high quality. 

Interframe compression can be applied with either lossy or lossless compression. This compression method scans frames and reduces redundant data. Whichever encoding method you use, make sure that you keep a master file of each video, and compress only copies.

