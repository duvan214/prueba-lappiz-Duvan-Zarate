# Prueba Técnica: Ingeniero de Soporte N3 - Diagnóstico de Microservicios 
# Resolucion Duvan Zarate

## Escenario
Se ha reportado una caída crítica en el portal de clientes. El equipo de Nivel 2 escaló el caso indicando que, tras el último despliegue, el servicio no responde correctamente. Tu misión es estabilizar el entorno, identificar las fallas y asegurar la comunicación entre los componentes.

## Arquitectura del Entorno
El sistema consta de tres capas corriendo en contenedores Docker:
1. **nginx-proxy**: Balanceador de carga y punto de entrada (Puerto 8080).
2. **api-service**: Lógica de negocio (Node.js).
3. **database**: Motor de base de datos (PostgreSQL).

## Diagnostico

Al iniciar el docker-compose up -d la consola informa que la memoria es insuficiente, ya que el mínimo para correr un contenedor es 6MB y en el archivo yml estaba configurada en 5MB. Así que desde el primer arranque ya encontramos el primer error. Se aumenta la memoria a 128MB, que es lo mínimo recomendable para ejecutar Node.js.

Original:  memory: 5M
Cambio : memory: 128M

Solucionado esto, se corre nuevamente el entorno y esta vez arranca exitosamente. Al entrar al localhost lo primero que aparece es un error 502 Bad Gateway, que normalmente indica un problema de comunicación entre servicios. Revisando los puertos en el yml y en el nginx.conf, se encuentra que nginx estaba intentando comunicarse con la API por el puerto 8080, pero en el yml el target de salida estaba configurado en el 4500.

Original: server api-service:8080;
Cambio: server api-service:4500;

Corregido esto, el 502 desaparece pero ahora aparece el mensaje de "Bd No conectada". Revisando el yml se encuentra que el DB_HOST apuntaba a localhost en lugar de al servicio de base de datos definido en compose, que es database.

Original:  DB_HOST: 'localhost'
Cambio: DB_HOST: 'database'

Aun así seguía apareciendo el error de base de datos. Analizando el comportamiento del entorno se identifica que aunque los servicios inician secuencialmente, la API cargaba antes de que PostgreSQL estuviera completamente operativo. Para solucionar esto se agrega la directiva depends_on, que impide que la API inicie hasta que el servicio de base de datos esté funcionando.

Original: sin dependicia
Cambio: depends_on:
            - database


Con esto llegamos al mensaje de Ingeniero de Soporte a Solucionado el incidente, lo cual me alegro mucho.

Pero continuando con el debido proceso hacemos unas mejoras al yml, la primera es eliminar la versión de docker ya que hoy dia esta ya no es necesaria ademas que la version 1 es vieja.
Como punto plus se implementó el healthcheck, siguiendo la buena práctica recomendada en la prueba. Esto garantiza que la API no intente conectarse a PostgreSQL hasta que este esté completamente listo, configurando una verificación cada 10 segundos, con timeout de 5 segundos y máximo 5 reintentos.

database:
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U admin -d main_db"]
    interval: 10s
    timeout: 5s
    retries: 5

api-service:
  depends_on:
    database:
      condition: service_healthy

## Conclusión
En conclusion esta prueba es muy interesante debido a que no se contaba con solo un error que provocaba la caida de servicio, sino que despues del ultimo despliegue se omitieron algunas buenas practicas y no se hicieron las pruebas suficientes antes de mandar el entorno a producción, sin embargo al momento ya todo se resolvio y nuestrosa clientes pueden volver a consultar su pagina sin ningun problema.

Muchas gracias
