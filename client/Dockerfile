# Production image for the Vite/React client: build once, then serve the static files with nginx.
# nginx also proxies /api/ to the Spring Boot "server" service, so the browser talks to one address.
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
