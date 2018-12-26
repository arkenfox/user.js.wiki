Here is a list of various websites in which to test your browser. You should enable Javascript (JS) on these sites for the tests to present a worst-case scenario. In reality, you should control JS and XSS (cross site scripting) on sites with extensions such as NoScript, uMatrix, uBlock Origin, among others, to reduce the possibility of fingerprinting attacks.

If you would like to submit a test page to be added to this list, please post the details [here](https://github.com/ghacksuserjs/ghacks-user.js/issues/6) for consideration, thanks.

### :small_orange_diamond: Fingerprinting
- [Panopticlick](https://panopticlick.eff.org/) - **h**ttps://panopticlick.eff.org/
- [JonDonym](http://ip-check.info/?lang=en) - **h**ttp://ip-check.info/?lang=en
- [Am I Unique?](https://amiunique.org/) - **h**ttps://amiunique.org/
- [Browserprint](https://browserprint.info/test) - **h**ttps://browserprint.info/test
   * [GitHub](https://github.com/qqTYXn7/browserprint) - **h**ttps://github.com/qqTYXn7/browserprint
- [Unique Machine](http://www.uniquemachine.org/) - **h**ttp://www.uniquemachine.org/
- [Inria](https://extensions.inrialpes.fr/) - **h**ttps://extensions.inrialpes.fr/
   * requires 3rd party cookies to work

### :small_orange_diamond: Multiple Tests [single page]
- [Whoer](https://whoer.net/) - **h**ttps://whoer.net/
- ~~[5who](http://5who.net/?type=extend) - **h**ttp://5who.net/?type=extend~~
- [Do I Leak?](https://www.doileak.com/) - **h**ttps://www.doileak.com/
- [Fingerprintjs2](https://valve.github.io/fingerprintjs2/) - **h**ttps://valve.github.io/fingerprintjs2/
- [IP/DNS Leak](https://ipleak.net/) - **h**ttps://ipleak.net/
- [IP Duh](http://ipduh.com/anonymity-check/) - **h**ttp://ipduh.com/anonymity-check/
- [Zscaler](http://securitypreview.zscaler.com/) - **h**ttp://securitypreview.zscaler.com/
   * Security overview from phishing & malware & botnet connections, XSS, various exe/virus delivery mechanisms etc

### :small_orange_diamond: Multiple Tests [multi-page]
- [BrowserSpy.dk](http://browserspy.dk/) - **h**ttp://browserspy.dk/
- [BrowserLeaks](https://www.browserleaks.com/) - **h**ttps://www.browserleaks.com/
- [HTML Security](https://html5sec.org/) - **h**ttps://html5sec.org/
- ~~[PC Flank](http://www.pcflank.com/index.htm) - **h**ttp://www.pcflank.com/index.htm~~

### :small_orange_diamond: Encryption / Ciphers / SSL/TLS / Certificates
- [BadSSL](https://badssl.com/) - **h**ttps://badssl.com/
- [DCSec](https://cc.dcsec.uni-hannover.de/) - **h**ttps://cc.dcsec.uni-hannover.de/
- [Qualys SSL Labs](https://www.ssllabs.com/ssltest/viewMyClient.html) - **h**ttps://www.ssllabs.com/ssltest/viewMyClient.html
- [Fortify](https://www.fortify.net/sslcheck.html) - **h**ttps://www.fortify.net/sslcheck.html
- [How's My SSL](https://www.howsmyssl.com/) - **h**ttps://www.howsmyssl.com/
- [Heartbleed](https://filippo.io/Heartbleed/) - **h**ttps://filippo.io/Heartbleed/
- [Freak Attack](https://freakattack.com/clienttest.html) - **h**ttps://freakattack.com/clienttest.html
   * Firefox is not vulnerable to this attack <sup>[source](http://www.eweek.com/blogs/security-watch/microsoft-admits-windows-users-are-vulnerable-to-freak-attacks)</sup>
- [Logjam](https://weakdh.org/) - **h**ttps://weakdh.org/
   * Firefox 39+ is not vulnerable <sup>[source](https://www.mozilla.org/security/advisories/mfsa2015-70/)</sup>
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
- [Battery](https://pstadler.sh/battery.js/) <sup>1</sup> - **h**ttps://pstadler.sh/battery.js/
- [Cache Fingerprinting](http://cookieless-user-tracking.herokuapp.com/) - **h**ttp://cookieless-user-tracking.herokuapp.com/
   * It does this by assigning a unique variable in a cached script (see [#436](https://github.com/ghacksuserjs/ghacks-user.js/issues/436#issuecomment-392069853))
   * Article: https://robertheaton.com/2014/01/20/cookieless-user-tracking-for-douchebags/
- [Canvas Blocking Detection](https://kkapsner.github.io/CanvasBlocker/test/detectionTest.html) - **h**ttps://kkapsner.github.io/CanvasBlocker/test/detectionTest.html
   * See [Issue 174](https://github.com/ghacksuserjs/ghacks-user.js/issues/174)
- [CSS Exfil Vulnerability](https://www.mike-gualtieri.com/css-exfil-vulnerability-tester) - **h**ttps://www.mike-gualtieri.com/css-exfil-vulnerability-tester
   * [CSS Keylogger with no CSP](https://no-csp-css-keylogger.badsite.io/) - **h**ttps://no-csp-css-keylogger.badsite.io/
- [CSS History Leak](http://lcamtuf.coredump.cx/yahh/) <sup>2</sup> - **h**ttp://lcamtuf.coredump.cx/yahh/
- [DNS Leak](https://www.dnsleaktest.com/) - **h**ttps://www.dnsleaktest.com/
- [DNS Spoofability](https://www.grc.com/dns/dns.htm) - **h**ttps://www.grc.com/dns/dns.htm
- [Evercookie](https://samy.pl/evercookie/) - **h**ttps://samy.pl/evercookie/
- [Firefox Extensions](http://thehackerblog.com/addon_scanner/) - **h**ttp://thehackerblog.com/addon_scanner/
- [localStorage](http://www.filldisk.com/) - **h**ttp://www.filldisk.com/
   * Firefox is immune to this hackery
- ~~[HSTS Supercookie](http://www.radicalresearch.co.uk/lab/hstssupercookies) - **h**ttp://www.radicalresearch.co.uk/lab/hstssupercookies~~
- [HSTS [sniffly]](http://zyan.scripts.mit.edu/sniffly/) - **h**ttp://zyan.scripts.mit.edu/sniffly/
- [HTML5](https://www.youtube.com/html5) - **h**ttps://www.youtube.com/html5
- [Intermediate CA Cache Fingerprinting](https://fiprinca.0x90.eu/poc/) - **h**ttps://fiprinca.0x90.eu/poc/
- Inner Window Measurements (using media elements)
   * disable JS, resize the browser with the tests open
   * [@media window size leak PoC](https://demos.traudt.xyz/css/media/index.html) - **h**ttps://demos.traudt.xyz/css/media/index.html
   * [Inner Window Measurements](https://arthuredelstein.github.io/tordemos/media-query-fingerprint.html) - **h**ttps://arthuredelstein.github.io/tordemos/media-query-fingerprint.html
 - [IPv6 Leak](http://ipv6leak.com/) - **h**ttp://ipv6leak.com/
- [Keyboard Events](https://w3c.github.io/uievents/tools/key-event-viewer.html) - **h**ttps://w3c.github.io/uievents/tools/key-event-viewer.html
- [Popup Killer](http://www.kephyr.com/popupkillertest/index.html) - **h**ttp://www.kephyr.com/popupkillertest/index.html
- [Popup Test](http://www.popuptest.com/) - **h**ttp://www.popuptest.com/
- [Punycode](https://www.xn--80ak6aa92e.com/) - **h**ttps://www.xn--80ak6aa92e.com/ (www . apple . com)
   * [Article](https://www.xudongz.com/blog/2017/idn-phishing/) by author of PoC
- [Redirects](https://jigsaw.w3.org/HTTP/300/Overview.html) - **h**ttps://jigsaw.w3.org/HTTP/300/Overview.html
- [Referer Headers](https://www.darklaunch.com/tools/test-referer) - **h**ttps://www.darklaunch.com/tools/test-referer
- [rel=noopener](https://mathiasbynens.github.io/rel-noopener/) - **h**ttps://mathiasbynens.github.io/rel-noopener/
- [Resource://URI](https://www.browserleaks.com/firefox) - **h**ttps://www.browserleaks.com/firefox
- ~~[WebRTC IP Leak](https://www.privacytools.io/webrtc.html) - **h**ttps://www.privacytools.io/webrtc.html~~
- [WebRTC](https://browserleaks.com/webrtc) - **h**ttps://browserleaks.com/webrtc

<sup>1</sup> Since Firefox 52, the Battery Status API is now chrome/privileged access and is not accessible by web pages.

<sup>2</sup> This test is a PoC (proof of concept). You will need `layout.css.visited_links_enabled` set as `true`. You will also need a normal window (not a Private Browsing one). The PoC only covers a handful of sites, and many of those will not "leak" as the code is checking HTTP and the site has moved to HTTPS - i.e the full URL has changed. For best results:
 * Open a normal window in a vanilla Firefox. Clear everything (Ctrl-Shift-Del).
 * Go to http://www.cnn.com/ and http://www.foxnews.com/
 * Go to the [test page](http://lcamtuf.coredump.cx/yahh/) and play a game (takes 30 seconds or so)
