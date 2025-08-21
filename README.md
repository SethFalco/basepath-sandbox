This is just a minimal app from `create-next-app`, stripped down, and with only one meaningful change ­— I specify `basePath` in `next.config.mjs`.

I would expect the output after launching the app to change. Otherwise, if I visit the URL that Next.js outputs, I'll just be taken to a 404.

## Expected

```
$ npm run dev

> basepath-sandbox@0.1.0 dev
> next dev

   ▲ Next.js 15.5.0
   - Local:        http://localhost:3000/sfw
   - Network:      http://192.168.178.64:3000/sfw
```

## Actual

```
$ npm run dev

> basepath-sandbox@0.1.0 dev
> next dev

   ▲ Next.js 15.5.0
   - Local:        http://localhost:3000
   - Network:      http://192.168.178.64:3000
```
