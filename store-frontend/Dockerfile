FROM node:22-alpine
WORKDIR /app

# Dependencias primero (capa cacheable mientras no cambien package*.json).
COPY package*.json ./
RUN npm ci

# Variables NEXT_PUBLIC_* deben existir en build time porque Next las bakea
# dentro del bundle JS. Se pueden sobrescribir con build args desde compose.
ARG NEXT_PUBLIC_APP_URL=/api
ENV NEXT_PUBLIC_APP_URL=$NEXT_PUBLIC_APP_URL

# Next también fija las rewrites (BACKEND_URL) en build time. Una variable de
# entorno tiene prioridad sobre .env.local (que apunta a localhost para dev).
ARG BACKEND_URL=http://backend:8080
ENV BACKEND_URL=$BACKEND_URL

# Código y build.
COPY . .
RUN npm run build

EXPOSE 3000
CMD ["npm", "start"]
