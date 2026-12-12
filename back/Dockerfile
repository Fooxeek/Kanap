# API de Kanap pour Coolify : build pack « Dockerfile », base directory /back, port 3000.
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
# tini : transmet le signal d'arrêt de Coolify à Node (en PID 1, Node l'ignore sinon)
RUN apk add --no-cache tini
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --chown=node:node . .
USER node
EXPOSE 3000
# Coolify affiche « unhealthy » si le serveur ne répond plus
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD wget -qO /dev/null http://127.0.0.1:3000/api/products/ || exit 1

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "server.js"]
