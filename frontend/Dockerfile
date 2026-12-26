FROM node:22.24.0-alpine

WORKDIR /app

COPY package.json package-lock.json* /app/
RUN npm ci --ignore-scripts

COPY . /app

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "5173"]
