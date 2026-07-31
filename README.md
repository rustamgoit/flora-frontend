# Flora Frontend

Static frontend connected to the Flora REST API.

## Local use

1. Start `flora-backend` on port 3000.
2. Serve this folder with Live Server or:

```bash
npm run serve
```

## Connect to deployed backend

Edit `js/config.js`:

```js
window.FLORA_API_URL = 'https://YOUR-BACKEND.onrender.com';
```

Then commit and push to the frontend repository. GitHub Pages can publish from the `main` branch root.
