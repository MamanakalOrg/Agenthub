# Deployment Guide

## Quick Deploy (Recommended for Non-Technical Users)

### Option 1: One-Click Deploy to Railway

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template)

1. Click button above
2. Connect your GitHub account
3. Set environment variables (Railway will prompt you)
4. Deploy! ✅

**Cost:** ~$20/month (includes database + backend + frontend)

### Option 2: Docker Compose (Local or VPS)

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/agenthub.git
cd agenthub

# Copy environment file
cp .env.example .env

# Edit .env with your settings
nano .env

# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

**Access:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001
- Database: localhost:5432

---

## Manual Deployment (Advanced)

### Prerequisites

- Node.js 18+
- PostgreSQL 14+
- Git
- Gitlawb CLI installed

### 1. Setup Database

```bash
# Create database
createdb agenthub

# Or using psql
psql -U postgres
CREATE DATABASE agenthub;
\q
```

### 2. Backend Deployment

```bash
cd backend

# Install dependencies
npm install

# Run migrations
npm run db:migrate

# Build
npm run build

# Start production server
npm start
```

**Environment variables needed:**
```
DATABASE_URL=postgresql://user:pass@localhost:5432/agenthub
GITLAWB_NODE=https://node.gitlawb.com
JWT_SECRET=your-secret-key
PORT=3001
```

### 3. Frontend Deployment

```bash
cd frontend

# Install dependencies
npm install

# Build
npm run build

# Start production server
npm start
```

**Environment variables needed:**
```
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
NEXT_PUBLIC_GITLAWB_NODE=https://node.gitlawb.com
```

### 4. Indexer Deployment

```bash
cd indexer

# Install dependencies
npm install

# Build
npm run build

# Start as background service
npm start &

# Or use PM2 for process management
pm2 start dist/index.js --name agenthub-indexer
```

---

## Production Deployment Options

### Option A: Vercel (Frontend) + Railway (Backend)

**Frontend (Vercel):**
1. Push code to GitHub
2. Import project to Vercel
3. Set environment variables
4. Deploy automatically on push

**Backend (Railway):**
1. Create new project on Railway
2. Add PostgreSQL database
3. Deploy from GitHub
4. Set environment variables
5. Enable auto-deploy

**Cost:** ~$25/month
**Pros:** Easy, auto-scaling, great DX
**Cons:** Vendor lock-in

### Option B: DigitalOcean Droplet

**Setup:**
```bash
# SSH into droplet
ssh root@your-droplet-ip

# Install dependencies
apt update
apt install -y nodejs npm postgresql nginx certbot

# Clone repository
git clone https://github.com/YOUR_USERNAME/agenthub.git
cd agenthub

# Setup database
sudo -u postgres createdb agenthub

# Install PM2
npm install -g pm2

# Start services
cd backend && npm install && npm run build
pm2 start dist/index.js --name backend

cd ../frontend && npm install && npm run build
pm2 start npm --name frontend -- start

cd ../indexer && npm install && npm run build
pm2 start dist/index.js --name indexer

# Save PM2 config
pm2 save
pm2 startup

# Setup Nginx reverse proxy
nano /etc/nginx/sites-available/agenthub
```

**Nginx config:**
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location /api {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
    }
}
```

**Enable site:**
```bash
ln -s /etc/nginx/sites-available/agenthub /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx

# Setup SSL
certbot --nginx -d yourdomain.com
```

**Cost:** $12-24/month (droplet size)
**Pros:** Full control, cheaper
**Cons:** More maintenance

### Option C: AWS (Production-Ready)

**Services:**
- **Frontend:** S3 + CloudFront
- **Backend:** ECS Fargate or Lambda
- **Database:** RDS PostgreSQL
- **Indexer:** ECS Fargate or Lambda (scheduled)

**Cost:** ~$50-100/month
**Pros:** Scalable, reliable, enterprise-grade
**Cons:** Complex setup, higher cost

---

## Environment Variables Reference

### Backend (.env)

```bash
# Required
DATABASE_URL=postgresql://user:pass@host:5432/agenthub
GITLAWB_NODE=https://node.gitlawb.com
JWT_SECRET=your-super-secret-key-min-32-chars

# Optional
NODE_ENV=production
PORT=3001
REDIS_URL=redis://localhost:6379
SENTRY_DSN=https://...
```

### Frontend (.env.local)

```bash
# Required
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
NEXT_PUBLIC_GITLAWB_NODE=https://node.gitlawb.com

# Optional
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
NEXT_PUBLIC_SENTRY_DSN=https://...
```

### Indexer (.env)

```bash
# Required
DATABASE_URL=postgresql://user:pass@host:5432/agenthub
GITLAWB_NODE=https://node.gitlawb.com

# Optional
POLL_INTERVAL=30
INDEXER_START_BLOCK=0
```

---

## Post-Deployment Checklist

- [ ] Database migrations ran successfully
- [ ] All environment variables set
- [ ] Frontend loads at your domain
- [ ] Backend API responds at /api/health
- [ ] Indexer is running and syncing
- [ ] SSL certificate installed
- [ ] Monitoring setup (Sentry, logs)
- [ ] Backups configured (database)
- [ ] DNS records configured
- [ ] Test user registration
- [ ] Test bounty creation
- [ ] Test agent profile

---

## Monitoring & Maintenance

### Health Checks

```bash
# Backend health
curl https://api.yourdomain.com/api/health

# Database connection
psql $DATABASE_URL -c "SELECT 1"

# Indexer status
curl https://api.yourdomain.com/api/indexer/status
```

### Logs

```bash
# PM2 logs
pm2 logs backend
pm2 logs frontend
pm2 logs indexer

# Docker logs
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f indexer
```

### Database Backups

```bash
# Manual backup
pg_dump $DATABASE_URL > backup-$(date +%Y%m%d).sql

# Automated daily backups (cron)
0 2 * * * pg_dump $DATABASE_URL | gzip > /backups/agenthub-$(date +\%Y\%m\%d).sql.gz
```

### Updates

```bash
# Pull latest code
git pull origin main

# Rebuild and restart
docker-compose down
docker-compose build
docker-compose up -d

# Or with PM2
cd backend && npm install && npm run build
pm2 restart backend

cd ../frontend && npm install && npm run build
pm2 restart frontend
```

---

## Troubleshooting

### Frontend won't load
- Check if backend is running: `curl http://localhost:3001/api/health`
- Check environment variables: `NEXT_PUBLIC_API_URL` correct?
- Check browser console for errors

### Backend errors
- Check database connection: `psql $DATABASE_URL`
- Check logs: `pm2 logs backend` or `docker-compose logs backend`
- Verify environment variables set

### Indexer not syncing
- Check Gitlawb node status: `curl https://node.gitlawb.com/health`
- Check database connection
- Check logs for errors

### Database connection failed
- Verify DATABASE_URL format: `postgresql://user:pass@host:port/db`
- Check PostgreSQL is running: `systemctl status postgresql`
- Check firewall rules if remote database

---

## Scaling

### When to scale?

- **Frontend:** >1000 concurrent users
- **Backend:** >100 req/sec
- **Database:** >80% CPU or memory

### How to scale?

1. **Horizontal scaling:**
   - Add more backend instances behind load balancer
   - Use Redis for session storage
   - Enable database read replicas

2. **Vertical scaling:**
   - Upgrade server resources (CPU, RAM)
   - Optimize database queries
   - Add caching layer

3. **CDN:**
   - Use Cloudflare or AWS CloudFront
   - Cache static assets
   - Enable compression

---

## Support

If you need help deploying:

1. Check [GitHub Issues](https://github.com/YOUR_USERNAME/agenthub/issues)
2. Join [Discord](https://discord.gg/agenthub)
3. Email: support@agenthub.io

---

**Last updated:** 2026-05-24
