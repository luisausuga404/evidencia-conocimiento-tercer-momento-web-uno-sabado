# 📄 Taller de Asincronismo en JavaScript - Luisa Fernanda Usuga 
Pregunta 1: El Call Stack
1.1. ¿Qué es el Call Stack en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
1.2. ¿Qué significa el famoso error Maximum call stack size exceeded y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**Desarrollo**

## 1. Call Stack 

**Call Stack:**
1.1. ¿Qué es el Call Stack en JavaScript?
Call Stack (Pila de Llamadas) es una estructura de datos que registra las llamadas a funciones en ejecución. Funciona como una pila (LIFO - Last In, First Out) donde cada vez que se llama a una función, se añade a la pila, y cuando termina su ejecución, se elimina de la pila.
**Analogía del mundo real:** Imagina una pila de platos en un restaurante:
Cuando un cocinero prepara un plato (llama una función), lo coloca en la parte superior de la pila
Para servir el último plato preparado, debe tomar el de arriba primero

1.2. Error **"Maximum call stack size exceeded"**
Este error ocurre cuando el call stack excede su tamaño máximo, generalmente por recursión infinita o recursión muy profunda.
**ejemplo:** function contarHastaInfinito(numero) {
    console.log(numero);
    contarHastaInfinito(numero + 1); // Nunca termina
}

contarHastaInfinito(1);





### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**Desarrollo**

**2.1**
 **¿Qué es un callback?**
Un callback es una función que se pasa como argumento a otra función y que se ejecuta después de que se complete alguna operación, generalmente asíncrona.
**Uso principal:** Manejar operaciones asíncronas como:
*Peticiones HTTP   *Lectura/escritura de archivos  *Temporizadores (setTimeout, setInterval)

**2.2.** Callback Hell (Pyramid of Doom)
**Ejemplo de Callback Hell:**
function procesoCompleto() {
    leerArchivo('archivo1.txt', function(err, data1) {
        if (err) {
            console.error('Error leyendo archivo 1:', err);
            return;
        }
        
        procesarData(data1, function(err, resultado1) {
            if (err) {
                console.error('Error procesando data 1:', err);
                return;
            }
            
            escribirArchivo('resultado1.txt', resultado1, function(err) {
                if (err) {
                    console.error('Error escribiendo archivo:', err);
                    return;
                }
                
                leerArchivo('archivo2.txt', function(err, data2) {
                    if (err) {
                        console.error('Error leyendo archivo 2:', err);
                        return;
                    }
                    // ... y sigue anidándose
                });
            });
        });
    });
}
**Problemas:**
*Legibilidad: Código difícil de leer y entender
*Mantenimiento: Complicado modificar o agregar funcionalidades
*Manejo de errores: Repetitivo y propenso a errores
*Depuración: Difícil rastrear errores en callbacks profundos




### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**Desarrollo**
* **3.1.** ¿Qué es una API?
Una API (Application Programming Interface) es como un menú de restaurante:

El menú te dice qué platos puedes pedir (funciones disponibles)

Te indica cómo pedirlos (parámetros requeridos)

Te muestra qué recibirás (respuesta esperada)

Pero no ves cómo se cocina la comida (implementación interna)

**3.2.** ¿Qué es una API REST?
REST (Representational State Transfer) es un estilo arquitectónico para APIs con estas características:

Stateless: Cada petición contiene toda la información necesaria

Client-Server: Separación clara entre cliente y servidor

Cacheable: Las respuestas pueden ser cacheadas

Interfaz uniforme: Métodos HTTP estándar (GET, POST, PUT, DELETE)

Sistema en capas: Arquitectura escalable

**3.3.** ¿Qué es un Endpoint?
Un endpoint es una URL específica que proporciona acceso a un recurso o funcionalidad particular de una API.

En https://rickandmortyapi.com/api/character/2:

Endpoint: /api/character/2

Información esperada: Los datos específicos del personaje con ID 2 (Morty Smith)

**3.4.** ¿Para qué sirve Postman o Thunder Client?
Son herramientas para probar, desarrollar y documentar APIs:

Enviar peticiones HTTP sin necesidad de escribir código frontend

Probar diferentes métodos (GET, POST, PUT, DELETE)

Configurar headers y parámetros fácilmente

Guardar y organizar peticiones frecuentes

Automatizar testing de APIs

Generar documentación automáticamente

**3.5.** Códigos de Estado HTTP
🔵 100-199 (Respuestas informativas):

Propósito: Indicar que la petición fue recibida y continúa procesándose

Ejemplo: 100 Continue - El servidor está listo para recibir el cuerpo de la petición

🟢 200-299 (Respuestas exitosas):

Propósito: Indicar que la petición fue recibida, entendida y aceptada correctamente

Ejemplo: 200 OK - La petición fue exitosa

🟡 300-399 (Redirecciones):

Propósito: Indicar que se necesita acción adicional para completar la petición

Ejemplo: 301 Moved Permanently - El recurso se movió permanentemente a otra URL

🔴 400-499 (Errores del cliente):

Propósito: Indicar que el cliente cometió un error en la petición

Ejemplo: 404 Not Found - El recurso solicitado no existe

🟣 500-599 (Errores del servidor):

Propósito: Indicar que el servidor falló al procesar una petición válida

Ejemplo: 500 Internal Server Error - Error genérico del servidor

## Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**DESAROLLO:**

**4.1.** ¿Qué es una Promesa?
Una Promise es un objeto que representa la eventual finalización (o falla) de una operación asíncrona y su resultado value.

Tres estados:

pending: Estado inicial, ni cumplida ni rechazada

fulfilled: La operación se completó exitosamente

rejected: La operación falló

**4.2.** ¿Cómo resuelven el Callback Hell?
Métodos clave:

.then(): Maneja el caso de éxito (fulfilled)

.catch(): Maneja el caso de error (rejected)

.finally(): Se ejecuta siempre, sin importar el resultado

**Ejemplo de solución:**
leerArchivo('archivo1.txt')
    .then(data1 => procesarData(data1))
    .then(resultado1 => escribirArchivo('resultado1.txt', resultado1))
    .then(() => leerArchivo('archivo2.txt'))
    .then(data2 => procesarData(data2))
    .catch(error => console.error('Error en el proceso:', error))
    .finally(() => console.log('Proceso completado'));







