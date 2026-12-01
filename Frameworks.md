# 🧩 Frameworks

The package does not ship Express or Next.js helpers. Build a `Feed` in the route.

## 🚂 Express

```typescript
import express from 'express';
import { Feed } from '@rumenx/feed';

const app = express();

app.get('/feed.xml', (_req, res) => {
  const feed = new Feed({ baseUrl: 'https://example.com' });
  feed.setTitle('My Blog').setLink('https://example.com');
  feed.addItem({
    title: 'Hello World',
    description: 'My first post',
    link: 'https://example.com/hello',
    pubdate: new Date(),
  });
  res.type('application/rss+xml').send(feed.toXML('rss'));
});

app.get('/feed.json', (_req, res) => {
  const feed = new Feed({ baseUrl: 'https://example.com' });
  feed.setTitle('My Blog').setDescription('Latest posts').setLink('https://example.com');
  feed.setFeedUrl('https://example.com/feed.json');
  feed.addItem({
    title: 'Hello World',
    description: 'My first post',
    link: 'https://example.com/hello',
    pubdate: new Date(),
  });
  res.type('application/feed+json').send(feed.toJSONFeed());
});
```

## ▲ Next.js

Use the same `Feed` inside a route handler or an API route, set `Content-Type` to `application/rss+xml`, and send `feed.toXML('atom')` when you want Atom.
