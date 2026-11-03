<html>
<body>
<!--StartFragment-->
<h2 id="overview">Overview</h2>

<p>You can embed our application form on your own website with a single iframe plus a short JavaScript snippet. The iframe identifies you by your <strong>affiliate ID</strong> and links each application back to your own records through a <strong>reference ID</strong>.</p>
<p>The JavaScript is required, not optional. Without it, the iframe will not resize to fit the form, the page will not scroll back to the top between steps, and customers will not be redirected at the end of the journey.</p>
<h2 id="before-you-start">Before you start</h2>
<p>You need two values for every embed, plus the right environment URL.</p>
<table><thead><tr><th>Parameter</th><th>Who provides it</th><th>What it is</th><th>Example</th></tr></thead><tbody><tr><td><code>affiliateId</code></td><td>Us, during onboarding</td><td>Your unique partner identifier. It is the same on every page you embed the iframe on.</td><td><code>37</code></td></tr><tr><td><code>referenceid</code></td><td>You</td><td>The ID of the lead in <strong>your</strong> system. Use a new, unique value per customer so we can match the application back to your record.</td><td><code>LEAD-000123</code></td></tr></tbody></table>
<table><thead><tr><th>Environment</th><th>Base URL</th><th>Use for</th></tr></thead><tbody><tr><td>Test</td><td><code>https://test.overflowhub.com.au/Application</code></td><td>Building and testing your integration</td></tr><tr><td>Production</td><td><code>https://overflowhub.com.au/Application</code></td><td>Live customer traffic</td></tr></tbody></table>
<p>Do not put personal information (names, emails, phone numbers) in the reference ID. It appears in the page URL and can end up in browser history and logs.</p>
<h2 id="building-the-iframe-url">Building the iframe URL</h2>
<p>Append both parameters to the base URL as a query string:</p>
<pre><code>https://test.overflowhub.com.au/Application?affiliateId=37&amp;referenceid=LEAD-000123</code></pre>
<ul><li><p>Parameter names must be spelt exactly as shown: <code>affiliateId</code> and <code>referenceid</code>.</p></li><li><p>URL-encode the reference ID if it can contain spaces or symbols such as <code>&amp;</code>, <code>#</code> or <code>+</code>.</p></li><li><p>If you generate the page server-side, build the URL there. If you build it in the browser, use <code>encodeURIComponent</code>:</p></li></ul>
<pre><code class="language-javascript">var baseUrl = &quot;https://test.overflowhub.com.au/Application&quot;;
var affiliateId = &quot;37&quot;;            // provided by us
var referenceId = &quot;LEAD-000123&quot;;   // your lead ID
 
var src = baseUrl
+ &quot;?affiliateId=&quot; + encodeURIComponent(affiliateId)
+ &quot;&amp;referenceid=&quot; + encodeURIComponent(referenceId);
 
document.getElementById(&quot;orb-iframe&quot;).src = src;</code></pre>
<h2 id="full-working-example">Full working example</h2>
<p>Copy this page as your starting point. Replace the affiliate ID and reference ID with your own values. Everything inside <code>&lt;script&gt;</code> must be kept.</p>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html lang=&quot;en&quot;&gt;
&lt;head&gt;
&lt;meta charset=&quot;UTF-8&quot;&gt;
&lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1.0&quot;&gt;
&lt;style&gt;
* { margin: 0; padding: 0; }
html, body { height: 100%; }
#iframe-container { width: 100%; }
#iframe-container iframe { display: block; width: 100%; height: 100%; border: 0; overflow-y: hidden; }
&lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
 
&lt;div id=&quot;iframe-container&quot;&gt;
&lt;iframe id=&quot;orb-iframe&quot;
src=&quot;https://test.overflowhub.com.au/Application?affiliateId=37&amp;referenceid=LEAD-000123&quot;
width=&quot;100%&quot; scrolling=&quot;no&quot; frameborder=&quot;0&quot;
title=&quot;Application form&quot;&gt;
&lt;/iframe&gt;
&lt;/div&gt;
 
&lt;!-- Optional: your own footer. It is hidden once the customer moves past the first step. --&gt;
&lt;footer class=&quot;footer&quot;&gt;...&lt;/footer&gt;
 
&lt;script&gt;
// Only accept messages from the application iframe&#39;s domain.
var ALLOWED_ORIGIN = &quot;https://test.overflowhub.com.au&quot;;
 
var iframeContainer = document.getElementById(&quot;iframe-container&quot;);
var iframe = document.getElementById(&quot;orb-iframe&quot;);
var pageLoadCounter = 0;
 
// Hide your page footer after the first step so the form has full focus.
iframe.addEventListener(&quot;load&quot;, function () {
pageLoadCounter++;
if (pageLoadCounter &gt; 1) {
var footer = document.querySelector(&quot;.footer&quot;);
if (footer) { footer.style.display = &quot;none&quot;; }
}
});
 
window.addEventListener(&quot;message&quot;, function (e) {
if (e.origin !== ALLOWED_ORIGIN) { return; }
var data = e.data;
if (!data \|\| typeof data !== &quot;object&quot;) { return; }
 
// Resize the iframe to fit the current step.
if (data.hasOwnProperty(&quot;OrbFrameHeight&quot;)) {
iframeContainer.style.height = data.OrbFrameHeight + &quot;px&quot;;
}
 
// A new step has loaded: scroll the customer back to the top.
if (data.hasOwnProperty(&quot;OrbPageLoaded&quot;)) {
window.scrollTo(0, 0);
}
 
// The journey is finished: send the customer to the next page.
if (data.hasOwnProperty(&quot;JourneyRedirect&quot;)) {
window.location.href = data.JourneyRedirect;
}
});
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
<h2 id="how-the-javascript-works">How the JavaScript works</h2>
<p>The application talks to your page using the browser&#39;s <code>postMessage</code> API. Your page listens for three messages and reacts to each one.</p>
<table><thead><tr><th>Message</th><th>When it is sent</th><th>What your page must do</th></tr></thead><tbody><tr><td><code>OrbFrameHeight</code></td><td>Whenever the form&#39;s content height changes</td><td>Set the iframe container&#39;s height to the value in pixels, so the whole form shows without an inner scrollbar</td></tr><tr><td><code>OrbPageLoaded</code></td><td>Each time the customer moves to a new step</td><td>Scroll the page to the top so the customer sees the start of the new step</td></tr><tr><td><code>JourneyRedirect</code></td><td>When the customer completes the journey</td><td>Navigate the whole browser window to the URL provided</td></tr></tbody></table>
<p>The <code>load</code> listener is separate. The iframe fires <code>load</code> once for the first step and again for each later step. From the second load onwards, the script hides any element on your page with the class <code>footer</code>. If your page has no footer, the script skips this step safely.</p>
<p>The origin check (<code>ALLOWED_ORIGIN</code>) makes sure your page only reacts to messages from our application. Without it, another site could send a <code>JourneyRedirect</code> message and redirect your visitors. Set it to the production domain when you go live.</p>
<h2 id="styling-and-layout">Styling and layout</h2>
<ul><li><p>Keep the iframe at <strong>100% width</strong> of its container. The form is responsive and adapts to the width you give it.</p></li><li><p>Do not set a fixed height on the container or iframe. The <code>OrbFrameHeight</code> message controls the height.</p></li><li><p>Keep <code>scrolling=&quot;no&quot;</code> on the iframe. The page itself scrolls, not the iframe.</p></li><li><p>You can place your own header, branding and content above the iframe. Avoid sticky headers that cover the top of the form, because the page scrolls to the top on every step.</p></li><li><p>Do not add the <code>sandbox</code> attribute unless we have agreed it with you. It can block the scripts the form needs.</p></li></ul>
<h2 id="testing-and-go-live">Testing and go-live</h2>
<p>Test against the test environment first, then work through this checklist before switching to production.</p>
<ul><li data-checked="false"><p><input type="checkbox" disabled> The form loads with your affiliate ID and a test reference ID</p></li><li data-checked="false"><p><input type="checkbox" disabled> The iframe grows and shrinks to fit each step, with no inner scrollbar</p></li><li data-checked="false"><p><input type="checkbox" disabled> The page scrolls to the top when moving to the next step</p></li><li data-checked="false"><p><input type="checkbox" disabled> Your footer (if any) hides after the first step</p></li><li data-checked="false"><p><input type="checkbox" disabled> Completing the journey redirects the whole window, not just the iframe</p></li><li data-checked="false"><p><input type="checkbox" disabled> Tested on desktop and mobile, in Chrome, Safari and Edge</p></li><li data-checked="false"><p><input type="checkbox" disabled> The browser console shows no JavaScript errors</p></li><li data-checked="false"><p><input type="checkbox" disabled> Swap the base URL and <code>ALLOWED_ORIGIN</code> to the production values we provide</p></li><li data-checked="false"><p><input type="checkbox" disabled> Send us a sample reference ID from a test run so we can confirm it reached our system</p></li></ul>
<h2 id="troubleshooting">Troubleshooting</h2>
<table><thead><tr><th>Symptom</th><th>Likely cause</th><th>Fix</th></tr></thead><tbody><tr><td>The iframe is very short or cut off</td><td>The message listener is missing, or <code>ALLOWED_ORIGIN</code> does not match the iframe domain</td><td>Check the script is on the page and the origin matches the environment exactly, including <code>https://</code></td></tr><tr><td>The form shows an inner scrollbar</td><td>A fixed height or <code>overflow</code> setting on your container</td><td>Remove fixed heights and let <code>OrbFrameHeight</code> set the height</td></tr><tr><td>The page stays scrolled down between steps</td><td><code>OrbPageLoaded</code> is not handled</td><td>Keep the <code>window.scrollTo(0, 0)</code> handler</td></tr><tr><td>Completion page opens inside the iframe</td><td><code>JourneyRedirect</code> is not handled</td><td>Keep the redirect handler</td></tr><tr><td>Application not linked to your lead</td><td>Missing or misspelled <code>referenceid</code>, or the value was not URL-encoded</td><td>Check the parameter name and encode the value</td></tr><tr><td>Error mentioning <code>.footer</code> in the console</td><td>An older copy of the script without the footer check</td><td>Use the script from the full example above</td></tr></tbody></table>
<p>For anything not covered here, contact your partner manager with your affiliate ID, the reference ID you tested with, and a screenshot of the browser console.</p>
 

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>