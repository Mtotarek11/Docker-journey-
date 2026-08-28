# --- Stage 1: Build ---
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json ./
RUN npm install

# --- Stage 2: Runtime ---
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production

# نقل المكتبات وكود التطبيق
COPY --from=builder /app/node_modules ./node_modules
COPY package.json ./
COPY index.js ./

EXPOSE 3000
CMD ["node", "index.js"]
