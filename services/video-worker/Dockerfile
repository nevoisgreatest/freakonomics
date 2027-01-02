FROM node:24-alpine

RUN apk add --no-cache ffmpeg

WORKDIR /app

COPY package.json ./
COPY index.js ./

CMD ["node", "index.js"]
