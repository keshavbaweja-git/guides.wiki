### Dockerfile
```
FROM node:10.16-alpine

RUN mkdir -p /home/node/app && chown -R node:node /home/node/app

WORKDIR /home/node/app
COPY node_modules ./node_modules
COPY src ./src
RUN chown -R node:node /home/node/app

USER node
CMD [ "node", "src/app.js" ]
```