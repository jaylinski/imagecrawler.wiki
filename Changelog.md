ImageCrawler changelogs since version 0.52.

1.1.4 (30.07.2017)
------------------

* Improved error handling
* Updated default URL

1.1.3 (09.01.2016)
------------------

* Updated PHP extension requirements
* Improved `readme.md`
* Fixed preg_replace warning in `utils.php`
* Tidied `.gitignore`

1.1.2 (09.08.2014)
------------------

* Fixed indentation in css

1.1.1 (25.05.2013)
------------------

* Fixed bug where skipped images would corrupt progress bar

1.1.0 (20.05.2013)
------------------

* XML files are now supported
* `strip_tags()` function can now be skipped in `config.php` with option `USEALLOWEDTAGS`  
(helpful when downloading images from xml files)
* Added extended options section to top user interface (can be toggled with gear icon)
* Added option for a custom download URL to extended options

1.0.5 (12.02.2013)
------------------

* Added cURL setting CURLOPT_REDIR_PROTOCOLS in `system/config.php` to prevent a libcurl SASL buffer overflow vulnerability.<br/>Security Advisory: http://curl.haxx.se/docs/adv_20130206.html
* Prettified some code parts and updated `README.md`

1.0.4 (15.12.2012)
------------------

* Fixed bug [#6](https://github.com/jaylinski/imagecrawler/issues/6) where images with mutations could not be loaded
* Improved HTTP status code handling ([#5](https://github.com/jaylinski/imagecrawler/issues/5))
* Added appropriate license (MIT with extra conditions)
* Prettified and optimized some code parts
* Updated jQuery to 1.8.3

1.0.3 (06.12.2012)
------------------

* Improved error handling: images that can't be loaded are now skipped, the download continues
* Improved URL and imagepath handling
* cURL path now gets used for image saving (important for `CURLOPT_FOLLOWLOCATION`)
* Prettified and optimized some code parts

1.0.2 (02.12.2012)
------------------

* First official release
* Improved `config.php`
* Introduced a CC-License
* Added versioning information

0.52 (16.11.2012)
-----------------

* Released RC1
* Serveral bugfixes (see closed issues)