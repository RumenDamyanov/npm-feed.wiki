# 📄 Formats

| Call | Result |
| --- | --- |
| `feed.toXML()` | RSS 2.0 |
| `feed.toXML('rss')` | RSS 2.0 |
| `feed.toXML('atom')` | Atom 1.0 |

There is no `render()` method and no `FeedFactory`. Create a `Feed` and call `toXML()`.

`new Feed({ prettyPrint: true })` formats the XML. `escapeContent` defaults to `true`.

`getStats()` returns counts for the items currently on the feed.
