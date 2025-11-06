# Backend Dockerfile - simple Node.js Express server
FROM node:18-alpine

# Create app directory
WORKDIR /app

# Install app dependencies (copy package.json first for better caching)
COPY package*.json ./

# Use npm ci when lockfile exists; fall back to npm install
RUN if [ -f package-lock.json ]; then npm ci --only=production; else npm install --only=production; fi

# Copy app sources
COPY . .

# Default port and expose it
ENV PORT=5000
EXPOSE 5000

# Start the server
CMD ["node", "server.js"]
