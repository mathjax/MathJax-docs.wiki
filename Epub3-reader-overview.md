With [EPUB3](http://idpf.org/epub/30), MathML has become part of the EPUB standard. Many EPUB reading systems use Webkit or Gecko to render the EPUB content. This means they face the same (lack of) MathML support as browsers. 

MathJax enables EPUB reading systems to overcome these limitations without having to wait for the browser development to catch up. In particular, the IDPF's reference implementation [Readium](http://readium.org/) uses MathJax to render MathML (see [our announcement](/news/readium-adds-mathml-support-via-mathjax/)).

### Table of EPUB reading systems

The following table gives an overview over EPUB reading systems and their MathML support.

> > Please help us improve this table via the comments!

**Note on Webkit:** Safari supports  **7%** Presentation MathML according to [W3C test results](http://www.w3.org/Math/testsuite/results/tests.html) (compared to 98% for MathJax). Other Webkit browsers do not activate Webkit's MathML support and support virtually no MathML.


|       Name      |    EPUB        | MathML support |  Platform |   notes     |
|:--------------- |:---------------|:---------------|:----------|------------:|
| [Adobe Digital Editions](http://www.adobe.com/products/digitaleditions/) | EPUB3 [partial](http://labs.adobe.com/technologies/digitaleditions1-8/) | no [cf. BISG](http://www.bisg.org/what-we-do-12-152-epub-30-support-grid.php) | Windows, Mac |  |
| [Aldiko](http://www.aldiko.com/) | EPUB2? | no | Android| | 
| [Azardi Online](http://azardi.infogridpacific.com/azardi-online.html) |   EPUB3  | yes [via MathJax](http://azardi.infogridpacific.com/) | web-based    |   |
| [Azardi Desktop](http://azardi.infogridpacific.com/) |  EPUB3 | yes [via Gecko](http://azardi.infogridpacific.com/) | Windows, Mac, Linux | |
| [Azardi Mobile](http://azardi.infogridpacific.com/) |  EPUB3 | yes [via MathJax](http://www.infogridpacific.com/blog/igp-blog-20130811-mathml-in-education-digital-content.html) | Android, iOS | |
| [Blio](http://www.meetblio.com/) | EPUB2? | unknown |  Windows, Windows Phone 7, iOS, Android | | 
| [Bluefire reader](http://www.bluefirereader.com/bluefire-reader.html) | EPUB3 | no | iOS, Android, web-based  | |
| [booki.sh](https://booki.sh/) | EPUB3? | browser-dependent | web based | MathML will render as well as the browser allows | 
| [Cainteoir](http://reecedunn.co.uk/cainteoir/) | EPUB2, partial EPUB3 | no | Linux |  focus on text-to speech, open source, gtk and CLI clients |
| [Calibre](http://calibre-ebook.com/) | EPUB2 | yes [via MathJax](http://www.mobileread.com/forums/showthread.php?t=188216) | Windows, Mac, Linux | javascript support, open source |
| [Coolreader](https://play.google.com/store/apps/details?id=org.coolreader) | EPUB2 | no | Android | |
| [Dolphin Easy Reader](http://www.yourdolphin.com/productdetail.asp?id=9) | EPUB3(?) | [yes](http://www.yourdolphin.com/productdetail.asp?act=faq&fid=450&id=9&z=12), via [MathPlayer](http://www.dessci.com/EN/PRODUCTS/MATHPLAYER/download.htm) | Windows only | |
| [EPUBReader](http://www.epubread.com/en/) | EPUB2? | yes via Gecko | Firefox add-on | |
| [Evolu-Group Eqate](http://www.evolu-group.com/solution.html) | EPUB2? | yes [via MathJax](http://www.evolu-group.com/solution.html) | iOS | white label |
| [FBreader](http://www.fbreader.org/) | EPUB2 | unknown |  | open source, text-to-speech |
| [Go Read](http://www.goread.org./) | EPUB2 | planned via MathJax | Android | open source, TTS, [Bookshare support](http://goread.org/about/) | 
| [Gyan reader](https://play.google.com/store/apps/details?id=gyan.epubreader.lite&feature=more_from_developer#?t=W251bGwsMSwxLDEwMiwiZ3lhbi5lcHVicmVhZGVyLmxpdGUiXQ..) | EPUB3 | [via MathJax](http://www.youtube.com/watch?v=i485fDAy1bM) | Android | free and premium version avaialable|
| [ibis reader](http://ibisreader.com/) | EPUB2 | unknown | web-based | |
| [iBooks](http://www.apple.com/ipad/built-in-apps/#ibooks) | EPUB3 | via Safari | iOS | javascript support |
| [Ideal eBook reader](http://www.accessiblesystems.co.in/?p=246) | EPUB3 | [planned](http://accessible-epub-3-reader.org/plan/) | Android (in beta) | [javascript support](http://www.linkedin.com/groups/epub-readers-that-support-javascript-3877009.S.117089006) |
| [Ingram VitalSource Bookshelf](http://bookshelf.vitalsource.com/) | [EPUB3](http://www.vitalsource.com/pressreleases/Pages/Ingram%E2%80%99s-Vital-Source%C2%AE-engages-more-institutions,-students,-and-publishers-with-EPUB-3-readiness.aspx) | Yes via MathJax | Windows, Mac, iOS, Android, web-based | 
| [Kobo Reader](http://www.kobo.com/) | epub3 | unknown | Kobo eReader, HTML5 app, Windows, Mac, iOS, Android, Blackberry  | 
| [KooBits](http://www.koobits.com/) | epub2? | unknown | Windows | |
| [Lektz](http://lektz.com/reader.php) | epub3 | see notes | Android, iOS, Chrome app | Chrome app looks like Readium, uses MathJax |
| [Lucifox](https://addons.mozilla.org/en-US/firefox/addon/lucifox/) | EPUB3 | via Gecko | Firefox Add-on |
| [MagicScroll](http://www.magicscroll.net/) | EPUB2? | browser-dependent  | web-based | MathML will render as well as the browser allows | 
| [Mantano Reader](http://www.mantano.com/mantano-reader-for-android/) | EPUB2 | planned | Android | |
| [MegaReader](http://www.megareader.net/) | EPUB2? | unknown | iOS | |
| [Nook Apps](http://www.barnesandnoble.com/u/free-nook-apps/379002321) | EPUB2? | unkown | Windows, Mac, iOS, Android | |
| [Publiwide](http://www.publiwide.com/solutions/solutions-pages/epub-3-readers.html) |  EPUB3 | see notes | multi-platform (Adobe flash/air) | [javascript support](http://www.linkedin.com/groups/epub-readers-that-support-javascript-3877009.S.117089006), MathML support: web-version depends on browser |
| [Readium ](http://readium.org) |  EPUB3  |  yes [via MathJax](http://readium.github.com/blog/2012/03/18/readium-adds-mathml-support-by-integrating-mathjax/) | Chrome App | IDPF reference implementation, open source |
| [Sony Reader Apps](http://ebookstore.sony.com/download/) | EPUB2 | unknown | Windows, Mac, Android, web-based | |
| Amazon Kindle app | no/[KF8](http://www.amazon.com/gp/feature.html?docId=1000729511) | [no](http://www.amazon.com/gp/feature.html/ref=amb_link_357613442_1?ie=UTF8&docId=1000729901&pf_rd_m=ATVPDKIKX0DER&pf_rd_s=center-5&pf_rd_r=1SMP3WA2ZFPE1V88B33V&pf_rd_t=1401&pf_rd_p=1321300302&pf_rd_i=1000729511) | multi-platform | (only for comparison)|
| [epub.js](https://github.com/fchasen/epub.js) | EPUB3 | browser-dependent | HTML5 | allows javascript execution |
 
### Links

We have found the following links useful.

* [Wikipedia entry on EPUB](https://en.wikipedia.org/wiki/EPUB#Software_reading_systems)
* Review of EPUB reading systems [at Jedisaber](http://www.jedisaber.com/eBooks/Readers.shtml)
* [BISG EPUB3 support grid](http://www.bisg.org/what-we-do-12-152-epub-30-support-grid.php)