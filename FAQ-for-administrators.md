This page should hopefully answer questions that people who wish to host SplitsBrowser on their own website may ask.

* <a href="#how-do-i-use-splitsbrowser-on-my-website">How do I use SplitsBrowser on my website?</a>
* <a href="#how-do-i-tell-splitsbrowser-what-format-of-file-is-used-eg-csv-or-oe">How do I tell SplitsBrowser what format of file is used (e.g. CSV or OE)?</a>
* <a href="#i-have-a-div-that-runs-across-the-top-of-my-page--can-splitsbrowser-adjust-its-height-so-that-it-uses-all-of-the-space-in-the-window-below-this-top-bar">I have a `<div>` that runs across the top of my page.  Can SplitsBrowser adjust its height so that it uses all of the space in the window below this top bar?</a>
* <a href="#can-splitsbrowser-handle-gzipped-data">Can SplitsBrowser handle gzipped data?</a>
* <a href="#what-character-sets-can-i-use-with-splitsbrowser">What character sets can I use with SplitsBrowser?</a>
* <a href="#id-like-to-translate-splitsbrowser-to-another-language--how">I'd like to translate SplitsBrowser to another language. How?</a>
* <a href="#why-arent-accented-characters-in-peoples-names-appearing-correctly">Why aren't accented characters in people's names appearing correctly?</a>
* <a href="#why-do-i-get-a-message-saying-line-nn-is-missing-a-class-for-the-competitor-in-internet-explorer-only">Why do I get a message saying 'Line NN is missing a class for the competitor' in Internet Explorer only?</a>
* <a href="#is-it-possible-for-splitsbrowser-to-detect-what-language-the-users-browser-is-in-and-use-the-correct-language-file">Is it possible for SplitsBrowser to detect what language the user's browser is and use the correct language file?</a>
* <a href="#id-like-splitsbrowser-to-show-a-country-flag-depending-on-the-currently-selected-language--how-do-i-do-that">I'd like SplitsBrowser to show a country flag depending on the currently-selected language. How do I do that?</a>
* <a href="#what-event-data-formats-are-supported-by-splitsbrowser">What event data formats are supported by SplitsBrowser?</a>
* <a href="#id-like-to-use-splitsbrowser-offline-eg-by-allowing-people-to-download-a-zip-file-including-the-data-which-the-users-can-then-open-on-their-computer--how-do-i-do-this">I'd like to use SplitsBrowser 'offline', e.g. by allowing people to download a ZIP file including the data, which the users can then open on their computer. How do I do this?</a>
* <a href="#i-run-a-copy-of-splitsbrowser-on-my-website--id-like-to-upgrade-to-the-latest-version--how-do-i-do-this">I run a copy of SplitsBrowser on my website.  I'd like to upgrade to the latest version.  How do I do this?</a>
* <a href="#what-versions-of-d3js-can-i-use-splitsbrowser-with">What versions of D3.js can I use SplitsBrowser with?</a>
* <a href="#what-options-are-there-to-splitsbrowserloadevent">What options are there to `SplitsBrowser.loadEvent`?</a>
* <a href="#does-splitsbrowser-support-relay-events">Does SplitsBrowser support relay events?</a>
* <a href="#can-i-get-splitsbrowser-to-show-only-common-controls-in-relay-events">Can I get SplitsBrowser to show only common controls in relay events?</a>
* <a href="#can-i-get-splitsbrowser-to-permit-zero-second-splits-eg-for-timed-out-road-crossings">Can I get SplitsBrowser to permit zero-second splits (e.g. for timed-out road crossings)?</a>

### How do I use SplitsBrowser on my website?

**First things first**, please use the [file load test page](http://www.lack-of.org.uk/dev/splitsbrowser/splitsbrowser-file-load-test.html) to ensure that SplitsBrowser can read your results files.  Doing so may save you from frustration if you only find out SplitsBrowser can't read your files after you've been to the effort of setting it up on your website.  [This question](https://github.com/LukeWoodward/SplitsBrowser/wiki/FAQ-for-administrators#what-event-data-formats-are-supported-by-splitsbrowser) lists what data formats SplitsBrowser supports.

If your results data doesn't work on the test page, [get in contact with me](mailto:luke.woodward@talk21.com) and I'll see what I can do to help.

If your results data does seem to be working on the file load test page, then you're ready to start setting up SplitsBrowser on your website.  The [splits-graph-template.html template page](https://github.com/LukeWoodward/SplitsBrowser/blob/master/splits-graph-template.html) is a good place to start with, as this shows the overall structure of an HTML page used for running SplitsBrowser.

Amongst its contents are the following parts:

##### HTML5 DOCTYPE

    <!DOCTYPE html>

This tells the browser that the page is using HTML5, and the browser should be in standards mode.


##### Character set

    <meta charset="utf-8">
    
This tells the browser which character set the HTML page is in.
    
##### CSS stylesheet

    <link rel="stylesheet" type="text/css" href="css/styles.css">

This tag must contains the location of the [styles.css](https://github.com/LukeWoodward/SplitsBrowser/blob/master/css/styles.css) file used by SplitsBrowser.

##### Page title

    <title>Page title</title>
     
The page title.  This can be what you want.

##### Detecting unsupported browsers     

    <script type="text/javascript" charset="utf-8" src="modernizr-2.7.1-svg.min.js"></script>
    <script type="text/javascript">
     if (!Modernizr.svg) {
       document.location = "unsupported-browser.html";
     }
    </script>

This section detects whether the user's browser supports SVG, and if not, redirects the user to another page.  SplitsBrowser only works with browsers that support SVG.  If you wish to use this functionality, you will also need to add the [Modernizr script](https://github.com/LukeWoodward/SplitsBrowser/blob/master/modernizr-2.7.1-svg.min.js), and have a page to redirect to if the user's browser isn't supported.  The unsupported-browser page can of course be customised as you choose.

##### Loading required third-party libraries

    <script type="text/javascript" charset="utf-8" src="ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script type="text/javascript" charset="utf-8" src="d3.min.js"></script>
    
These tags load the jQuery and D3 JavaScript libraries.  SplitsBrowser depends on both of these.

jQuery can be fetched from a content distribution network (CDN) such as the Google one used above.  Using a CDN saves having to download a copy of jQuery to your server.

For D3, you can use a local copy, as shown above, or you can link to the latest version of D3 v5, using 

    <script src="http://d3js.org/d3.v5.min.js" charset="utf-8"></script>

See also [this section of the D3 wiki](https://github.com/mbostock/d3/wiki#installing).

##### Loading the SplitsBrowser JavaScript code and messages files    

    <script type="text/javascript" charset="utf-8" src="splitsbrowser.min.js"></script>
    <script type="text/javascript" charset="utf-8" src="lang/messages-en_gb.js"></script>
 
These tags load the minified SplitsBrowser JavaScript source, and an English messages file.  You may choose to load additional messages files if you wish; if you do, the users will have the option of choosing between all languages loaded.  Note however that the messages file or files must be loaded *after* the main SplitsBrowser JavaScript file.
 
##### Starting SplitsBrowser

    <script type="text/javascript">
     SplitsBrowser.loadEvent("url/to/some/event/data");
    </script>
 
This starts SplitsBrowser and reads the event data from the specified URL.  SplitsBrowser fills the entire browser window.

The URL can point to a static file, or it can invoke some server-side code (written in whatever language you choose) that will fetch the data.  Note that the URL must point to a resource on the same server that the page originated from.  This is to avoid cross-domain issues.

##### `<noscript>` element.
    
Finally, there is the `<noscript>` element.  This is used to provide some content to users that have JavaScript disabled in their browser.  The content of this can be customised as you like:
 
     <noscript>
      <h1>SplitsBrowser &ndash; JavaScript is disabled</h1>

      <p>Your browser is set to disable JavaScript.</p>
  
      <p>SplitsBrowser cannot run if JavaScript is not enabled.  Please enable JavaScript in your browser.</p>
     </noscript>
     
     
### How do I tell SplitsBrowser what format of file is used (e.g. CSV or OE)?

You don't.  SplitsBrowser automatically detects which format is being used.


### I have a `<div>` that runs across the top of my page.  Can SplitsBrowser adjust its height so that it uses all of the space in the window below this top bar?

Yes.

If you tell SplitsBrowser about a bar running across the top of the window, SplitsBrowser will be able to adjust its height so that it fills the remaining space in the window.  To do this, pass as one of the options to `SplitsBrowser.loadEvent` either the DOM element itself, or a CSS selector that will find it.  For example, if your top bar looks like

    <div id="topBar">
      <!-- top-bar content... -->
    </div>

then either of the following should work:

    <script type="text/javascript">
     SplitsBrowser.loadEvent("url/to/some/event/data", {topBar: document.getElementById("topBar")});
    </script>

or

    <script type="text/javascript">
     SplitsBrowser.loadEvent("url/to/some/event/data", {topBar: "#topBar"});
    </script>

*Note:* The 'old' way of doing this, by putting the top bar as the second parameter to `loadEvent`, is still supported, but is deprecated.  Please use the above format, as it allows for further options to be introduced into SplitsBrowser in the future.

### Can SplitsBrowser handle gzipped data?

SplitsBrowser cannot gzip-decompress data.  However, browsers can.

If you wish to gzip-compress the data sent from your server, by all means do so.  If you do so, your server must include the following header in the HTML response:

    Content-Encoding: gzip

This header tells the browser that the data has been gzipped and it should gzip-decompress the data after it has been received.


### What character sets can I use with SplitsBrowser?

In short, you can use any character set you choose, as long as you are careful.

The character set in the `<meta charset="...">` element at the top of the page controls the character set for the page itself.  It also specifies the character set of any event data loaded, if the responses from the server don't specify a character set.  The `charset="UTF-8"` attribute in the various `<script>` elements ensures that these libraries are always loaded using UTF-8 rather than what character set you choose for your HTML page.  The source of SplitsBrowser is written in UTF-8 (in fact, it's entirely in US-ASCII characters), as are the versions of jQuery and D3 used.  

Ideally, the URL used to fetch event data should call server-side code, written in whatever language you choose, rather than by linking directly to a static file.  This server-side code can then set the character set used by the event data by adding a header such as the following to the response:

    Content-Type: text/plain; charset=ISO-8859-1

If the response doesn't specify the character set, it defaults to the character set in the `<meta charset="...">` element at the top.


### I'd like to translate SplitsBrowser to another language.  How?

Firstly, thanks!

User-viewable messages used by SplitsBrowser are in the [`lang/`](https://github.com/LukeWoodward/SplitsBrowser/tree/master/lang) subfolder. Copy the existing `messages-en_gb.js` file, translate the strings to another language and replace the language code `en_gb` in the line `SplitsBrowser.Messages.en_gb = {` with a suitable code for the new language.

Messages files do not contain every possible user-visible string.  Some of the more obscure and unlikely warnings and errors that may be generated by invalid data files have been left in English.  I don't want to impose on translators the burden of translating obscure messages that will rarely if ever be shown to a user.

However, if you have seen SplitsBrowser show one of these messages more than once, and you feel it should be internationalised, please let me know.

Please use the UTF-8 character set for the messages files.

Also, if you find an error in any of the translations, or can provide one of the missing translations (see issue <a href="https://github.com/LukeWoodward/SplitsBrowser/issues/20">#20</a>), please let me know.

### Why aren't accented characters in people's names appearing correctly?

Chances are you aren't using the right character set for your data file.

If the data is in ISO-8859-1 but your page says that it uses UTF-8, the faulty characters will appear as question-marks inside black diamonds.  If the data is in UTF-8 but your page says ISO-8859-1, an accented character such as `é` will be replaced by a sequence of two or more accented characters and/or symbols such as `Ã©`.  Try adding a `Content-Type` header as mentioned in a previous section.

### Why do I get a message saying 'Line *NN* is missing a class for the competitor' in Internet Explorer only?

You are using the wrong character set for your data.

Internet Explorer has been told the data it is reading is in UTF-8, but it seems actually to be in ISO-8859-1, for example.  IE recovers very badly from a single non-ASCII byte in data that is supposedly UTF-8, and this can lead to it swallowing up the next three or four characters.  It may happen that one of these characters is a semicolon that delimits the fields in SI CSV data.  If so, all of the data in one row will be out, and SplitsBrowser will struggle to read it.

There may well be other errors that turn up in Internet Explorer only due to its poor handling of invalid UTF-8.  If you get any errors only in Internet Explorer, the first thing to do is to use another browser to check that you have specified the correct character set.

### Is it possible for SplitsBrowser to detect what language the user's browser is in?

Strictly speaking, no.  The most reliable way to detect the language of the user's browser is by using the HTTP `Accept-Language` header.  This is unavailable to JavaScript, so SplitsBrowser cannot get at it.

It's better to detect the language server-side by reading this header, see if the detected language is one of those supported, and pass this language as the `defaultLanguage` option when starting SplitsBrowser:

    <script type="text/javascript">
     SplitsBrowser.loadEvent("url/to/some/event/data", {defaultLanguage: "nl_nl"});
    </script>

If the `defaultLanguage` option is not specified, or no messages file for this language has been loaded, SplitsBrowser will use the first messages file loaded.

### I'd like SplitsBrowser to show a country flag depending on the currently-selected language.  How do I do that?

**This feature is only supported in version 3.3.0 and earlier.  3.3.1 adds a language selector, which will display the currently-selected language.**

You can ask SplitsBrowser to draw a country flag in the top bar by adding the `flagImageURL` option to the call to `SplitsBrowser.loadEvent`, for example:

    <script type="text/javascript">
     SplitsBrowser.loadEvent("url/to/some/event/data", {flagImageURL: "url/to/some/image.png"});
    </script>

This is optional; if you don't wish to show a country flag, simply omit the `flagImageURL` option.

You can additionally specify `flagImageWidth` and `flagImageHeight` options, which specify the width and height of the image.

A flag with a height of about 20 pixels looks best.


### What event data formats are supported by SplitsBrowser?

SplitsBrowser supports the following data formats:

* 'SplitsBrowser' CSV format, with the addition that start times can include seconds,
* OE CSV format, with fields separated by semicolon, comma, tab or backslash, with 44, 46 or 60 columns before the control data begins,
* Some HTML file formats:
  * OE2003 (preformatted HTML),
  * OEvent (tabular, with all result data in one table),
  * OE2010 (3 tables per class, intermixed A and B class variations *not* supported, however),
* A 'triple-column' CSV format, identified by there being three columns per control (Control, Time, Points),
* IOF v2.0.3 or v3.0 XML formats (`complete` status only).

Support for some of these may be a little sketchy.  If you have a file that you believe is of a format on this list, but SplitsBrowser doesn't appear to support it, please let me know.  You might also like to try loading it on the [file load test page](http://www.lack-of.org.uk/dev/splitsbrowser/splitsbrowser-file-load-test.html), to see if the latest version of SplitsBrowser can load the data.


### I'd like to use SplitsBrowser 'offline', e.g. by allowing people to download a ZIP file including the data, which the users can then open on their computer.  How do I do this?

Firstly, the call to `SplitsBrowser.loadEvent('...')` doesn't always work viewing an HTML page stored on your computer rather than retrieved from a website (i.e. when using the `file:` protocol).  Firefox supports this behaviour, but Internet Explorer and Chrome do not.

Instead, put the data into a JavaScript string and pass that the `SplitsBrowser.readEvent()`.  For example:

```
 <script type="text/javascript">
  var data = 'One control, 1\n' +
             'First,runner,ABC,10:00,01:48,07:38\n' +
             'Second,runner,DEF,10:30,03:27,06:52\n' +
             'Third,runner,GHI,11:00,04:41,07:55\n';
 
  SplitsBrowser.readEvent(data);
 </script>
```

You can pass to `SplitsBrowser.readEvent` any of the options to `SplitsBrowser.loadEvent` mentioned above.

Don't forget the newlines `\n` at the end of each line.  Also, take care when the data contains quote characters `'` or backslashes `\`.

Internet Explorer disables JavaScript on local files, but if you click 'Allow blocked content' at the bottom, IE should relent and reload the page.

Along with the HTML page you generate, it's up to you whether you include the CSS stylesheet, the Modernizr, jQuery and/or D3 scripts, the language file and the unsupported-browser page in the ZIP or link to them externally.  Of course, if you wish the users to be able to view the data completely offline, i.e. without an Internet connection, you will need to include all of these files within the ZIP file.


### I run a copy of SplitsBrowser on my website.  I'd like to upgrade to the latest version.  How do I do this?

You'll need to update the main 'minified' JavaScript file `splitsbrowser.min.js`, the CSS stylesheet `styles.css` found under the `css` folder, and any language files used. 

If you use any language files other than English, check [issue #20](https://github.com/LukeWoodward/SplitsBrowser/issues/20) to see if there are any translations that still need to be done for those languages.

If you are upgrading from a version before 3.3.1 to version 3.3.1 or later, ensure that each of the messages files contains a line `SplitsBrowser.Messages.xx = {` instead of `SplitsBrowser.Messages = {`.

If you are upgrading from a version before 3.4.0 to version 3.4.0 or later, please also upgrade the jQuery and D3 dependencies. Version 3.4.0 now uses jQuery 3.1.1 and D3 v4, whereas older versions used jQuery 2 and D3 v3.

If you are upgrading from a version before 3.4.4 to version 3.4.4 or later, please also upgrade the jQuery and D3 dependencies. Version 3.4.4 now uses jQuery 3.4.1 and D3 v5.  Please note that you may run into issue #64 if you run SplitsBrowser 3.4.4 or later with jQuery 3.1.1.

Before you upgrade, you can take a look at the [file load test page](http://www.lack-of.org.uk/dev/splitsbrowser/splitsbrowser-file-load-test.html), which should have the latest version.

### What versions of D3.js can I use SplitsBrowser with?

SplitsBrowser version 3.4.0 or later supports D3.js version 4 and 5.  SplitsBrowser version 3.4.0 or later won't work with D3 v3 or older.

SplitsBrowser does not presently work with D3.js v6.  Work is under way to support this, but note that D3.js v6 does not work with older browsers such as Internet Explorer, so if we are to adopt D3.js v6 we must also drop support for these browsers.

For the time being please continue to use D3.js v5.

### What options are there to `SplitsBrowser.loadEvent`?

`SplitsBrowser.loadEvent` accepts the following options:

* `topBar`: [the element, or element ID, of a top bar to use](#i-have-a-div-that-runs-across-the-top-of-my-page--can-splitsbrowser-adjust-its-height-so-that-it-uses-all-of-the-space-in-the-window-below-this-top-bar).
* `defaultLanguage`: [the default language to select](https://github.com/LukeWoodward/SplitsBrowser/wiki/FAQ-for-administrators#is-it-possible-for-splitsbrowser-to-detect-what-language-the-users-browser-is-in).
* `relayMode`: when viewing a relay event, [whether to view all controls for all legs or just controls common to all legs](https://github.com/LukeWoodward/SplitsBrowser/wiki/FAQ-for-administrators#can-i-get-splitsbrowser-to-show-only-common-controls-in-relay-events).
* `permitZeroSplits`: whether to support zero-second splits (e.g. [for timed-out road crossings where the time taken to cross the road, up to a certain limit, is removed](#can-i-get-splitsbrowser-to-permit-zero-second-splits-eg-for-timed-out-road-crossings)).

`SplitsBrowser.readEvent` takes the same options.

### Does SplitsBrowser support relay events?

As of version 3.5.0, SplitsBrowser supports events containing relay classes.  Within a relay class you will be able to hover over team names to view the names of team members, and also focus on individual legs within the relay or the entire relay.

SplitsBrowser allows multiple classes with different team sizes, e.g. you can have one class with 3-runner teams and one class with 4-runner teams, in the same file.  You can also have individual classes and team classes in the same file.

There will be some limitation, however:
* Only the IOF XML v2.0.3 and v3.0 formats support relay teams.
* Relay teams must have at least two members.
* Courses can be gaffled (different competitors punch different controls), but either (a) the numbers of controls on each leg must be the same across the class, or (b) you must use common-controls mode (see the next question).
* Because courses are expected to be gaffled, control codes are ignored and there is no check for competitors in the same class punching the same controls.  It is also not possible to identify runners who ran the same gaffles.
* Within a team, competitors other than the last must be recorded as finishing at the same time as the next competitor starts.

### Can I get SplitsBrowser to show only common controls in relay events?

As of version 3.5.1, SplitsBrowser supports a common-controls mode for viewing relay-event results. To put SplitsBrowser in this mode, specify the option `relayMode: "commonControls"` in the line that initialises SplitsBrowser, for example:

     SplitsBrowser.loadEvent("url/to/some/event/data", {relayMode: "commonControls"});

In common-controls mode, SplitsBrowser will remove from each team member's results all times at controls apart from those that every runner on that leg visited.  In this mode, the restriction mentioned in the previous paragraph that each leg must have the same number of controls doesn't apply.  Note however that the same control cannot appear multiple times on a leg, and the common controls must be visited in the same order across all runners in each leg. 

The resulting graph may not necessarily tell the real picture of the relay event. For example, suppose we have the following:
* there are some common controls in the middle of a leg,
* some runners run a shorter gaffle before the common controls and a longer gaffle afterwards,
* some runners run a longer gaffle before the common controls and a shorter gaffle afterwards.

The graphs will likely show the teams that have the shorter gaffle before the common controls as appearing to do better to the common controls than teams who have the longer gaffle first. Ultimately, however, there is unlikely to be a perfect way to visualise a relay event that shows a realistic picture of exactly how the race unfolded over time, as that information just isn't in the results files.

This setting is controlled by an option because whether you use common-controls mode is likely to be a preference of the club or organisation hosting SplitsBrowser. Also, each of the two modes is capable of loading files that the other can't. I was first asked to support relay teams in SplitsBrowser by a pull request that I was unable to accept, but it seemed clear to me from this person's intentions that they were interested in viewing all legs of each runner.

Common-controls mode has no effect on individual (i.e. non-relay) events.

### Can I get SplitsBrowser to permit zero-second splits (e.g. for timed-out road crossings)?

You can indeed, this is done by specifying the option `permitZeroSplits: true` in the line that initialises SplitsBrowser:

     SplitsBrowser.loadEvent("url/to/some/event/data", {permitZeroSplits: true});

If this option is not specified, zero-second splits are regarded as dubious (in reality nobody can move from one control to another instantaneously) and SplitsBrowser will attempt to remove them from the graphs.