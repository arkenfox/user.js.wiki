🟩 **FOREWORD**

These are tests that are not specifically for fingerprinting purposes, which you can find in Appendix B

---

🟪 **BROWSERS**

- [PrivacyTests.org](https://privacytests.org/) | <sup>[github](https://github.com/arthuredelstein/privacytests.org)</sup> - **h**ttps://privacytests.org/
   - Not a test, but a regular independent report of how default browsers fare in various privacy tests

---

#### 🟪 MOZILLA

- [Attack](https://itisatrap.org/firefox/its-an-attack.html) - **h**ttps://itisatrap.org/firefox/its-an-attack.html
- [Blocked](https://itisatrap.org/firefox/blocked.html) - **h**ttps://itisatrap.org/firefox/blocked.html
- [Malware](https://itisatrap.org/firefox/unwanted.html) - **h**ttps://itisatrap.org/firefox/unwanted.html
- [Phishing](https://itisatrap.org/firefox/its-a-trap.html) - **h**ttps://itisatrap.org/firefox/its-a-trap.html
- [Tracking](https://itisatrap.org/firefox/its-a-tracker.html) - **h**ttps://itisatrap.org/firefox/its-a-tracker.html

<sup>[github](https://github.com/mozilla/itisatrap)</sup>

---

#### 🟪 SSL

- [BadSSL](https://badssl.com/) - **h**ttps://badssl.com/
- [How's My SSL](https://www.howsmyssl.com/) - **h**ttps://www.howsmyssl.com/
- [Qualys SSL Labs](https://www.ssllabs.com/ssltest/viewMyClient.html) - **h**ttps://www.ssllabs.com/ssltest/viewMyClient.html

---

#### 🟪 OTHER

- [CSS Exfil Vulnerability](https://www.mike-gualtieri.com/css-exfil-vulnerability-tester) - **h**ttps://www.mike-gualtieri.com/css-exfil-vulnerability-tester
- [CSS History Leak](https://earthlng.github.io/testpages/visited_links.html) <sup>1</sup> - **h**ttps://earthlng.github.io/testpages/visited_links.html
- [CSS History Leak](https://frantzmiccoli.github.io/visited-captcha-history/) | <sup>[github](https://github.com/frantzmiccoli/visited-captcha-history)</sup> - **h**ttps://frantzmiccoli.github.io/visited-captcha-history/
- [DNS Leak](https://www.dnsleaktest.com/) - **h**ttps://www.dnsleaktest.com/
- [DNS Spoofability](https://www.grc.com/dns/dns.htm) - **h**ttps://www.grc.com/dns/dns.htm
- [Do I Leak?](https://www.doileak.com/) - **h**ttps://www.doileak.com/
- [Evil Traps](https://eviltrap.site/) - **h**ttps://eviltrap.site/
- [Firefox Storage Test](https://firefox-storage-test.glitch.me/) - **h**ttps://firefox-storage-test.glitch.me/
- [HTML5](https://www.youtube.com/html5) - **h**ttps://www.youtube.com/html5
- [HTML5 Test](https://html5test.com/) - **h**ttps://html5test.com/
- [IP/DNS Leak](https://ipleak.net/) - **h**ttps://ipleak.net/
- [IP Duh](https://ipduh.com/anonymity-check/) - **h**ttps://ipduh.com/anonymity-check/
- [IPv6 Leak](https://ipv6leak.com/) - **h**ttps://ipv6leak.com/
- [Keyboard Events](https://w3c.github.io/uievents/tools/key-event-viewer.html) - **h**ttps://w3c.github.io/uievents/tools/key-event-viewer.html
   - [Hotkeys Testing](https://rawgit.com/jeresig/jquery.hotkeys/master/test-static-01.html) - **h**ttps://rawgit.com/jeresig/jquery.hotkeys/master/test-static-01.html
- [Permissions](https://permission.site/) | <sup>[github](https://github.com/chromium/permission.site)</sup> - **h**ttps://permission.site/
- [Ping Spotter](https://armin.dev/apps/ping-spotter/) - **h**ttps://armin.dev/apps/ping-spotter/
- [Popup Killer](https://www.kephyr.com/popupkillertest/index.html) - **h**ttps://www.kephyr.com/popupkillertest/index.html
- [Punycode](https://www.xn--80ak6aa92e.com/) | <sup>[article](https://www.xudongz.com/blog/2017/idn-phishing/)</sup> - **h**ttps://www.xn--80ak6aa92e.com/ (www . apple . com)
- [Redirects](https://jigsaw.w3.org/HTTP/300/Overview.html) - **h**ttps://jigsaw.w3.org/HTTP/300/Overview.html
- [Referer Headers](https://www.darklaunch.com/tools/test-referer) - **h**ttps://www.darklaunch.com/tools/test-referer
- [rel=noopener](https://mathiasbynens.github.io/rel-noopener/) - **h**ttps://mathiasbynens.github.io/rel-noopener/
- [XSinator](https://xsinator.com/testing.html) - **h**ttps://xsinator.com/testing.html

<sup>1</sup> This test is a PoC (proof of concept). You will need `layout.css.visited_links_enabled` set as `true`. You will also need a normal window (not a Private Browsing one). The PoC only covers a handful of sites. For best results:
 * Open a normal window in a vanilla Firefox. Clear everything (Ctrl-Shift-Del).
 * Go to some of the sites in the source: e.g. https://www.cnn.com/ and https://www.foxnews.com/
 * Go to the [test page](https://earthlng.github.io/testpages/visited_links.html) and play a game (takes 30 seconds or so)
