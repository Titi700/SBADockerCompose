FROM node:20-alpine AS builder
RUN apk add git
WORKDIR /sbapp
RUN git clone -b develop --single-branch "https://github.com/mmenapace/SomeBankingApp.git" /sbapp/temp
RUN mkdir /sbapp/SomeBankingApp && mv /sbapp/temp/frontend /sbapp/SomeBankingApp/frontend
RUN rm -rf /sbapp/temp
WORKDIR /sbapp/SomeBankingApp/frontend

RUN npm install --legacy-peer-deps
RUN npm run build -- --configuration production

FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY --from=builder /sbapp/SomeBankingApp/frontend/dist/*/browser/ /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx","-g","daemon off;"]