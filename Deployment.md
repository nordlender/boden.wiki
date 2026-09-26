# Deployment

SQLite requires a persistent filesystem, so Boden deploys to a single plain VPS (e.g. Hetzner, DigitalOcean) — not a serverless platform.

```bash
npm run build

npm install -g pm2
pm2 start dist/server/entry.mjs --name rental-shop
pm2 save
```

```nginx
# /etc/nginx/sites-available/rental-shop
server {
    server_name yourdomain.com;
    location / {
        proxy_pass http://localhost:4321;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
certbot --nginx -d yourdomain.com
```

Daily database backup:

```bash
# crontab -e
0 3 * * * sqlite3 /path/to/data/rental.db ".backup /backups/rental-$(date +\%F).db"
```

## Auth provider note

Bloc isn't swappable by changing an import — see [[Auth and Roles|Auth-and-Roles]] for why moving identity providers means writing a new hand-rolled config, not a one-line change.

## Checklist before go-live

- [ ] Set `BLOC_APPID`, `OAUTH_CLIENT_SECRET`, `REDIRECT_URL`, `AUTH_SECRET` in production env
- [ ] Register the production callback URL (`<REDIRECT_URL>api/auth/callback/bloc`) with bloc
- [ ] Set `ADMIN_USER_IDS` / `MODERATOR_USER_IDS` for the real production bloc user ids
- [ ] Ensure `data/` is writable by the Node process
- [ ] Set up daily SQLite backups
- [ ] Enable HTTPS via Certbot
- [ ] Build the moderator review/retrieve/confirm/return pages (see [[Moderator Flow|Moderator-Flow]]) before relying on the full order lifecycle in production — today only cart → reservation → order creation is implemented
- [ ] Test on mobile at 375px: catalogue grid, product detail, cart, reservation form, checkout form
