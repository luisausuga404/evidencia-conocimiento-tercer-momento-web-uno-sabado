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

