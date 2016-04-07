# ![Nitro logo](http://mermade.github.io/images/testcard2.jpg) BBC Parse project

Nodejs utilities to extract PID data from the BBC's **Nitro** and legacy /programmes feeds, by category, with the benefit of 30-day programme availability. Web interface [also available](http://mermade.github.io/bbc/category.html). RSS adaptor [here](https://bbc-rss.herokuapp.com)

Includes tools to build RSS feeds, dump BBC category and format codes, rebuild the [get_iplayer](http://www.infradead.org/get_iplayer/html/get_iplayer.html) download history from existing files, and to ignore programmes (add them to the get_iplayer download history without actually downloading them) by episode, series or brand PID.

[FAQ](faq)

[Radio formats and genres](Radio-categories-and-formats)

[TV formats and genres](TV-categories-and-formats)

[iBL categories](iBL-categories)

[MediaSet values](MediaSet-values)

[Channel Identifiers](MasterBrand-(channel)-ids)

[ImageChef Recipes](ImageChef-recipes)

<pre>
Usage: node nitro

  -h, --help              display this help
  -b, --index_base        get_iplayer index base, defaults to 10000
  -c, --channel=ARG       Filter by channel id
  -d, --domain=ARG        Set domain = radio,tv or both
  -f, --format=ARG+       Filter by format id
  -g, --genre=ARG+        Filter by genre id. all to reset
  -i, --imminent          Set availability to pending (default is available)
  -s, --search=ARG        Search metadata. Can use title: or synopses: prefix
  -t, --payment_type=ARG  Set payment_type to free*,bbcstore,uscsvod
  -p, --pid=ARG+          Query by individual pid(s), ignores options above
  -a, --all               Show programme regardless of presence in download_history
  -m, --mediaset          Dump mediaset information, most useful with -p
  -o, --output            output in get_iplayer cache format
  -r, --rss=ARG           output in RSS 2.0 format
  -u, --upcoming          Show programme schedule information not history
</pre>

    Usage: d:\nodejs\bbcparse\populate_download_history.js pathspec

    Usage: d:\nodejs\bbcparse\ignore.js [--quick|-q] pid [pid...]