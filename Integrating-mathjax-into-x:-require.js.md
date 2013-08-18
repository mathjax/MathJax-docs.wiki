After loading require.js you can do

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