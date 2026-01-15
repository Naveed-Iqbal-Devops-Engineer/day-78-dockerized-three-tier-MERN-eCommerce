FROM node:18-alpine
WORKDIR /app

# Docker context root hone ki wajah se ye seedha root se file uthaye ga
COPY package.json ./
COPY package-lock.json ./

RUN npm install

# Ab sara code copy karein
COPY . .

EXPOSE 5000
CMD ["node", "backend/server.js"]
