FROM nginx:latest

# Elimina la configuración por defecto
RUN rm /etc/nginx/conf.d/default.conf

# Copia el archivo nginx.conf que está en su misma carpeta
COPY nginx.conf /etc/nginx/conf.d/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
