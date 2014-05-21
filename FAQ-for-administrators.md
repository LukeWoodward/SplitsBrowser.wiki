This page should hopefully answer questions that people who wish to host SplitsBrowser on their own website may ask.

* <a href="#how-do-i-use-splitsbrowser-on-my-website">How do I use SplitsBrowser on my website?</a>
* <a href="#how-do-i-tell-splitsbrowser-what-format-of-file-is-used-eg-csv-or-si">How do I tell SplitsBrowser what format of file is used (e.g. CSV or SI)?</a>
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
* <a href="#why-does-my-data-look-strange-in-splitsbrowser">Why does my data look strange in SplitsBrowser?</a>
* <a href="#why-does-my-events-data-look-strange-in-splitsbrowser">Why does my event's data look strange in SplitsBrowser?</a>
* <a href="#what-is-original-data-and-why-does-splitsbrowser-give-me-the-option-to-show-it">What is 'original data' and why does SplitsBrowser give me the option to show it?</a>
* <a href="#why-does--appear-beside-a-competitors-name-on-the-right-of-the-graph">Why does '???' appear beside a competitor's name on the right of the graph?</a>

### How do I use SplitsBrowser on my website?

The [splits-graph-template.html template page](https://github.com/LukeWoodward/SplitsBrowser/blob/master/splits-graph-template.html) is a good place to start, as this shows the overall structure of an HTML page used for running SplitsBrowser.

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

This section detects whether the user's browser supports SVG, and if not, redirects the user to another page.  If you wish to use this functionality, you will also need to add the [Modernizr script](https://github.com/LukeWoodward/SplitsBrowser/blob/master/modernizr-2.7.1-svg.min.js), and have a page to redirect to if the user's browser isn't supported.  The unsupported-browser page can of course be customised as you choose.

##### Loading required third-party libraries

    <script type="text/javascript" charset="utf-8" src="ajax.googleapis.com/ajax/libs/jquery/2.0.3/jquery.min.js"></script>
    <script type="text/javascript" charset="utf-8" src="d3.min.js"></script>
    
These tags load the jQuery and D3 JavaScript libraries.  SplitsBrowser depends on both of these.

jQuery can be fetched from a content distribution network (CDN) such as the Google one used above.  Using a CDN saves having to download a copy of jQuery to your server.

For D3, you can use a local copy, as shown above, or you can link to the latest version, using 

    <script src="http://d3js.org/d3.v3.min.js" charset="utf-8"></script>

See also [this section of the D3 wiki](https://github.com/mbostock/d3/wiki#installing).

##### Loading the SplitsBrowser JavaScript code and the messages file.    

    <script type="text/javascript" charset="utf-8" src="splitsbrowser.min.js"></script>
    <script type="text/javascript" charset="utf-8" src="lang/messages-en_gb.js"></script>
 
These tags load the minified SplitsBrowser JavaScript source, and an English messages file.  You may use an alternative messages file, if you have one.  Note however that the messages file must be loaded *after* the main SplitsBrowser JavaScript file.
 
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
     
     
### How do I tell SplitsBrowser what format of file is used (e.g. CSV or SI)?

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

User-viewable messages used by SplitsBrowser are in the [`lang/`](https://github.com/LukeWoodward/SplitsBrowser/tree/master/lang) subfolder. Copy the existing `messages-en_gb.js` file, translate the strings to another language, and use the resulting file in place of `messages-en_gb.js`.

This messages file does not contain every possible user-visible string.  Some of the more obscure and unlikely errors that may be generated by invalid data files have been left in English.  I don't want to impose on translators the burden of translating obscure messages that will rarely if ever be shown to a user.

However, if you have seen SplitsBrowser show one of these messages more than once, and you feel it should be internationalised, please let me know.

Please use the UTF-8 character set for the messages files.


### Why aren't accented characters in people's names appearing correctly?

Chances are you aren't using the right character set for your data file.

If the data is in ISO-8859-1 but your page says that it uses UTF-8, the faulty characters will appear as question-marks inside black diamonds.  If the data is in UTF-8 but your page says ISO-8859-1, an accented character such as `é` will be replaced by a sequence of two or more accented characters and/or symbols such as `Ã©`.  Try adding a `Content-Type` header as mentioned in a previous section.

### Why do I get a message saying 'Line *NN* is missing a class for the competitor' in Internet Explorer only?

You are using the wrong character set for your data.

Internet Explorer has been told the data it is reading is in UTF-8, but it seems actually to be in ISO-8859-1, for example.  IE recovers very badly from a single non-ASCII byte in data that is supposedly UTF-8, and this can lead to it swallowing up the next three or four characters.  It may happen that one of these characters is a semicolon that delimits the fields in SI CSV data.  If so, all of the data in one row will be out, and SplitsBrowser will struggle to read it.

There may well be other errors that turn up in Internet Explorer only due to its poor handling of invalid UTF-8.  If you get any errors only in Internet Explorer, the first thing to do is to use another browser to check that you have specified the correct character set.

### Is it possible for SplitsBrowser to detect what language the user's browser is in and use the correct language file?

Strictly speaking, no.  The most reliable way to detect the language of the user's browser is by using the HTTP `Accept-Language` header.  This is unavailable to JavaScript, so SplitsBrowser cannot get at it.

It's better to detect the language server-side, see if the detected language is one of those supported, and then write a `<script>` element with the correct messages file URL into the HTML page sent to the browser.

### I'd like SplitsBrowser to show a country flag depending on the currently-selected language.  How do I do that?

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
* SportIdent CSV format, with fields separated by semicolon, comma, tab or backslash, and with either 44 or 46 columns before the control data begins,
* Some HTML file formats:
 * OE2003 (preformatted HTML),
 * OEvent (tabular, with all result data in one table),
 * OE2010 (3 tables per class, intermixed A and B class variations *not* supported, however)
* A couple of 'alternative' CSV file formats, that I don't know where they come from:
 * 'Triple-column' format, identified by there being three columns per control (Control, Time, Points),
 * 'Nameless' format, superficially like SI CSV but with no competitor names and 60 columns before the control data.  First cell on first row contains `OE0014`.
* IOF XML format v2.0.3 (status must be `complete`, not `snapshot` or `delta`).

Support for some of these may be a little sketchy.  If you have a file that you believe is of a format on this list, but SplitsBrowser doesn't appear to support it, please let me know.

### I'd like to use SplitsBrowser 'offline', e.g. by allowing people to download a ZIP file including the data, which the users can then open on their computer.  How do I do this?

Firstly, the call to `SplitsBrowser.loadEvent('...')` doesn't always work viewing an HTML page stored on your computer rather than retrieved from a website (i.e. when using the `file:` protocol).  Firefox supports this behaviour, but Internet Explorer and Chrome do not.

Instead, put the data into a JavaScript string literal, and pass that the `SplitsBrowser.readEvent()`.  For example:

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


### Why does my event's data look strange in SplitsBrowser?

Firstly, *take a look at the results table*.  If the graphs of an event's data look odd in SplitsBrowser, this is often because the data is odd.  Look for any excessively low or high split times.

If that doesn't help, read on.

### What is 'original data' and why does SplitsBrowser give me the option to show it?

Certain oddities in event results data can be caused by odd glitches in electronic punching equipment, or a SI unit's clock being slow.  SplitsBrowser attempts to detect errant times and omit them from the graph in order to make it easier to visualise the rest of the data.  If a competitor has recorded a time of `11:52:54` to control 1 and a cumulative time of `3:48` to control 2 (this has actually happened), then clearly the time to the first control time is incorrect.  Attempting to plot this data leads to this arguably-incorrect split having a massive effect on the graph to the point that it's barely possible to visualise the rest of the data.

If SplitsBrowser has detected any such times, then dotted lines are shown connecting the controls on either side of the 'dubious' time.  The times themselves and affected splits are greyed out on the results table.

SplitsBrowser cannot fix all possible problems with data like this, and it doesn't pretend to.  In particular, it will never mark the finish time as dubious.  If you opt to show original data, SplitsBrowser will reinstate all supposedly-dubious times and plot the data regardless.

SplitsBrowser cannot detect dubious split times in the 'SplitsBrowser CSV' format.  This format contains the split times from one control to the next rather than the cumulative times since the start.  If one split time were to be marked as dubious, it would not be possible to determine the cumulative times for any controls beyond that.  (SplitsBrowser uses both split and cumulative times.  When reading event data using one set, it calculates the other set.)

All other formats contain cumulative times at each control, and so marking a single cumulative time as dubious affects only the legs into and out of that control.  

### Why does '???' appear beside a competitor's name on the right of the graph?

'???' appears besides a competitor name if you have chosen to view 'time loss', and SplitsBrowser is unable to calculate the time loss for that competitor.  The competitor has punched all controls, and therefore *should* have time-losses, but SplitsBrowser is unable to provide them.  On the other hand, the time-loss for a mispuncher is shown as '-----'; as they have not completed the course they cannot have time-losses calculated.

The time loss cannot be calculated if the competitor has any dubious times, or if they have a zero split time that cannot be marked as dubious.  A zero split in the SplitsBrowser CSV format cannot be marked as dubious, nor can a zero split recorded for the finish in the other formats.

'???' is also shown for the 'Total time', 'Split time' and 'Behind fastest' statistics for a competitor when the mouse is over a control the competitor has a dubious time at.  It is also shown for the split time away from that control.