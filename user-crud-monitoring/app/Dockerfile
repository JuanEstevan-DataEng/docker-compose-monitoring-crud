# Ponemos la imagen extraida desde docker Hub
FROM python:3.12.3-slim

# El nombre del directorio de trabajo
WORKDIR /app

# Como añadi el archivo de requirements.txt debo copiarlo para despues correrlo
COPY requirements.txt .

# Instalamos las dependencias
RUN pip install --no-cache-dir -r requirements.txt

# Copiamos el resto de la aplicacion
COPY . .

# Expone el puerto 8000 donde correra la aplicacion 
EXPOSE 8000

# Los argumentos que irian en el docker run se añaden despues del ENTRYPOINT
ENTRYPOINT [ "uvicorn" ]

# Los argumentos necesarios para que corra la app
CMD [ "main:app", "--host", "0.0.0.0", "--port", "8000" ]

# 