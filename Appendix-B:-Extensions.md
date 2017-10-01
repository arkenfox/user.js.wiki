Preferences alone are **not enough**. In fact, some of these are **mandatory** if you use the `ghacks user.js` in it's default state. For example
- All cookies are denied by default. Unless you change the preference, use site permission exceptions, or use an extension you will never be able to login anywhere.
- If you disable Tracking Protection and Safe Browsing then you should use a substitute, such as uBlock Origin.

Extensions can be more powerful than a preference, such as offering whitelists/blacklists and more granular control. This allows you to set a preference at a `deny-all` level, but get back functionality on sites where you need it. An extension can also solve issues where the browser itself has no current solution (such as canvas fingerprinting). Others listed offer a simple toggle for you to use with problem sites. This list will cover privacy and security related extensions only, to enhance and work in tandem with the `ghacks user.js`. While we believe these are the very best of the best, this can be subjective depending on your needs.

If you would like to submit a privacy or security related extension to be added to this list, please post the details [here](https://github.com/ghacksuserjs/ghacks-user.js/issues/211) for consideration, thanks.

Legend:
- <sup>✔ [Privacy]</sup> privacy policy link <sup>we will not recommend extensions with bad privacy policies</sup>
- :green_heart: Extension under development
- :purple_heart: Extension maybe / depends

### :small_orange_diamond: Recommended Extensions
These are all, where applicable, best configured to `deny-all` and whitelist.

* [uBlock Origin](https://addons.mozilla.org/firefox/addon/ublock-origin/) <sup>✔ [Privacy](https://github.com/gorhill/uBlock/wiki/Privacy-policy)</sup> | [GitHub](https://github.com/gorhill/uBlock)
  * Essential if you are not using Mozilla's Tracking Protection and Safe Browsing
* [Cookie AutoDelete](https://addons.mozilla.org/firefox/addon/cookie-autodelete/) <sup>✔ [Privacy](https://github.com/Cookie-AutoDelete/Cookie-AutoDelete/wiki/Privacy-Policy)</sup> | [GitHub](https://github.com/mrdokenny/Cookie-AutoDelete) | [GitHub Issue](https://github.com/mrdokenny/Cookie-AutoDelete/issues/75)
   * Fixed FF58+ [1388428](https://bugzilla.mozilla.org/show_bug.cgi?id=1388428) localStorage by host
   * Open [1381197](https://bugzilla.mozilla.org/show_bug.cgi?id=1381197) OriginAttribute + cookies (FPI, PB, ContainerID)
   * WONTFIX ~~[1362834](https://bugzilla.mozilla.org/show_bug.cgi?id=1362834)~~ internal cookies
* [Link Cleaner](https://addons.mozilla.org/firefox/addon/link-cleaner/) | [GitHub](https://github.com/idlewan/link_cleaner)
  * not intended to "clean urls" in content, it is designed to clean/redirect urls you load, eg strip `utm_*` parameters on all domains
* [Neat URL](https://addons.mozilla.org/firefox/addon/neat-url/) <sup>✔ [Privacy](https://addons.mozilla.org/firefox/addon/neat-url/privacy/)</sup> | [GitHub](https://github.com/Smile4ever/firefoxaddons)
* [Skip Redirect](https://addons.mozilla.org/firefox/addon/skip-redirect/) | [GitHub](https://github.com/sblask/webextension-skip-redirect)
* [Request Control](https://addons.mozilla.org/firefox/addon/requestcontrol/) | [GitHub](https://github.com/tumpio/requestcontrol)
   * Examples of [Filter Rules](https://github.com/ghacksuserjs/ghacks-user.js/wiki/3.5-Request-Control)
* [Redirector](https://addons.mozilla.org/firefox/addon/redirector/) <sup>✔ [Privacy](https://github.com/einaregilsson/Redirector/blob/master/privacy.md)</sup> | [GitHub](https://github.com/einaregilsson/Redirector)
  * Examples of [Redirects](https://github.com/ghacksuserjs/ghacks-user.js/wiki/3.6-Redirector)

### :small_orange_diamond: Recommended Legacy Extensions

* :green_heart: [uMatrix](https://addons.mozilla.org/firefox/addon/umatrix/) <sup>✔ [Privacy](https://github.com/gorhill/uMatrix/wiki/Privacy-policy)</sup> | [GitHub](https://github.com/gorhill/uMatrix)
* :green_heart: [NoScript](https://addons.mozilla.org/firefox/addon/noscript/) <sup>✔ [Privacy](https://addons.mozilla.org/firefox/addon/noscript/privacy/)</sup>
* :green_heart: [Decentraleyes](https://addons.mozilla.org/firefox/addon/decentraleyes/) <sup>✔ [Privacy](https://addons.mozilla.org/firefox/addon/decentraleyes/privacy/)</sup> | [GitHub](https://github.com/Synzvato/decentraleyes)
* :green_heart: [CanvasBlocker](https://addons.mozilla.org/firefox/addon/canvasblocker/) <sup>✔ [Privacy](https://addons.mozilla.org/firefox/addon/canvasblocker/privacy/)</sup> | [GitHub](https://github.com/kkapsner/CanvasBlocker) | [Extension Info](https://github.com/kkapsner/CanvasBlocker/issues/112)
* :green_heart: [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/) <sup>✔ [Privacy](https://addons.mozilla.org/firefox/addon/greasemonkey/privacy/)</sup> | [GitHub](https://github.com/greasemonkey/greasemonkey) | [Extension Info](https://github.com/greasemonkey/greasemonkey/milestones) | [APIs](https://github.com/greasemonkey/greasemonkey/issues/2484) | [Tracking Issue](https://github.com/greasemonkey/greasemonkey/issues/2275)
  * Allows you to run [User Scripts](https://github.com/ghacksuserjs/ghacks-user.js/wiki/3.1-User-Scripts) which can do neat things
* :green_heart: [HTTPS Everywhere](https://addons.mozilla.org/firefox/addon/https-everywhere/) <sup>✔ [Privacy](https://www.eff.org/code/privacy/policy)</sup> | [GitHub](https://github.com/EFForg/https-everywhere)
* :green_heart: [Smart Referer](https://addons.mozilla.org/firefox/addon/smart-referer/) | [GitHub](https://github.com/meh/smart-referer)
* :purple_heart: [HTTPS by default](https://addons.mozilla.org/firefox/addon/https-by-default/) | [GitHub](https://github.com/Rob--W/https-by-default) | [Extension Info](https://github.com/Rob--W/https-by-default/issues/12) & [1370388](https://bugzilla.mozilla.org/show_bug.cgi?id=1370388)
  * changes the behavior for schemeless URLs typed in the location bar
* :purple_heart: [QuickJava](https://addons.mozilla.org/firefox/addon/quickjava/) | [GitHub](https://github.com/ThatOneGuyDotNet/QuickJava) | [Extension Info](https://github.com/ThatOneGuyDotNet/QuickJava/issues/44)
  * Configurable toggle buttons for JS, ~~Java~~, Flash, images and more
* [No Resource URI Leak (clone)](https://raw.githubusercontent.com/earthlng/testpages/master/no_resource_uri_leak-1.1.1-an%2Bfx%2Bsm%2Btb.xpi) - see [#191](https://github.com/ghacksuserjs/ghacks-user.js/issues/191) | original [here](https://addons.mozilla.org/firefox/addon/no-resource-uri-leak/) breaks <sup>[`[`bug`]`](https://notabug.org/desktopd/no-resource-uri-leak/issues/14)</sup> in FF55+ | [Cannot be ported to WE](https://addons.mozilla.org/firefox/addon/no-resource-uri-leak/reviews/860958/)
  * note: FF53+ [issue #89](https://github.com/ghacksuserjs/ghacks-user.js/issues/89), also see [863246](https://bugzilla.mozilla.org/show_bug.cgi?id=863246)
* [No Redirect (Clone)](https://raw.githubusercontent.com/earthlng/testpages/master/noredirect_clone-1.3.2.13.1-fx%2Bsm.xpi) - see [#191](https://github.com/ghacksuserjs/ghacks-user.js/issues/191) | original [here](https://addons.mozilla.org/firefox/addon/noredirect/)
* [Cookie Controller](https://addons.mozilla.org/firefox/addon/cookie-controller/) <sup>1</sup>
* [Self-Destructing Cookies](https://addons.mozilla.org/firefox/addon/self-destructing-cookies/) <sup>1</sup>
   * NOTE: not e10s and missing `multiprocessCompatible` flag

<sup>1</sup> Don't use multiple cookie extensions

### :small_orange_diamond: Recommended [Legacy] Extensions [Tools]

These extensions will not mask or alter any data sent or received, but may be useful depending on your needs

* :purple_heart: [SSleuth](https://addons.mozilla.org/firefox/addon/ssleuth/) <sup>✔ [Privacy](https://addons.mozilla.org/firefox/addon/ssleuth/privacy/)</sup> | [GitHub](https://github.com/sibiantony/ssleuth) | [Extension Info](https://github.com/sibiantony/ssleuth/issues/78#issuecomment-320638840) & [1322748](https://bugzilla.mozilla.org/show_bug.cgi?id=1322748)
   * Visual urlbar color/rating and one-click information on ciphers, PFS, SSL/TLS and CAs
* [SSLPersonas](https://addons.mozilla.org/firefox/addon/sslpersonas/) <sup>✔ [Privacy](https://addons.mozilla.org/firefox/addon/sslpersonas/privacy/)</sup> | [GitHub](https://github.com/SSLPersonas/SSLPersonas) | [Website](https://sslpersonas.tobitobi.de/)
   * An alternative to SSleuth, changes Firefox's (lightweight) theme according to the security status of the currently opened web site
* [Live HTTP Headers](https://addons.mozilla.org/firefox/addon/live-http-headers-clone/)

### :small_orange_diamond: Don't Bother Recommending These...
* Ghostery, Disconnect, Privacy Badger
  * They add nothing uBlock doesn't already cover
* UAControl, User-Agent JS Fixer, or any other UA extension
  * We do not recommend UA spoofing (see section 2697 in the `ghacks user.js`)
