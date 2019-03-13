Here is a list of various websites in which to test your browser. You should enable Javascript (JS) on these sites for the tests to present a worst-case scenario. In reality, you should control JS and XSS (cross site scripting) on sites with extensions such as NoScript, uMatrix, uBlock Origin, among others, to reduce the possibility of fingerprinting attacks.

If you would like to submit a test page to be added to this list, please post the details [here](https://github.com/ghacksuserjs/ghacks-user.js/issues/6) for consideration, thanks.

### :star: Shameless Self Promotion
- [TorZillaPrint](https://ghacksuserjs.github.io/TorZillaPrint/TorZillaPrint.html) - **h**ttps://ghacksuserjs.github.io/TorZillaPrint/TorZillaPrint.html
  * [GitHub](https://github.com/ghacksuserjs/TorZillaPrint) - **h**ttps://github.com/ghacksuserjs/TorZillaPrint
  * A work-in-progress: for Firefox and Tor Browser (read the readme)
  * I got tired of testing things (and remembering where they all where) over numerous sites, and some tests were missing, so this is my solution
  * Any JS wizards wishing to help out would be highly welcomed and earn my undying love :kiss: 

### :small_orange_diamond: Fingerprinting

These are good sources to grab information on your results in one hit, but **do not read too much into their entropy figures** - see [this comment](https://github.com/ghacksuserjs/ghacks-user.js/issues/620#issue-403016669)

- [Panopticlick](https://panopticlick.eff.org/) - **h**ttps://panopticlick.eff.org/
- [JonDonym](http://ip-check.info/?lang=en) - **h**ttp://ip-check.info/?lang=en
- [Am I Unique?](https://amiunique.org/) - **h**ttps://amiunique.org/
- [Browserprint](https://browserprint.info/test) - **h**ttps://browserprint.info/test
   * [GitHub](https://github.com/qqTYXn7/browserprint) - **h**ttps://github.com/qqTYXn7/browserprint
- [Unique Machine](http://www.uniquemachine.org/) - **h**ttp://www.uniquemachine.org/
- [Fingerprintjs2](https://valve.github.io/fingerprintjs2/) - **h**ttps://valve.github.io/fingerprintjs2/
- [Inria](https://extensions.inrialpes.fr/) - **h**ttps://extensions.inrialpes.fr/
   * requires 3rd party cookies to work

### :small_orange_diamond: Multiple Tests [single page]
- [Privacycheck](https://privacycheck.sec.lrz.de/index.html) - **h**ttps://privacycheck.sec.lrz.de/index.html
- [Whoer](https://whoer.net/) - **h**ttps://whoer.net/
- [Do I Leak?](https://www.doileak.com/) - **h**ttps://www.doileak.com/
- [IP/DNS Leak](https://ipleak.net/) - **h**ttps://ipleak.net/
- [IP Duh](https://ipduh.com/anonymity-check/) - **h**ttps://ipduh.com/anonymity-check/
- [Zscaler](http://securitypreview.zscaler.com/) - **h**ttp://securitypreview.zscaler.com/
   * Security overview from phishing & malware & botnet connections, XSS, various exe/virus delivery mechanisms etc

### :small_orange_diamond: Multiple Tests [multi-page]
- [BrowserSpy.dk](http://browserspy.dk/) - **h**ttp://browserspy.dk/
- [BrowserLeaks](https://www.browserleaks.com/) - **h**ttps://www.browserleaks.com/
- [CanvasBlocker Test Pages](https://canvasblocker.kkapsner.de/test/) - **h**ttps://canvasblocker.kkapsner.de/test/
- [HTML5 Test](https://html5test.com/) - **h**ttps://html5test.com/

### :small_orange_diamond: Encryption / Ciphers / SSL/TLS / Certificates
- [BadSSL](https://badssl.com/) - **h**ttps://badssl.com/
- [DCSec](https://cc.dcsec.uni-hannover.de/) - **h**ttps://cc.dcsec.uni-hannover.de/
- [Qualys SSL Labs](https://www.ssllabs.com/ssltest/viewMyClient.html) - **h**ttps://www.ssllabs.com/ssltest/viewMyClient.html
- [Fortify](https://www.fortify.net/sslcheck.html) - **h**ttps://www.fortify.net/sslcheck.html
- [How's My SSL](https://www.howsmyssl.com/) - **h**ttps://www.howsmyssl.com/
- [Symantec](https://cryptoreport.websecurity.symantec.com/checker/views/sslCheck.jsp) - **h**ttps://cryptoreport.websecurity.symantec.com/checker/views/sslCheck.jsp
- [GRC Fingerprint](https://www.grc.com/fingerprints.htm) - **h**ttps://www.grc.com/fingerprints.htm
   * EV [Extended Validation] / SSL Interception check [Do you see a bright green padlock?]

### :small_orange_diamond: Mozilla's Safe Browsing, Tracking Protection <sup>[GitHub](https://github.com/mozilla/itisatrap)</sup>
- [Attack](https://itisatrap.org/firefox/its-an-attack.html) - **h**ttps://itisatrap.org/firefox/its-an-attack.html
- [Blocked](https://itisatrap.org/firefox/blocked.html) - **h**ttps://itisatrap.org/firefox/blocked.html
- [Malware](https://itisatrap.org/firefox/unwanted.html) - **h**ttps://itisatrap.org/firefox/unwanted.html
- [Phishing](https://itisatrap.org/firefox/its-a-trap.html) - **h**ttps://itisatrap.org/firefox/its-a-trap.html
- [Tracking](https://itisatrap.org/firefox/its-a-tracker.html) - **h**ttps://itisatrap.org/firefox/its-a-tracker.html

### :small_orange_diamond: Other
- [AudioContext](https://audiofingerprint.openwpm.com/) - **h**ttps://audiofingerprint.openwpm.com/
- [Cache Fingerprinting](http://cookieless-user-tracking.herokuapp.com/) - **h**ttp://cookieless-user-tracking.herokuapp.com/
   * It does this by assigning a unique variable in a cached script (see [#436](https://github.com/ghacksuserjs/ghacks-user.js/issues/436#issuecomment-392069853))
   * Article: https://robertheaton.com/2014/01/20/cookieless-user-tracking-for-douchebags/
- [CSS Exfil Vulnerability](https://www.mike-gualtieri.com/css-exfil-vulnerability-tester) - **h**ttps://www.mike-gualtieri.com/css-exfil-vulnerability-tester
   * [CSS Keylogger with no CSP](https://no-csp-css-keylogger.badsite.io/) - **h**ttps://no-csp-css-keylogger.badsite.io/
- [CSS History Leak](http://lcamtuf.coredump.cx/yahh/) <sup>1</sup> - **h**ttp://lcamtuf.coredump.cx/yahh/
- CSS Media: disable JS, resize the browser with the tests open
   * [@media window size leak](https://demos.traudt.xyz/css/media/index.html) - **h**ttps://demos.traudt.xyz/css/media/index.html
   * [screen & inner window measurements](https://arthuredelstein.github.io/tordemos/media-query-fingerprint.html) - **h**ttps://arthuredelstein.github.io/tordemos/media-query-fingerprint.html
- [DNS Leak](https://www.dnsleaktest.com/) - **h**ttps://www.dnsleaktest.com/
- [DNS Spoofability](https://www.grc.com/dns/dns.htm) - **h**ttps://www.grc.com/dns/dns.htm
- [HSTS [sniffly]](http://zyan.scripts.mit.edu/sniffly/) - **h**ttp://zyan.scripts.mit.edu/sniffly/
- [HTML5](https://www.youtube.com/html5) - **h**ttps://www.youtube.com/html5
- [Intermediate CA Cache Fingerprinting](https://fiprinca.0x90.eu/poc/) - **h**ttps://fiprinca.0x90.eu/poc/
- [IPv6 Leak](http://ipv6leak.com/) - **h**ttp://ipv6leak.com/
- [Keyboard Events](https://w3c.github.io/uievents/tools/key-event-viewer.html) - **h**ttps://w3c.github.io/uievents/tools/key-event-viewer.html
- [Popup Killer](http://www.kephyr.com/popupkillertest/index.html) - **h**ttp://www.kephyr.com/popupkillertest/index.html
- [Popup Test](http://www.popuptest.com/) - **h**ttp://www.popuptest.com/
- [Punycode](https://www.xn--80ak6aa92e.com/) - **h**ttps://www.xn--80ak6aa92e.com/ (www . apple . com)
   * [Article](https://www.xudongz.com/blog/2017/idn-phishing/) by author of PoC
- [Redirects](https://jigsaw.w3.org/HTTP/300/Overview.html) - **h**ttps://jigsaw.w3.org/HTTP/300/Overview.html
- [Referer Headers](https://www.darklaunch.com/tools/test-referer) - **h**ttps://www.darklaunch.com/tools/test-referer
- [rel=noopener](https://mathiasbynens.github.io/rel-noopener/) - **h**ttps://mathiasbynens.github.io/rel-noopener/
- [WebRTC](https://browserleaks.com/webrtc) - **h**ttps://browserleaks.com/webrtc

<sup>1</sup> This test is a PoC (proof of concept). You will need `layout.css.visited_links_enabled` set as `true`. You will also need a normal window (not a Private Browsing one). The PoC only covers a handful of sites, and many of those will not "leak" as the code is checking HTTP and the site has moved to HTTPS - i.e the full URL has changed. For best results:
 * Open a normal window in a vanilla Firefox. Clear everything (Ctrl-Shift-Del).
 * Go to http://www.cnn.com/ and http://www.foxnews.com/
 * Go to the [test page](http://lcamtuf.coredump.cx/yahh/) and play a game (takes 30 seconds or so)
