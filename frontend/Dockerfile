
# Giai doan 1: Build React bang Node.js
FROM node:20-alpine AS build

WORKDIR /app

# Copy file quan ly dependencies
COPY package*.json ./

# Cai dat dependencies
RUN npm ci

# Copy ma nguon Frontend
COPY . .

# Cau hinh dia chi API
ARG VITE_API_BASE_URL=http://localhost:4000/api
ARG VITE_AUTH_BASE_URL=http://localhost:5000/api

ENV VITE_API_BASE_URL=$VITE_API_BASE_URL
ENV VITE_AUTH_BASE_URL=$VITE_AUTH_BASE_URL

# Build ung dung React
RUN npm run build

# Giai doan 2: Chay bang Nginx
FROM nginx:alpine

# Copy ket qua build vao Nginx
COPY --from=build /app/dist /usr/share/nginx/html

# Copy cau hinh Nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Cong Frontend
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
