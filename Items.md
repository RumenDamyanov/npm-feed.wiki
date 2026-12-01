# 📝 Items

`addItem()` takes one object. A second call adds another item. It does not replace the first.

```typescript
feed.addItem({
  title: 'Amazing Travel Guide',
  description: 'Discover the best travel destinations',
  link: 'https://example.com/travel-guide',
  author: 'Travel Blogger',
  pubdate: new Date(),
  images: [
    {
      url: 'https://example.com/images/travel.jpg',
      caption: 'Beautiful mountain landscape',
    },
  ],
  news: {
    sitename: 'Science Daily',
    language: 'en',
    publication_date: new Date(),
    title: 'Major Discovery in Quantum Physics',
  },
  translations: [
    { language: 'en', url: 'https://example.com/en/travel-guide' },
    { language: 'es', url: 'https://example.com/es/guia-de-viaje' },
  ],
});
```

Set `validate: true` on the `Feed` when you want URL and item checks before an item is stored. `allowedDomains` limits which hosts pass that check.

`toJSONFeed()` uses the same item. `guid` or `link` becomes `id`. HTML in `description` becomes `content_html`, and plain text becomes `content_text`. `category` becomes `tags`. The first image URL becomes `image`. An enclosure with a URL and MIME type becomes an attachment.
