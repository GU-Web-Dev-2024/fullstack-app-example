# Frontend Dockerfile - multi-stage build for a Create React App project

# Build stage
FROM node:18-alpine AS build
WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci

# Copy sources and build
COPY . .
RUN npm run build

# Production stage - serve with nginx
FROM nginx:1.23-alpine

# Remove default nginx static content
RUN rm -rf /usr/share/nginx/html/*

# Copy build artifacts from the build stage
COPY --from=build /app/build /usr/share/nginx/html

# Expose port 80 for the webserver
EXPOSE 80

# Start nginx in the foreground
CMD ["nginx", "-g", "daemon off;"]
