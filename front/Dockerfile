# Front statique de Kanap pour Coolify : build pack « Dockerfile », base directory /front, port 80.
FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY css /usr/share/nginx/html/css
COPY html /usr/share/nginx/html/html
COPY images /usr/share/nginx/html/images
COPY js /usr/share/nginx/html/js
EXPOSE 80
# Coolify affiche « unhealthy » si le serveur ne répond plus
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD wget -qO /dev/null http://127.0.0.1/html/ || exit 1
