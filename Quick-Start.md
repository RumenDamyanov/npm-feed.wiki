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

console.log(feed.toXML('rss'));
console.log(feed.toXML('atom'));
```

`toXML()` accepts `'rss'` or `'atom'`. The default is `'rss'`.

See [Items](Items) for images and news fields.
