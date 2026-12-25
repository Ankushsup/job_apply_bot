# Contributing to `job_apply_bot`

Thank you for your interest in contributing! Bug fixes, new job board adapters, deliverability improvements, and documentation updates are welcome.

## Adding a New Job Source Adapter

1. Create a small scraper module (or add to an existing category module such as `new_platforms_scraper.js` or `ats_crawler.js`).
2. Return normalized job objects with:
   ```js
   {
     id: 'source-unique-id',
     title: 'Backend Engineer',
     company: 'Company Name',
     location: 'Remote / India',
     tags: 'Node.js, Go, Backend',
     description: 'Plain text summary...',
     url: 'https://...',
     source: 'Source Display Name'
   }
   ```
3. Ensure safe filtering (avoid English false positives such as `"go to"` when matching `Go` roles) and graceful timeout/rate-limit handling (`429` / backoff).
4. Wire the adapter into `index.js` inside `Promise.all([...])`.

## Local Checks Before Opening a Pull Request

```bash
npm install
for f in *.js chrome-autofill-extension/*.js; do node -c "$f" || exit 1; done
npm test
```

## Security & Privacy Rules

- Never commit `.env` files, API keys, SMTP credentials, personal resumes, or `data/applied_jobs.json`.
- Only scrape public endpoints/feeds and respect platform rate limits.
