Frequently Asked Questions


**How do I download pictures from an Apache directory listing?**

* Insert your URL: `http://www.example.com/files/`
* Insert selector: `a`
* Insert attribute: `href`
* Press `START DOWNLOAD`
* Wait for the download to finish
* Check out images in your `_images` folder


**How do I download pictures from an XML file?**

* Make sure you deactivated the options `USEALLOWEDTAGS` and `USETIDY` in `system/config.php`
* Insert your URL: `http://www.example.com/files/data.xml`
* Insert selector: `xmlTag`
* Insert attribute or leave it blank to select the tag-content
* Click on gear icon to display extended options. You can insert a custom image path.
* Press `START DOWNLOAD`
* Wait for the download to finish
* Check out images in your `_images` folder


**Why couldn't my URL be compiled?**

* Mutations are not allowed in URLs (https://bugs.php.net/bug.php?id=48758)
* Your URL has to end with a slash: `http://www.github.com/`