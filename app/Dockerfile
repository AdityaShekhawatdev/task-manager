FROM node:17-alpine AS runtime
WORKDIR /app

ENV NODE_ENV=production

COPY --chown=node:node package*.json ./
RUN npm ci --omit=dev && npm install mongoose@7.6.3 --no-save && npm cache clean --force

COPY --chown=node:node . .
USER node

EXPOSE 5000
CMD ["node", "server.js"]