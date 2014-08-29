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

<em id="cb-302922-5-91">k</em> = <span id="formula0" style="pointer-events: none; display:inline-block" contenteditable="false"><span class="MathJax_Preview"></span><span style="" aria-readonly="true" role="textbox" id="MathJax-Element-8-Frame" class="MathJax"><nobr><span style="width: 0.871em; display: inline-block;" id="MathJax-Span-67" class="math"><span style="display: inline-block; position: relative; width: 0.68em; height: 0px; font-size: 126%;"><span style="position: absolute; clip: rect(1.74em, 1000em, 2.361em, -0.335em); top: -2.253em; left: 0em;"><span id="MathJax-Span-68" class="mrow"><span id="tempstyle" class="mstyle"><span id="MathJax-Span-70" class="mrow"><span id="MathJax-Span-71" class="mrow"><span id="cb-945670-9-96" class="mfrac"><span style="display: inline-block; position: relative; width: 0.421em; height: 0px; margin-right: 0.12em; margin-left: 0.12em;"><span style="position: absolute; clip: rect(1.814em, 1000em, 2.527em, -0.377em); top: -2.769em; left: 50%; margin-left: -0.17em;"><span id="MathJax-Span-73" class="mrow"><span style="font-size: 70.7%; font-family: STIXMathJax_Main; font-style: italic;" id="MathJax-Span-74" class="mi">g</span></span><span style="display: inline-block; width: 0px; height: 2.253em;"></span></span><span style="position: absolute; clip: rect(1.814em, 1000em, 2.381em, -0.351em); top: -1.909em; left: 50%; margin-left: -0.149em;"><span id="MathJax-Span-75" class="mrow"><span style="font-size: 70.7%; font-family: STIXMathJax_Main; font-style: italic;" id="MathJax-Span-76" class="mi">r<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.016em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.253em;"></span></span><span style="position: absolute; clip: rect(0.882em, 1000em, 1.19em, -0.383em); top: -1.293em; left: 0em;"><span style="border-left: 0.421em solid; display: inline-block; overflow: hidden; width: 0px; height: 1.25px; vertical-align: 0em;"></span><span style="display: inline-block; width: 0px; height: 1.063em;"></span></span></span></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.253em;"></span></span></span><span style="border-left: 0em solid; display: inline-block; overflow: hidden; width: 0px; height: 0.568em; vertical-align: -0.028em;"></span></span></nobr></span><script id="MathJax-Element-8" type="math/mml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mstyle mid="tempstyle" id="tempstyle"><mrow><mfrac linethickness="thin" id="cb-945670-9-96"><mrow><mi>g</mi></mrow> <mrow><mi>r</mi></mrow></mfrac></mrow></mstyle></math></script></span>