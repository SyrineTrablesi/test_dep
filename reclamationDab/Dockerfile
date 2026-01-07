FROM node:20-alpine AS build

WORKDIR /app

# Copier les fichiers package et installer les dépendances
COPY package.json package-lock.json ./
RUN npm install

# Copier le code source et build
COPY . .
RUN npm run build

# Serveur Nginx pour servir le build
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
