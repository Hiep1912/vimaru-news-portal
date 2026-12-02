
# Su dung Node.js 20
FROM node:20-alpine

# Thu muc lam viec trong container
WORKDIR /app

# Copy file quan ly dependencies
COPY package*.json ./

# Cai dat cac thu vien
RUN npm ci --omit=dev

# Copy ma nguon va du lieu
COPY src ./src
COPY data ./data

# Cong Backend
EXPOSE 4000

# Khoi dong Backend
CMD ["npm", "start"]
