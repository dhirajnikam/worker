# worker
You are OpenAI Codex. Output a SINGLE bash script only (no commentary) that, when saved as setup.sh and executed (bash setup.sh), creates a working monorepo with:

- apps/api : Node.js (TypeScript) Express API + Socket.IO, in-memory storage, CORS for both PWAs, auth with hardcoded tokens (no DB).
- apps/customer-pwa : React + Vite + TypeScript PWA (login, new request, my requests, realtime toast notifications).
- apps/jobs-pwa : React + Vite + TypeScript PWA (login, worker jobs list + apply, admin panel to accept applications, realtime notifications).

Ports:
- API: 5001 (HTTP + Socket.IO on same origin)
- Customer PWA: 5173
- Jobs PWA: 5174

Auth (hardcoded):
- Users:
  - customer: { id:1, name:'Alice', email:'alice@demo', role:'customer', token:'token-customer' }
  - worker:   { id:2, name:'Bob',   email:'bob@demo',   role:'worker',   token:'token-worker' }
  - admin:    { id:3, name:'Kapil', email:'admin@demo', role:'admin',    token:'token-admin' }

Backend in-memory models (TypeScript types):
  type Role = 'customer' | 'worker' | 'admin';
  type User = { id:number; name:string; email:string; role:Role; token:string };
  type Request = { id:number; customerId:number; type:'SOLAR'|'WIND'; location:string; date:string; notes?:string; status:'OPEN'|'ASSIGNED'|'COMPLETED'; assignedToId?:number };
  type Application = { id:number; requestId:number; workerId:number; status:'APPLIED'|'ACCEPTED'|'REJECTED' };

REST Endpoints:
  POST  /auth/login        {email} -> {token,user}
  GET   /health            -> { ok:true }

  POST  /requests              (auth: customer) body {type,location,date,notes?} -> create OPEN request for req.user.id, emit 'request:new' to admins & workers
  GET   /requests              (auth: any) query mine=1 | status=OPEN|ASSIGNED|COMPLETED -> list
  PATCH /requests/:id/status   (auth: admin) body {status, assignedToId?} -> update; if ASSIGNED + assignedToId set

  POST  /requests/:id/apply    (auth: worker) -> create Application{APPLIED} (prevent dup; only if request OPEN), emit 'application:new' to admins
  GET   /applications          (auth: admin) optional query requestId -> list
  POST  /applications/:appId/accept (auth: admin) -> set app ACCEPTED; set request ASSIGNED + assignedToId=app.workerId; set other apps for same request to REJECTED; emit 'application:accepted' to room 'user:{workerId}'

Socket.IO (server):
  - Attach to same HTTP server, CORS allow http://localhost:5173 and http://localhost:5174
  - Client connects with auth token in query (?token=...)
  - Validate token -> identify user -> join rooms:
      'role:admin' for admins
      'role:worker' for workers
      'user:{id}' for every user
  - On events:
      emit 'request:new' payload {request} to 'role:admin' and 'role:worker'
      emit 'application:new' payload {application, request} to 'role:admin'
      emit 'application:accepted' payload {application, request} to 'user:{workerId}'

Customer PWA pages:
  - /login (email default 'alice@demo')
  - /new-request (form: type SOLAR/WIND, location, date (datetime-local), notes)
  - /my-requests (list mine, show status, assignedToId if present)
  - Realtime toast notifications for 'request:new' (informational), 'application:accepted' (N/A to customer but show general info OK)

Jobs PWA pages:
  - /login (radio shortcuts for 'bob@demo' worker and 'admin@demo' admin)
  - /jobs (worker view):
      GET /requests?status=OPEN -> list with Apply buttons (POST /requests/:id/apply)
      Realtime:
        - On 'request:new' -> refetch list + toast
        - On 'application:accepted' (only worker target) -> toast + refetch
  - /admin (admin view):
      - List Applications grouped by request (GET /applications and cross-fetch /requests)
      - Accept button -> POST /applications/:appId/accept
      Realtime:
        - On 'application:new' -> refetch + toast
        - On 'request:new' -> refetch + toast

Both PWAs common:
  - React Router
  - @tanstack/react-query for data fetching
  - socket.io-client for realtime
  - Minimal PWA: public/manifest.json; src/sw.ts (cache '/' and '/index.html', network-first)
  - src/lib/api.ts with baseURL http://localhost:5001, getToken/setToken, fetchJSON wrapper (adds Authorization Bearer)
  - src/lib/socket.ts to create a singleton io() client connecting with ?token=<token> and auto-reconnect
  - Simple toast system: src/components/Toast.tsx + useToast hook (queue messages); use for notifications
  - Simple CSS utilities (no Tailwind): .container, .card, .btn, .input, .row, .col, .mt-*, .mb-*

Script must:
  - Use `set -e`
  - Create folders/files with here-docs
  - Use `npm create vite@latest <name> -- --template react-ts` for PWAs (non-interactive)
  - For API: create package.json, tsconfig.json, src/index.ts
  - Install for API: express cors zod socket.io
    Dev: typescript ts-node-dev @types/node @types/express @types/cors
  - Install for PWAs: react-router-dom @tanstack/react-query socket.io-client
  - Write complete runnable code with correct imports (TypeScript)
  - Do NOT start servers automatically; only print run instructions

File specifics:

Root:
  README.md with quickstart and demo steps

apps/api/package.json scripts:
  "dev": "ts-node-dev --respawn --transpile-only src/index.ts",
  "build": "tsc",
  "start": "node dist/index.js"

apps/api/tsconfig.json: standard TSNode setup (es2020, module commonjs, outDir dist, rootDir src)

apps/api/src/index.ts:
  - Express app + HTTP server + Socket.IO server
  - CORS allow origins http://localhost:5173 and http://localhost:5174
  - express.json()
  - In-memory arrays: users, requests, applications; id counters
  - Seed 3 users
  - auth middleware: Bearer token -> req.user
  - roleGuard(...roles)
  - REST endpoints exactly as described above (with emits at the right places)
  - Socket.IO connection handler:
      read token from socket.handshake.query.token
      find user by token; if not found disconnect
      join 'user:{id}' and 'role:{role}'
      console.log connects/disconnects
  - Start server on process.env.PORT || 5001

For both PWAs (customer-pwa and jobs-pwa):
  - public/manifest.json (basic)
  - src/styles.css (minimal utilities)
  - src/lib/api.ts (baseURL, token helpers, fetchJSON)
  - src/lib/socket.ts (singleton socket.io-client connecting with token, export `getSocket()` that reconnects on token changes)
  - src/components/Toast.tsx and src/hooks/useToast.ts (simple queued toasts)
  - src/sw.ts (very small cache)
  - src/main.tsx:
      - QueryClientProvider
      - BrowserRouter
      - Toast container mounted at root
      - register SW
  - index.html links manifest and styles.css

Customer PWA pages:
  - src/pages/Login.tsx:
      email input (default 'alice@demo'); POST /auth/login; store token+user; connect socket with token; navigate /new-request
  - src/pages/NewRequest.tsx:
      form -> POST /requests (Bearer token) -> on success navigate /my-requests
      on submit success, show toast "Request submitted"
  - src/pages/MyRequests.tsx:
      GET /requests?mine=1
      subscribe socket events:
        - 'application:accepted' (informational)
        - 'request:new' (informational)
      on event, refetch + toast
  - src/App.tsx:
      routes { /login, /new-request, /my-requests }, basic nav

Jobs PWA pages:
  - src/pages/Login.tsx:
      radio: worker(bob@demo) / admin(admin@demo) / custom input
      login -> store token/user; connect socket; route worker->/jobs, admin->/admin
  - src/pages/Jobs.tsx:
      GET /requests?status=OPEN -> list with Apply (POST /requests/:id/apply)
      socket:
        - 'request:new' -> toast + refetch
        - 'application:accepted' (personal channel) -> toast + refetch
  - src/pages/Admin.tsx:
      fetch applications via GET /applications; also fetch all requests for mapping
      render grouped by requestId; Accept -> POST /applications/:appId/accept
      socket:
        - 'application:new' -> toast + refetch
        - 'request:new' -> toast + refetch
  - src/App.tsx:
      routes { /login, /jobs, /admin }, show role in header; logout clears token and disconnects socket

At end of script, print:

How to run:
  1) cd apps/api && npm i && npm run dev
  2) cd apps/customer-pwa && npm i && npm run dev
  3) cd apps/jobs-pwa && npm i && npm run dev -- --port 5174

Demo:
  - Customer: http://localhost:5173 -> login alice@demo -> New Request -> My Requests
  - Worker:   http://localhost:5174 -> login bob@demo -> Jobs -> Apply
  - Admin:    http://localhost:5174 -> login admin@demo -> Admin -> Accept
  - Watch toasts appear and lists auto-refresh via Socket.IO
