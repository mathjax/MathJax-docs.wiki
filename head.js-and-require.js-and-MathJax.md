It looks like

``` javascript
head.js("http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML");
```

works (I tried it out).  You could also load your own local configuration as

``` javascript
head.js("http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML,http://mysite.com/mathjax/local.js");
```

in order to not have to have in-line configuration script blocks.

The `require.js` library looks a bit more complicated, but after loading require.js you can do

``` javascript
require(["http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML"]);
```

to get MathJax to run.  Again, you could add a local configuration file as above.

To load a custom configuration you can add it to the require config by doing something like:

``` javascript

require.config({
  paths: {
    /* Note the `delayStartupUntil=configured` parameter */
    mathjax: "http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML&amp;delayStartupUntil=configured"
  },

  shim: {
    mathjax: {
      exports: "MathJax",
      init: function () {
        MathJax.Hub.Config({ /* Your configuration here */ });
        MathJax.Hub.Startup.onload();
        return MathJax;
      }
    }
  }
});
```