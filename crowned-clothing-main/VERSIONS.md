# Versions to install — Crowned Clothing Shop Manager v1.2.0

## On each server

| Component | Version | Notes |
|---|---|---|
| Operating system | Ubuntu 24.04 LTS | What your current servers run |
| **Node.js** | **20.20.2** (minimum **20.19.0**) | Keep the Node 20 LTS you already have. Node 22 and 24 are also tested. **Node 18 and 20.0–20.18 will not work** (the build tool needs 20.19+). |
| npm | 10.x | Comes bundled with Node 20 — nothing separate to install |
| git | any recent version | Only needed for `git pull` updates |
| Caddy *(optional)* | 2.x | Only if you want HTTPS on a domain |

**Not needed:** Visual Studio / C++ build tools / Python / compilers (the database is WebAssembly, nothing is
compiled), pm2, nginx, Docker, PostgreSQL or any separate database server. On a Windows PC, just install
Node.js 20.19+ (24.x also tested) from nodejs.org.

## npm packages (exact versions — installed automatically by `npm ci`)

Runtime (the server and the app):

| Package | Version |
|---|---|
| react | 19.3.1 |
| react-dom | 19.3.1 |
| lucide-react | 1.93.0 |
| express | 5.3.0 |
| sql.js | 1.17.0 |
| bcryptjs | 3.0.3 |
| express-session | 1.19.0 |

Build tools:

| Package | Version |
|---|---|
| vite | 8.4.4 |
| @vitejs/plugin-react | 6.3.1 |
| tailwindcss | 3.4.19 |
| postcss | 8.5.35 |
| autoprefixer | 10.7.1 |
| concurrently | 10.1.0 |

Everything is the latest published release **except Tailwind CSS**, which stays on the newest 3.x (3.4.19).
Tailwind 4.x renames many utility classes (for example `rounded` and `shadow`) and changes default colours, so
moving to it needs a side-by-side visual check of every screen.

> The earlier server error (`ERESOLVE ... vite@8 ... @vitejs/plugin-react@4`) happened because vite had been
> bumped to 8 without its matching plugin. vite 8.4.4 + @vitejs/plugin-react 6.3.1 is the correct pair, and all
> versions are now pinned exactly in `package.json` and `package-lock.json`.

## Install / update commands

First install:
```
sudo apt install -y git
# Node.js 20.20.x (NodeSource or nvm), then:
cd /opt/textile-shop-manager
sudo chown -R www-data:www-data /opt/textile-shop-manager
sudo -u www-data npm ci
sudo -u www-data npm run build
sudo systemctl restart textile-shop-manager
```
Updating: `git pull`, then the same `npm ci`, `npm run build`, `systemctl restart` steps. Existing data
(`server/shop.db`) is untouched and needs no migration.

## What was tested

| | Node 20.20.2 | Node 22.23.5 | Node 24.14.1 |
|---|---|---|---|
| Production build | pass | pass | pass |
| Backend: logins, role permissions, audit trail, sessions + data surviving restart (21 checks) | pass | pass | pass |
| App screens: inventory, pagination, billing, CGST/SGST printing, purchases, payments, P&L, labels, backup/import, roles (51 checks) | pass | pass | pass |

Upgrade path: a `shop.db` created by the previous release (vite 5 / express 4) was opened by this release —
existing logins, PINs, sessions, bills, inventory and audit history all worked.
