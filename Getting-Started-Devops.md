### Client Information
- Tech Stack: Vite, Vue.js, Vercel
- Deploy is simple just push to main and vercel will pull latest
- Vercel takes latest code and builds it using vite (running `npm run build`)
- It then takes the output directory (dist) and serves it
- Uses node.js version 22
- Domain is CNAME record and Vercel gives the record an SSL Certificate (so does cloudflare)
- Vite prefixed ENV vars are compiled into the dist folder

### Server Information


