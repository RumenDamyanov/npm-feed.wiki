# ⚡ Quick Start

```typescript
import { Feed } from '@rumenx/feed';

const feed = new Feed();

feed
  .setTitle('My Blog Feed')
  .setDescription('Latest posts from my blog')
  .setLink('https://example.com')
  .setLanguage('en')
  .addItem({
    title: 'First Post',
    description: 'This is my first blog post',
    link: 'https://example.com/posts/first-post',
    author: 'Rumen Damyanov',
    pubdate: new Date(),
  });

feed.setFeedUrl('https://example.com/feed.json');

console.log(feed.toXML('rss'));
console.log(feed.toXML('atom'));
console.log(feed.toJSONFeed());
```

`toXML()` accepts `'rss'` or `'atom'`. The default is `'rss'`. `toJSONFeed()` writes [JSON Feed 1.1](https://www.jsonfeed.org/version/1.1/). Serve it as `application/feed+json`. `setFeedUrl()` sets `feed_url`. The feed link becomes `home_page_url`.

See [Items](Items) for images and news fields.
