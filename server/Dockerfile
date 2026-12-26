FROM node:22-bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg fonts-noto-core fontconfig unzip && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY ai-video-server.zip .
RUN unzip -o ai-video-server.zip && npm install --omit=dev
CMD ["node", "server.js"]
