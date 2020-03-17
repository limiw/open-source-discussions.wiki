![](https://cdn.pixabay.com/photo/2019/03/01/17/49/speed-4028234_960_720.jpg)

Video and images are the main components of any modern website payload. A typical web page consists of around [68% images](https://www.clickz.com/average-mobile-webpage-is-now-2-2mb-67-is-images-lets-trim-the-fat/109268/). Unfortunately, these components can take significant bandwidth to transfer. Bandwidth requirements can slow down website response time and affect site performance if media is served all at once. 

Fortunately, lazy loading is a solution that enables you to keep initial page load times low without affecting the content. This article reviews the process of lazy loading of images including techniques and libraries you can use. 

## What Is Lazy Loading?
Lazy loading of a website is an optimization approach that delays the loading of images and other resources until a user scrolls over them. Website images are not immediately downloaded at page load time. Rather, a placeholder marks where media will reside on a page once loaded.

## Why Should You Care About Lazy Loading of Images?
While some other media optimization strategies can help you boost performance, these strategies require altering images. For example, removing backgrounds from images to reduce file size. In contrast, lazy loading enables you to retain images “as is”, while still boosting performance.   

There are a lot of good reasons for considering lazy loading of images. The following list reviews some of these reasons.

* **JavaScript Document Object Model (DOM) loading**—websites that use JavaScript to display content have to quickly load the DOM. Usually a JavaScript code starts running only after the DOM loads completely. Lazy loading can help offset this delay by prioritizing currently needed images.
* **Bandwidth**—lazy loading works only when a user scrolls over an image. If a user never scrolls over specific images, they will never be loaded. As a result, you can save huge amounts of bandwidth. 
* **Processing resources**—the browser decodes and renders all downloaded media resources. Lazy loading helps you prevent a waste of system resources like battery and processing time.

## Lazy Loading Techniques
The following techniques can help you quickly and easily add lazy loading functionality to your sites. 

**Inline images using the Intersection Observer API**

[The Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) enables you to easily detect the visibility of an element and the relative visibility of two elements. The API eliminates the need to add visibility detection features in the code. Developers just need to decide what to do with the detected element. 

The basic markup for lazy loading an image looks like this:

Identifies the images that require a lazy load

`<img class="lazy" `

Defines the image that will appear when the page loads 

`src="original-image.jpg" `

data-srcset and data-src contain the path to the lazy load images

`data-src="lazy-load-image1.jpg" data-srcset="lazy-load-image2.jpg 2x,` 

`lazy-load-image1.jpg 1x" `

A description of the image

`alt="Lazy image">`

Not all browsers support intersection observers. You have to use the [polyfill](https://github.com/w3c/IntersectionObserver/tree/master/polyfill) library to get native support in all browsers.

**Inline images using JavaScript event handlers**

This technique uses event listeners on Javascript events like `resize`, `scroll`, and `orientationChange`. The `resize` event indicates a change in the browser window size. The `orientationChange` event indicates a rotation of the device from portrait mode to landscape or vice versa. The `scroll` event checks when a user scrolls the page. 

In such situations, you can find all the images that require a lazy load by scanning the user's visible area of a web page. This is done by checking the image window height, top offset or the document scroll down. If one of these features are in the visible area, the script takes the image URL from the `data-src` attribute and puts it in the `src` attribute. This triggers the lazy load of an image. The script removes the event listeners after the complete load of all images. 

**Lazy loading using CSS background images**

The browser builds the DOM tree and the CSSOM (CSS Object Model) tree before loading a CSS background image. This enables the browser to decide if the CSS style is relevant to the DOM node in the current document. 

The browser does not load the background image if the CSS rule that specifies the image is not applicable to the document element. As a result, the browser automatically applies the CSS background image property to an element, only when the image comes into the visual area of the user.

**Native lazy loading**

The latest versions of Chrome support native lazy loading. Developers can use the `loading` HTML attribute to implement lazy loading on embedded images. Some basic HTML knowledge is enough to make this feature work.

The basic markup looks like this:

`<img src=“image1.jpg” loading=“eager” alt=“lazy image” />`

The loading attribute supports the following values:
* **auto**—default lazy loading setting. The auto value basically gives you the same results as not including the loading attribute.
* **eager**—assets are loaded immediately after the page load, regardless of their place on the page.
* **lazy**—the loading of assets is deferred until they reach a certain distance from the viewport.

## Lazy Loading Javascript Libraries
Browser environments can change across devices. Using a well tested and functional lazy loading library ensures compatibility with all devices. The list below reviews some popular libraries that will allow you to easily implement lazy loading.

**Yall.js**

Yall stands for Yet Another Lazy Loader. The feature-packed script uses Intersection Observer and falls back on the event listeners technique. The library supports all major HTML elements and works on all modern browsers, even Internet Explorer 11. However, the script does not support background images.

**lazysizes**

The lazysizes library is a self-initializing lazy loader for images. This includes [responsive images](https://cloudinary.com/documentation/responsive_images), iframes, widgets and more. The lazysizes script prioritizes images by “critical to view” and non-critical images to further improve performance.

**jQuery Lazy**

Lazy is a lightweight plugin for lazy loading content. You can use it with jQuery or Zepto. Lazy provides default support for images and backgrounds. Other content lazy loading is implemented by plugins and custom loaders.

## Conclusion
Although the word lazy usually has a negative connotation, lazy loading is actually a good practice. You can use it with your images, as well as other website media, such as videos to ensure your site loads smoothly. Hopefully, this article provided you with some useful tools and methods for applying lazy loading to your sites. The boost in performance these tools can provide is well worth the implementation time.

