FROM node:20-alpine

WORKDIR /usr/src/app

COPY --chown=node:node server.js .

EXPOSE 8080

USER node

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://127.0.0.1:8080 || exit 1

CMD ["node", "server.js"]