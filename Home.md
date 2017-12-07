This wiki contains the documentation of how certain known and new concepts of the previous TSB websites are handled in Joomla! 3.x.

In the navigation bar at the right you can find links to major concepts.
Minor concepts are documented below.

## Subtitle
In Wordpress we had a plugin to store an additional subtitle for each page.
There is no clean and simple plugin to achieve that in Joomla! that I'm aware of.
For now, subtitles are hard-coded in the `handballteam` article template.

I could write a plugin for that and use a new database table to store subtitles per article and trigger the plugin in the article templates.
Maybe this plugin could also store additional team information such as the respective news category and therefore maybe this plugin should rather be a component supporting localization.
Maybe I could integrate that with the NuLiga component to automatically create NuLiga tables from NuLiga team ids.