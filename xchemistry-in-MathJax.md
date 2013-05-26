From https://groups.google.com/d/msg/mathjax-users/cWKub2X7yEY/5D8OZiaronoJ

---


Hello
I want to use 'chemfig' with MathJax. Can you please help me to use 'chemfig' with MathJax? I don't know how to use it with MathJax.

---

Please see our documentation on the supported LaTeX commands http://www.mathjax.org/docs/2.0/tex.html

Chemfig is not supported right now and there are no plans to support it (unless somebody volunteers).

While MathJax can be extended, Chemfig depends on tikz which probably makes it very hard to implement a direct clone. 

You might have better luck searching for graphical javascript-library for chemical structures such as chemdoodle  http://web.chemdoodle.com/.

---

For enthusiasts: here are TeX packages for chemistry http://www.mychemistry.eu/known-packages/