FROM nginx:1.21
RUN rm /etc/nginx/conf.d/default.conf
COPY ./apps.conf /etc/nginx/conf.d/
EXPOSE 3000 4000 50000