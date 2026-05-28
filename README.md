# comchat

Comchat is a Telegram-inspired MERN real-time messaging application using React, Vite, Tailwind CSS, Express, MongoDB, Socket.io, JWT auth, media uploads, notifications, channels, groups, admin tooling, and WebRTC signaling.

## Quick start

1. Install dependencies:

   ```bash
   npm run install:all
   ```

2. Copy environment files:

   ```bash
   cp server/.env.example server/.env
   cp client/.env.example client/.env
   ```

3. Set `MONGODB_URI`, JWT secrets, client URL, and Cloudinary credentials in `server/.env`.

4. Run the app:

   ```bash
   npm run dev
   ```

5. Open `http://localhost:5173`.

## Features implemented

- Email/password and phone-first signup flows, login/logout, refresh tokens, secure cookies, protected routes, session tracking, password reset and verification endpoints.
- Real-time private, group, and channel chats with Socket.io rooms, reconnect sync, online status, typing indicators, read receipts, message status updates, optimistic sending, editing, deleting, forwarding, pinning, reactions, saved messages, scheduled messages, and unread counters.
- Media pipeline with Multer validation, Cloudinary-ready storage, upload progress UI, drag-and-drop attachments, gallery metadata, and message attachments.
- WebRTC signaling for voice/video calls, screen sharing controls, call notifications, ICE candidate exchange, reconnect events, and responsive call UI.
- Telegram-style responsive UI with dark/light themes, sidebar, mobile bottom navigation, glass surfaces, animated transitions, emoji picker, loading skeletons, keyboard shortcuts, PWA support, and notification permission handling.
- Admin dashboard for users, reports, groups, channels, active sessions, platform statistics, and moderation actions.
- Security middleware: Helmet, CORS, cookie auth, rate limiting, Mongo sanitization, XSS cleaning, input validation, compression, structured errors, and request logging.

## Project structure

```text
client/
  src/
    animations/ components/ context/ hooks/ layouts/ pages/ routes/
    services/ store/ utils/
server/
  src/
    config/ controllers/ middleware/ models/ routes/ services/
    sockets/ utils/ validators/
```

## Environment

See [server/.env.example](server/.env.example) and [client/.env.example](client/.env.example).

## Deployment guide

For a detailed step-by-step deployment walkthrough, see [DEPLOYMENT.md](DEPLOYMENT.md).

### MongoDB Atlas

1. Create an Atlas cluster.
2. Create a database user.
3. Add your deployment IP allowlist, or use `0.0.0.0/0` for managed hosts.
4. Copy the connection string into `MONGODB_URI`.

### Cloudinary

1. Create a Cloudinary account.
2. Copy cloud name, API key, and API secret.
3. Add them to `server/.env`.

### Backend on Render or Railway

1. Create a new Web Service from this repository.
2. Set the root directory to `server`.
3. Build command: `npm install`.
4. Start command: `npm start`.
5. Add the environment variables from `server/.env.example`.
6. Set `CLIENT_URL` to the Vercel frontend URL.
7. Enable HTTPS. Cookies are configured for secure production delivery.

### Frontend on Vercel

1. Import this repository in Vercel.
2. Set the project root directory to `client`.
3. Framework preset: Vite.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Add:

   ```text
   VITE_API_URL=https://your-backend.example.com/api
   VITE_SOCKET_URL=https://your-backend.example.com
   ```

7. Deploy.

### Production notes

- Configure a TURN provider for production WebRTC reliability and set `VITE_TURN_URL`, `VITE_TURN_USERNAME`, and `VITE_TURN_CREDENTIAL`.
- Use Redis adapter for Socket.io when scaling to multiple backend instances.
- Replace local fallback upload storage with Cloudinary credentials before production launch.
- Keep `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, and cookie secret unique and private.
