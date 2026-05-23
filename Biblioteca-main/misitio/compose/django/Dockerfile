# Usar la versión de Python de entorno virtual
FROM python:3.7-slim

# Configurar variables de entorno para Python
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Establecer el directorio de trabajo dentro del contenedor
WORKDIR /app

# Instalar dependencias del sistema necesarias y Supervisor
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    default-libmysqlclient-dev \
    gcc \
    supervisor \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Instalar dependencias de Python
COPY ./requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r /app/requirements.txt

# Copiar el resto del código del proyecto al contenedor
COPY . /app/

# Copiar el archivo de Supervisor a la ruta de configuración del sistema
COPY ./deploy/supervisord.conf /etc/supervisor/conf.d/supervisord.conf

# 8. Exponer el puerto interno para Gunicorn
EXPOSE 8000

# 9. Arrancar Supervisor en primer plano
CMD ["supervisord", "-n", "-c", "/etc/supervisor/conf.d/supervisord.conf"]
