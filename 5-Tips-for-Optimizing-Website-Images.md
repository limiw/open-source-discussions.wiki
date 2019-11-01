
![](https://cdn.pixabay.com/photo/2016/08/26/18/19/responsive-1622825_960_720.png)

Website users expect consistently fast site loading and performance. For websites and web interfaces to be effective, they must load quickly and smoothly. If sites are slow or unreliable, users will choose other options.

[HTTP Archive](https://httparchive.org/reports/page-weight#bytesImg) found that 50% of data transferred when fetching a website is from images. Image optimization can decrease your file sizes and speed loading times, boosting your overall site performance. In this article, you’ll learn some tips for optimizing images to ensure that your customers get the best user experience possible.

## 5 Tips for Optimizing Website Images

There are many ways to optimize images for your website, below, you’ll find a review of some of the most valuable practices. 

**1. Consider Replacing Images**

Before altering your images, it’s important to consider if images are even necessary. You might be able to get the same graphic result using CSS or web fonts. [ CSS images and CSS animations](https://dev.to/agathacco/how-to-create-pure-css-illustrations-and-animate-them---part-1-1j1k) can produce visuals that look sharp regardless of display resolution or zoom. 
Web fonts can provide greater usability and enable you to select, search, and resize text. Encoding text in images does not have this functionality and is more difficult to change. These options load significantly faster than images and can make responsive web design easier.

**2. Choose Between Vector and Raster**

If you decide you must use images to achieve your desired effect, you’ll need to choose between vector and raster images. 

Vector images use lines, points, and polygons to define an image. This image type is ideal for simple, geometric images like logos, text, or icons. Vector images are resolution and zoom independent, making them good for multiple screen sizes.

You can optimize vector images by minifying the image with tools like [ svgo](https://github.com/svg/svgo). Minifying images removes unnecessary metadata and generally reduces image size by at least half. 

Raster images use pixels in a grid to define an image. This image type is ideal for photos and complex images. Raster images don’t scale cleanly but do provide photorealistic graphics.
	
You can optimize raster images by reducing “bit-depth”. You accomplish this by defining a smaller palette of available colors for your image in image properties. If possible, reserve 32-bit (16M colors) color for complex images, like those with gradients. Smaller bit sizes allow for fewer colors, but typically work fine for less complex images. Changing the bit-depth can significantly reduce the size of your images.

You can also optimize raster images with “delta encoding”. Delta encoding stores a value for the difference in color between adjacent pixels. If neighbor pixels are the same, you don’t need to store duplicate information, reducing file size. Delta encoding can be maximized if you use tools that [automatically remove backgrounds](https://cloudinary.com/blog/with_automatic_video_subtitles_silence_speaks_volumes). By replacing a complex background with a simple one, such as a single color, you can significantly reduce file size.

**3. Compress Your Images**

To compress your images, you can use either lossy or lossless compression. Lossy compression creates an approximate representation of your image by taking only parts of the data from an image. When you use lossy compression, the unused data is lost. You can accomplish lossy compression with an image editor like Photoshop or Gimp. 

Lossless compression correlates similar features in an image to variables or references, reducing repetition of information. This type of compression maintains image quality and all information, but requires decompression for rendering. You can accomplish lossless compression with tools like [Tiny PNG](https://tinypng.com/).

When optimizing images, you can process with lossy filters first to eliminate excess pixel data. Then you can use lossless to compress the remaining data. The type you use will depend on the final desired result. For example, a photography site might only use lossless while a cooking blog might use both.

**4. Choose the Correct Raster Format**

When using raster images there are three universally supported formats you can choose: GIF, JPEG, and PNG. Most image creation programs allow you to save your graphics in any of these three formats. 

GIFs employ a color palette that is limited to 256 colors and don’t compress well. Choose GIFs only if you need animation. 

JPEGs are the best option for optimizing your images. This image format employs a combination of lossy and lossless compression. You can also manually adjust image quality to balance with your desired file size.
	
PNGs use lossless compression and have the largest file size. This image format can be used to create transparent backgrounds, which cannot be done in JPEG. Choose PNGs if you need fine detail and high resolution images. The most common use case for PNGs is logos.

You can also use the WebP or JPEG XR formats, which offer more efficient compression. Keep in mind, these formats are not supported by all browsers. To serve these images correctly you need to add additional logic to your server or application.

**5. Size Images Correctly**

It is important to size your images correctly. If resizing happens in the browser because your image size is bigger than the display size, it will take longer to render. To avoid this, size your images according to display size whenever possible.

To optimize your site for a range of displays, you can use the HTML `<picture>` element. This element enables you to define which version of an image should be used for various devices or displays. The `<picture>` element contains multiple `<source>` elements with various image options and a fallback `<img>` element. The source elements vary according to display size. 
```
<picture>
    <source srcset="/media/examples/surfer-240-200.jpg"
            media="(min-width: 800px)">
    <img src="/media/examples/painted-hand-298-332.jpg" />
</picture>
```

When your web page is loaded, the user client selects which image to load based on _srcset_, _media_, and _type_ attributes. These attributes are defined in each `<source>`. You can use `<picture>` to offer different image formats, dimensions, or resolutions. A downside to note: the `<picture>` element doesn’t work in IE browsers.

## Conclusion
Now that you know what your image optimization options are you can begin maximizing your website performance. As a next step, consider auditing your site with [WebPageTest.org](https://www.webpagetest.org/) or [Lighthouse](https://developers.google.com/web/tools/lighthouse/). These tools can spotlight images that would benefit from optimization, and can provide you with recommendations for further optimization.
