# ![Nitro logo](http://mermade.github.io/images/testcard2.jpg) BBC Parse project

Nodejs utilities to extract PID data from the BBC's **Nitro** and legacy /programmes feeds, by category, with the benefit of 30-day programme availability. Web interface [also available](http://mermade.github.io/bbc/category.html). RSS adaptor [here](https://bbc-rss.herokuapp.com)

Includes tools to build RSS feeds, dump BBC category and format codes, rebuild the [get_iplayer](http://www.infradead.org/get_iplayer/html/get_iplayer.html) download history from existing files, and to ignore programmes (add them to the get_iplayer download history without actually downloading them) by episode, series or brand PID.

[FAQ](faq)

[Radio formats and genres](Radio-categories-and-formats)

[TV formats and genres](TV-categories-and-formats)

[iBL categories](iBL-categories)

[MediaSet values](MediaSet-values)

[Channel Identifiers](MasterBrand-(channel)-ids)

<pre>
Usage: node nitro

  -h, --help        display this help
  -f, --format=ARG  Set category type=format and format=ARG
  -g, --genre=ARG   Set category type=genre and genre=ARG
  -s, --search=ARG  Search metadata. Can use title: or synopses: prefix
  -d, --domain=ARG  Set domain = radio,tv or both
  -i, --imminent    Set availability to pending (default is available)
  -p, --pid=ARG+    Query by individual pid(s), ignores options above
  -a, --all         Show programme regardless of presence in download_history
  -u, --upcoming    Show programme schedule information not history
</pre>

    Usage: d:\nodejs\bbcparse\populate_download_history.js pathspec

    Usage: d:\nodejs\bbcparse\ignore.js [--quick|-q] pid [pid...]