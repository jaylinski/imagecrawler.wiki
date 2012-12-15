Frequently Asked Questions


**How do I download pictures from an Apache directory listing?**

* Insert your URL: `http://www.example.com/files/`
* Insert Selector: `a`
* Insert Attribute: `href`
* Press `START DOWNLOAD`
* Wait for the download to finish
* Check out images in your `_images` folder


**Why couldn't my URL be compiled?**

* Mutations are not allowed in URLs (https://bugs.php.net/bug.php?id=48758)
* Your URL has to end with a slash: `http://www.github.com/` > correct | `http://www.github.com` > wrong