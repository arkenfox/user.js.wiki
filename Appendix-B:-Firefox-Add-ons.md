Preferences alone are **not enough**. In fact, some of these are **mandatory** if you use the `ghacks user.js` in it's default state. For example
- All cookies are denied by default. Unless you change the preference, use site permission exceptions, or use an add-on you will never be able to login anywhere.
- If you disable Tracking Protection and Safe Browsing then you should use a substitute, such as uBlock Origin.

Add-ons can be more powerful than a preference, such as offering whitelists/blacklists and more granular control. This allows you to set a preference at a `deny-all` level, but get back functionality on sites where you need it. An add-on can also solve issues where the browser itself has no current solution (such as canvas fingerprinting). Others listed offer a simple toggle for you to use with problem sites. This list will cover privacy and security related add-ons only, to enhance and work in tandem with the `ghacks user.js`. While we believe these are the very best of the best, this can be subjective depending on your needs.

If you would like to submit a privacy or security related add-on (it *must* be e10s compatible) to be added to this list, please post the details [here](https://github.com/ghacksuserjs/ghacks-user.js/issues/12) for consideration, thanks.

Legend:
- :white_check_mark: Web Extension
- :green_heart: Web Extension under development
- :purple_heart: Web Extension maybe / depends
- :broken_heart: Web Extension nah
- :pushpin: Not e10s compatible
- :triangular_flag_on_post: missing `multiprocessCompatible` flag
   * this means it will be disabled by ~~FF53+~~ FF55+

### :small_orange_diamond: Recommended Web Extensions

* [Cookie AutoDelete](https://addons.mozilla.org/en-US/firefox/addon/cookie-autodelete/) | [GitHub](https://github.com/mrdokenny/Cookie-AutoDelete)
   * Note: can't clear Local Storage yet due to API limitations
   * Note: does not work with `privacy.firstparty.isolate` - [Issue](https://github.com/mrdokenny/Cookie-AutoDelete/issues/75) | [1381197](https://bugzilla.mozilla.org/show_bug.cgi?id=1381197)
* [Link Cleaner](https://addons.mozilla.org/firefox/addon/link-cleaner/) | [GitHub](https://github.com/idlewan/link_cleaner)
  * not intended to "clean urls" in content, it is designed to clean/redirect urls you load, eg strip `utm_*` parameters on all domains
* [Request Control](https://addons.mozilla.org/firefox/addon/requestcontrol/) | [GitHub](https://github.com/tumpio/requestcontrol)
   * Examples of [Filter Rules](https://github.com/ghacksuserjs/ghacks-user.js/wiki/3.5-Request-Control)
* [Redirector](https://addons.mozilla.org/firefox/addon/redirector/) | [GitHub](https://github.com/einaregilsson/Redirector)
  * Examples of [Redirects](https://github.com/ghacksuserjs/ghacks-user.js/wiki/3.6-Redirector)
* ~~[eCleaner (Forget Button)](https://addons.mozilla.org/firefox/addon/ecleaner-forget-button/) | [GitHub](https://github.com/andy-portmen/ecleaner/)~~
   * ~~Requires cookies in order to access local dom storage where it keeps its settings/preferences. Without this the whole extension fails.~~ Awaiting developer to make changes to use more robust error handling and to store settings in an extensions.* pref

### :small_orange_diamond: Recommended Add-ons
These are all, where applicable, best configured to `deny-all` and whitelist.

* :green_heart: [uBlock Origin](https://addons.mozilla.org/firefox/addon/ublock-origin/) | [GitHub](https://github.com/gorhill/uBlock)
  * Essential if you are not using Mozilla's Tracking Protection and Safe Browsing
* :green_heart: [uMatrix](https://addons.mozilla.org/firefox/addon/umatrix/) | [GitHub](https://github.com/gorhill/uMatrix)
* :green_heart: [NoScript](https://addons.mozilla.org/firefox/addon/noscript/)
* :green_heart: [Decentraleyes](https://addons.mozilla.org/firefox/addon/decentraleyes/) | [GitHub](https://github.com/Synzvato/decentraleyes) | [Web Extension](https://github.com/Synzvato/decentraleyes/tree/experimental)
* :green_heart: [CanvasBlocker](https://addons.mozilla.org/firefox/addon/canvasblocker/) | [GitHub](https://github.com/kkapsner/CanvasBlocker) | [Web Extension](https://github.com/kkapsner/CanvasBlocker/issues/112)
* :green_heart: [HTTPS Everywhere](https://addons.mozilla.org/firefox/addon/https-everywhere/) | [GitHub](https://github.com/EFForg/https-everywhere) | [Web Extension](https://github.com/EFForg/https-everywhere/issues/9958)
* :purple_heart: [HTTPS by default](https://addons.mozilla.org/firefox/addon/https-by-default/) | [GitHub](https://github.com/Rob--W/https-by-default) | [Web Extension](https://github.com/Rob--W/https-by-default/issues/12) & [1370388](https://bugzilla.mozilla.org/show_bug.cgi?id=1370388)
  * changes the behavior for schemeless URLs typed in the location bar
* :purple_heart: [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/) | [GitHub](https://github.com/greasemonkey/greasemonkey) | [Web Extension](https://github.com/greasemonkey/greasemonkey/milestones) | [APIs](https://github.com/greasemonkey/greasemonkey/issues/2484) | [Tracking Issue](https://github.com/greasemonkey/greasemonkey/issues/2275)
  * Allows you to run [User Scripts](https://github.com/ghacksuserjs/ghacks-user.js/wiki/3.1-User-Scripts) which can do neat things
* :purple_heart: [QuickJava](https://addons.mozilla.org/firefox/addon/quickjava/) | [GitHub](https://github.com/ThatOneGuyDotNet/QuickJava) | [Web Extension](https://github.com/ThatOneGuyDotNet/QuickJava/issues/44)
  * Configurable toggle buttons for JS, ~~Java~~, Flash, images and more
* :purple_heart: :pushpin: :triangular_flag_on_post: [Smart Referer](https://addons.mozilla.org/firefox/addon/smart-referer/) | [GitHub](https://github.com/meh/smart-referer) | [Web Extension](https://github.com/meh/smart-referer/tree/master/webextension)
* :broken_heart: [Pure URL](https://addons.mozilla.org/firefox/addon/pure-url/)
   * Started to break in various ways since 53.02 (review) and definitely 54 (Thorin)
   * Link Cleaner listed under Web Extensions now does everything Pure URL does
* :broken_heart: [No Resource URI Leak](https://addons.mozilla.org/firefox/addon/no-resource-uri-leak/) | [Cannot be ported to WE](https://addons.mozilla.org/firefox/addon/no-resource-uri-leak/reviews/860958/)
  * note: FF53+ [issue #89](https://github.com/ghacksuserjs/ghacks-user.js/issues/89), FF55+ [stopped working](https://notabug.org/desktopd/no-resource-uri-leak/issues/14), FF57+ cannot be ported but see [863246](https://bugzilla.mozilla.org/show_bug.cgi?id=863246)
  * note: [Here](https://raw.githubusercontent.com/earthlng/testpages/master/no_resource_uri_leak-1.1.1-an%2Bfx%2Bsm%2Btb.xpi) is a fixed clone version for FF55+ (thanks earthlng) - see [#191](https://github.com/ghacksuserjs/ghacks-user.js/issues/191)
* :broken_heart: [Cookie Controller](https://addons.mozilla.org/firefox/addon/cookie-controller/) <sup>1</sup> | [Web Extension](http://forums.mozillazine.org/viewtopic.php?p=14752435&sid=d2aab789f2ab81917c1c9eb46236e940#p14752435) & [1356277](https://bugzilla.mozilla.org/show_bug.cgi?id=1356277), [1329745](https://bugzilla.mozilla.org/show_bug.cgi?id=1329745), [1333050](https://bugzilla.mozilla.org/show_bug.cgi?id=1333050), [1340511](https://bugzilla.mozilla.org/show_bug.cgi?id=1340511)
* :broken_heart: :pushpin: [Self-Destructing Cookies](https://addons.mozilla.org/firefox/addon/self-destructing-cookies/) <sup>1</sup> | [Web Extension](https://gist.github.com/ssokolow/2fb8debc7dfdbf1d9a0da90284f5d73a#sdc1)
* :broken_heart: :pushpin: :triangular_flag_on_post: [NoRedirect](https://addons.mozilla.org/firefox/addon/noredirect/)
  * [No Redirect (Clone)](https://raw.githubusercontent.com/earthlng/testpages/master/noredirect_clone-1.3.2.13.1-fx%2Bsm.xpi) which fixes the missing `multiprocessCompatible` flag (thanks earthlng)

<sup>1</sup> Don't use multiple cookie add-ons

### :small_orange_diamond: Recommended Add-ons [Tools]

These add-ons will not mask or alter any data sent or received, but may be useful depending on your needs

* :broken_heart: [SSleuth](https://addons.mozilla.org/firefox/addon/ssleuth/) | [GitHub](https://github.com/sibiantony/ssleuth) | [Web Extension not likely](https://github.com/sibiantony/ssleuth/issues/78) & [1322748](https://bugzilla.mozilla.org/show_bug.cgi?id=1322748)
   * Visual urlbar color/rating and one-click information on ciphers, PFS, SSL/TLS and CAs
* [SSLPersonas](https://addons.mozilla.org/firefox/addon/sslpersonas/) | [GitHub](https://github.com/SSLPersonas/SSLPersonas) | [Website](https://sslpersonas.tobitobi.de/)
   * An alternative to SSleuth, changes Firefox's (lightweight) theme according to the security status of the currently opened web site
* [Live HTTP Headers](https://addons.mozilla.org/firefox/addon/live-http-headers-clone/)

### :small_orange_diamond: Don't Bother Recommending These...
* :white_check_mark: Ghostery
* :white_check_mark: Disconnect
* :white_check_mark: Privacy Badger
* :pushpin: :triangular_flag_on_post: [UAControl](https://addons.mozilla.org/firefox/addon/uacontrol/) <sup>1</sup> (or any other UA add-on)
* :pushpin: :triangular_flag_on_post: [User-Agent JS Fixer](https://addons.mozilla.org/firefox/addon/user-agent-js-fixer/) <sup>1</sup>

<sup>1</sup> We do not recommend UA spoofing (see section 2697 in the `ghacks user.js`).
