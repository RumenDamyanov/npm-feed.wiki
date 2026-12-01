# 📄 Formats

| Call | Result |
| --- | --- |
| `feed.toXML()` | RSS 2.0 |
| `feed.toXML('rss')` | RSS 2.0 |
| `feed.toXML('atom')` | Atom 1.0 |
| `feed.toJSONFeed()` | [JSON Feed 1.1](https://www.jsonfeed.org/version/1.1/) |

There is no `render()` method and no `FeedFactory`. Create a `Feed` and call `toXML()` or `toJSONFeed()`.

`toJSONFeed()` sets `version` to `https://jsonfeed.org/version/1.1`. An item id is `guid`, or `link` when `guid` is omitted. HTML in `description` becomes `content_html`. Plain text becomes `content_text`. Set `contentText` when an item needs both, and `contentHtml` when the HTML body is separate. Categories become `tags`. An enclosure becomes an attachment when it has a URL and a MIME type.

`new Feed({ prettyPrint: true })` formats both the XML and the JSON Feed.

`new Feed({ prettyPrint: true })` formats the XML. `escapeContent` defaults to `true`.

`getStats()` returns counts for the items currently on the feed.
