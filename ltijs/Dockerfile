FROM node:20-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

# Environment variables with defaults
ENV PORT=4000
ENV NODE_ENV=production

EXPOSE 4000

CMD ["node", "index.js"]
