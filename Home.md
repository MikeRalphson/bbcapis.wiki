# BBC Parse project

Nodejs utilities to extract PID data from category feeds, with the benefit of 30-day programme availability.

Includes tools to dump BBC category and format codes, rebuild the get_iplayer download history from existing files, and to ignore programmes by episode, series or brand PID.

A Nitro based version is also in development.

[FAQ](faq)

[Radio formats and genres](Radio-categories-and-formats)

[TV formats and genres](TV-categories-and-formats)

    Usage: d:\nodejs\bbcparse\progs.js category domain format|genre|search [PID]
    Category defaults to drama/scifiandfantasy
    Domain defaults to radio
    Aggregation defaults to genre
    PID defaults to all PIDS

    Usage: d:\nodejs\bbcparse\populate_download_history.js pathspec

    Usage: d:\nodejs\bbcparse\ignore.js [--quick|-q] pid [pid...]