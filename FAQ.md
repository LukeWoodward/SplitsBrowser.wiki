This page contains answers to questions people may have about SplitsBrowser.  Please see also the [help page for the original SplitsBrowser applet](http://www.splitsbrowser.org.uk/help/mainhelp.shtml).

* <a href="#why-does-my-events-data-look-strange-in-splitsbrowser">Why does my event's data look strange in SplitsBrowser?</a>
* <a href="#what-is-original-data-and-why-does-splitsbrowser-give-me-the-option-to-show-it">What is 'original data' and why does SplitsBrowser give me the option to show it?</a>
* <a href="#why-does--appear-beside-a-competitors-name-on-the-right-of-the-graph">Why does '???' appear beside a competitor's name on the right of the graph?</a>
* <a href="#does-splitsbrowser-support-score-events">Does SplitsBrowser support score events?</a>

For those who wish to host SplitsBrowser on their own website, there is also the [FAQ for administrators](https://github.com/LukeWoodward/SplitsBrowser/wiki/FAQ-for-administrators).

### Why does my event's data look strange in SplitsBrowser?

Firstly, *take a look at the results table*.  If the graphs of an event's data look odd in SplitsBrowser, this is often because the data is odd.  Look for any excessively low or high split times.

If that doesn't help, read on.

### What is 'original data' and why does SplitsBrowser give me the option to show it?

Certain oddities in event results data can be caused by odd glitches in electronic punching equipment, or a SI unit's clock being slow.  SplitsBrowser attempts to detect errant times and omit them from the graph in order to make it easier to visualise the rest of the data.  If a competitor has recorded a time of `11:52:54` to control 1 and a cumulative time of `3:48` to control 2 (this has actually happened), then clearly the time to the first control is incorrect.  Attempting to plot this data leads to this arguably-incorrect split having a massive effect on the graph to the point that it's barely possible to visualise the rest of the data.

If SplitsBrowser has detected any such times, then dotted lines are shown connecting the controls on either side of the 'dubious' time.  The times themselves and affected splits are greyed out on the results table.

SplitsBrowser cannot fix all possible problems with data like this, and it doesn't pretend to.  In particular, it will never mark the finish time as dubious.  If you opt to show original data, SplitsBrowser will reinstate all supposedly-dubious times and plot the data regardless.

SplitsBrowser cannot detect dubious split times in the 'SplitsBrowser CSV' format.  This format contains the split times from one control to the next rather than the cumulative times since the start.  If one split time were to be marked as dubious, it would not be possible to determine the cumulative times for any controls beyond that.  (SplitsBrowser uses both split and cumulative times.  When reading event data using one set, it calculates the other set.)

All other formats contain cumulative times at each control, and so marking a single cumulative time as dubious affects only the legs into and out of that control.  

### Why does '???' appear beside a competitor's name on the right of the graph?

'???' appears besides a competitor name if you have chosen to view 'time loss', and SplitsBrowser is unable to calculate the time loss for that competitor.  The competitor has punched all controls, and therefore *should* have time-losses, but SplitsBrowser is unable to provide them.  On the other hand, the time-loss for a mispuncher is shown as '-----'; as they have not completed the course they cannot have time-losses calculated.

The time loss cannot be calculated if the competitor has any dubious times, or if they have a zero split time that cannot be marked as dubious.  A zero split in the SplitsBrowser CSV format cannot be marked as dubious, nor can a zero split recorded for the finish in the other formats.

'???' is also shown for the 'Total time', 'Split time' and 'Behind fastest' statistics for a competitor when the mouse is over a control the competitor has a dubious time at.  It is also shown for the split time away from that control.

### Does SplitsBrowser support score events?

At present, no, there is no support for score events.  It wouldn't be a trivial job to add such support, but I don't wish to start on this if nobody else has any interest in it.  If you are interested, please let <a href="https://github.com/LukeWoodward">me</a> know!


### What does a warning triangle on the top row mean?

A warning triangle on the top row indicates that there are some minor issues with the data SplitsBrowser read in.  Such issues could include competitors not having the expected controls or number of controls, or not being able to determine the class of a competitor.  In this situation, some competitors may be missing from the event.  Clicking on the warning triangle will give you more details about what the problems are.