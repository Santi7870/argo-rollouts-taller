FROM nginx:alpine
ARG VERSION=1.0
ARG COLOR="#1756A9"
COPY index.html /tmp/index.html
RUN sed -e "s|APP_VERSION|${VERSION}|g" -e "s|APP_COLOR|${COLOR}|g" /tmp/index.html > /usr/share/nginx/html/index.html
EXPOSE 80
