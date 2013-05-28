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