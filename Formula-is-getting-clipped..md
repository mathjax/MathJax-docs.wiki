Hello Guys

New MathJax implementation. I am using this library for my project.Some of the formulas are getting clipped while showing on any browser. Any help would greatly appreciated.
Please find the screen shot here.
https://docs.google.com/file/d/0ByMyMkrWjeFAbk45aklkZ0hrVms/edit

I am using HTML-CSS output.
Below is my configuration.
<script type="text/javascript" src="${pageContext.request.contextPath}/js/external/mathjax/MathJax.js?config=MML_HTMLorMML"></script>
<script type="text/x-mathjax-config">
MathJax.Hub.Config({
	 "HTML-CSS": {
			availableFonts : [ "STIX"],
			preferredFont : "STIX",
			webFont : "STIX-Web"
			
	  }
		});
</script>

Div tag being generated to display on the browser.

<div data-audio="[&quot;/15009/accessibility/taskvariant/7570/49616/7570_8543_heather22k_49616_19.ogg&quot;]" tabindex="1" class="foil stfoil tabable"><em id="cb-302922-5-91">k</em> = <span contenteditable="false" style="pointer-events: none; display:inline-block" id="formula0"><span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-8-Frame" role="textbox" aria-readonly="true" style=""><nobr><span class="math" id="MathJax-Span-67" style="width: 0.871em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.68em; height: 0px; font-size: 126%;"><span style="position: absolute; clip: rect(1.74em, 1000em, 2.361em, -0.335em); top: -2.253em; left: 0em;"><span class="mrow" id="MathJax-Span-68"><span class="mstyle" id="tempstyle"><span class="mrow" id="MathJax-Span-70"><span class="mrow" id="MathJax-Span-71"><span class="mfrac" id="cb-945670-9-96"><span style="display: inline-block; position: relative; width: 0.421em; height: 0px; margin-right: 0.12em; margin-left: 0.12em;"><span style="position: absolute; clip: rect(1.814em, 1000em, 2.527em, -0.377em); top: -2.769em; left: 50%; margin-left: -0.17em;"><span class="mrow" id="MathJax-Span-73"><span class="mi" id="MathJax-Span-74" style="font-size: 70.7%; font-family: STIXMathJax_Main; font-style: italic;">g</span></span><span style="display: inline-block; width: 0px; height: 2.253em;"></span></span><span style="position: absolute; clip: rect(1.814em, 1000em, 2.381em, -0.351em); top: -1.909em; left: 50%; margin-left: -0.149em;"><span class="mrow" id="MathJax-Span-75"><span class="mi" id="MathJax-Span-76" style="font-size: 70.7%; font-family: STIXMathJax_Main; font-style: italic;">r<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.016em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.253em;"></span></span><span style="position: absolute; clip: rect(0.882em, 1000em, 1.19em, -0.383em); top: -1.293em; left: 0em;"><span style="border-left: 0.421em solid; display: inline-block; overflow: hidden; width: 0px; height: 1.25px; vertical-align: 0em;"></span><span style="display: inline-block; width: 0px; height: 1.063em;"></span></span></span></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.253em;"></span></span></span><span style="border-left: 0em solid; display: inline-block; overflow: hidden; width: 0px; height: 0.568em; vertical-align: -0.028em;"></span></span></nobr></span><script type="math/mml" id="MathJax-Element-8">&lt;math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"&gt;&lt;mstyle mid="tempstyle" id="tempstyle"&gt;&lt;mrow&gt;&lt;mfrac linethickness="thin" id="cb-945670-9-96"&gt;&lt;mrow&gt;&lt;mi&gt;g&lt;/mi&gt;&lt;/mrow&gt; &lt;mrow&gt;&lt;mi&gt;r&lt;/mi&gt;&lt;/mrow&gt;&lt;/mfrac&gt;&lt;/mrow&gt;&lt;/mstyle&gt;&lt;/math&gt;</script></span></div>