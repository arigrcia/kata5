# Kata 5 – Servicio triangular con balanceo de carga

## Objetivo
A partir del servicio de Fibonacci del profesor, se crea un servicio nuevo que devuelve los números triangulares (0, 1, 3, 6, 10...) copiando su estructura y cambiando solo lo necesario. El servicio está hecho con Javalin y se registra en Consul al arrancar. Se ejecutan tres copias en distintos puertos, y Nginx actúa como balanceador de carga repartiendo las peticiones entre las copias que Consul tiene registradas como sanas. Un cliente hace peticiones continuas y muestra qué copia responde.

## Cómo compilar y ejecutar
Abrir el proyecto en IntelliJ IDEA y generar los `.jar` con Maven (`package`) en `fibonacci-service`, `triangular-service`, `fibonacci-client` y `triangular-client`. Abrir Docker Desktop y, desde la carpeta `load-balancer`, levantar Consul y Nginx:

```
docker compose up -d --wait
```

Después, arrancar cada copia en su propia terminal desde `load-balancer`:

```
java -jar ../triangular-service/target/triangular-service-1.0.jar t1 localhost 8084 http://localhost:8500
java -jar ../triangular-service/target/triangular-service-1.0.jar t2 localhost 8085 http://localhost:8500
java -jar ../triangular-service/target/triangular-service-1.0.jar t3 localhost 8086 http://localhost:8500
```

Las copias de Fibonacci se arrancan igual, con los ids `f1`, `f2`, `f3` y los puertos 8081, 8082 y 8083. También se puede usar `start.sh`, que levanta Docker y arranca las seis copias de una vez. Por último, en otra terminal, ejecutar el cliente:

```
java -jar ../triangular-client/target/triangular-client-1.0.jar
```

Para apagar: `Ctrl + C` en cada terminal y `docker compose down`.

## Dependencias y versiones de JDK
* JDK 26
* Maven
* Javalin 7.2.4
* Gson 2.14.0
* maven-shade-plugin 3.5.0 (para empaquetar el servicio con sus dependencias en un único `.jar`)
* Docker Desktop (para Consul 2.1.0 y Nginx)

## Estructura y clases principales
* `fibonacci-service` y `fibonacci-client`: código base del profesor, sin cambios.
* `triangular-service/.../Main`: lee los argumentos (id, host, puerto y dirección de Consul) y arranca el servicio.
* `triangular-service/.../Webservice`: define la ruta `/`, que calcula los primeros `n` números triangulares, y la ruta `/health`, que Consul usa para saber si la copia sigue viva. Al arrancar se registra en Consul como `triangular_service_v1` y añade la cabecera `X-Node` con su id en cada respuesta.
* `triangular-client/.../Main`: hace peticiones sin parar a Nginx (`/api/v1/triangular/?n=...`) y muestra qué copia ha respondido.
* `load-balancer/compose.yaml`: levanta Consul (puerto 8500) y Nginx (puerto 8080).
* `load-balancer/webservice.conf`: configuración de Nginx. El `upstream triangular_1` obtiene de Consul las copias de `triangular_service_v1`, y la `location /api/v1/triangular/` les manda esas peticiones.
* `load-balancer/start.sh`: script que levanta Docker y arranca las tres copias de cada servicio.
* `load-balancer/check`: URLs para consultar en Consul la salud de cada servicio.

Cálculo de los números triangulares:

```java
private int[] triangular(int n) {
    int[] result = new int[n];
    int sum = 0;
    for (int i = 0; i < n; i++) {
        result[i] = sum;
        sum += i + 1;
    }
    return result;
}
```

Cada número es el anterior más un valor que va creciendo (+1, +2, +3...). La complejidad es O(n) en tiempo y en espacio.

## Ejemplo de entrada y salida
Entrada: `http://localhost:8080/api/v1/triangular/?n=5`

Salida:

```
[0,1,3,6,10]
```

Salida del cliente:

```
Node: t1 | Body: [0,1,3,6,10,15]
Node: t2 | Body: [0,1,3]
Node: t3 | Body: [0,1,3,6,10,15,21,28]
...
```

## Repeticiones
La kata se ha repetido tres veces. La base del profesor está en `master` y cada repetición se hizo en su propia rama creada desde `master`, con los mismos tres commits: servicio, cliente y configuración del balanceador.

* `develop`: primera repetición.
* `develop-2`: segunda repetición.
* `develop-3`: tercera repetición, la grabada en el vídeo. Al probarla se detectó que el bucle seguía calculando Fibonacci, y se corrigió con un commit adicional.

La versión final está en `master`.

## Verificación
* Registro: al arrancar, cada copia muestra `Registered : t1 as host.docker.internal:8084`, y en Consul aparecen `fibonacci_service_v1` y `triangular_service_v1` con tres copias sanas cada uno.
* Entrada correcta: `/api/v1/triangular/?n=5` devuelve `[0,1,3,6,10]`.
* Reparto de carga: el cliente recibe respuestas de `t1`, `t2` y `t3` alternándose.
* Caída de copias: al detener `t2` y después `t3`, Consul las marca como no sanas y Nginx deja de mandarles peticiones. El cliente sigue funcionando, solo con `t1`.
* Recuperación: al volver a arrancar `t3`, se registra de nuevo en Consul y vuelve a recibir peticiones.
* Añadir un servicio nuevo no obliga a tocar el de Fibonacci: basta con registrarlo en Consul con otro nombre y añadir su `upstream` y su `location` en Nginx.

## Video
https://youtu.be/6lobACNOK4k