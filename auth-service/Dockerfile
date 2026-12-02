
# Su dung Node.js 20
FROM node:20-alpine

# Thu muc lam viec
WORKDIR /app

# Copy file quan ly dependencies
COPY package*.json ./

# Cai dat thu vien
RUN npm ci --omit=dev

# Copy ma nguon
COPY src ./src

# Cong Auth Service
EXPOSE 5000

# Khoi dong dich vu
CMD ["npm", "start"]
