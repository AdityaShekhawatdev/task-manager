# Stage 1. builder stage
FROM node:17-alpine AS builder

WORKDIR /app

COPY package*.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build

# Stage 2. prod stage 

FROM nginx:1.27-alpine AS prod

RUN rm -rf /usr/share/nginx/html/*

COPY --from=builder /app/build /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD [ "nginx", "-g", "daemon off;" ]