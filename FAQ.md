  1. <a href="FAQ#svg">Saving as a vector image</a>
  1. <a href="FAQ#browser">Browser quirks</a>
  1. <a href="FAQ#problem">My data didn't display!?!</a>
  1. <a href="FAQ#serverClient">Is my data being uploaded to a server?</a>
  1. <a href="FAQ#bug">I've found a bug!</a>
  1. <a href="FAQ#licence">Licence</a>

<a name="svg" />
#### Saving as a vector image

* Pressing *p* will save the data, as currently displayed, as a vector SVG file.
* The saved filename (in most browsers) is *Phandango.svg*, however in Safari this is downloaded as *Untitled* which can be manually renamed to *.svg*.
* SVG files can be opened in a browser or image editing program such as Illustrator or [Inkscape](https://inkscape.org/en/)
* [Imagemagick](http://www.imagemagick.org/script/index.php) can be used to convert between SVG and other formats such as PDF or PNG. 

<a name="browser" />
#### Browser Quirks
Making things work consistently over different browsers and different operating systems is a bit of a nightmare. For best results we recommend using [Chrome](https://www.google.com/chrome/browser/desktop/), but we have also tested it on Firefox (versions 45+), Opera (versions 36+) and Safari (versions 9+). We haven't been able to test Edge, and best of luck if you're using IE.
* Saving a *svg* in safari will download a file called *Unknown* which you will probably want to change to *.svg*

<a name="problem" />
#### My data didn't display!?!
Hard to diagnose! Make sure you can load one of the example datasets first, then check the [[Input data formats]] page on this wiki. For very large files (especially ROARY *csv*s) you may need to use a script (see [[Input data formats]]) to minimise the file size! Don't hesitate to get in touch if you are still having problems. 

<a name="serverClient" />
#### Is my data being uploaded to a server?
No. Phandango runs completely on your computer and your files are not sent anywhere. We use Google Analytics to track usage, that's it.

<a name="bug" />
#### I've found a bug!
Damn. Please let us know via [email](mailto:jh22@sanger.ac.uk) or file an [issue on GitHub](https://github.com/jameshadfield/phandango/issues) with as much information as possible. 

<a name="licence" />
#### Licence
[MIT](https://tldrlegal.com/license/mit-license#summary)
