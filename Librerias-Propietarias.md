
# Librerías Propietarias (Personalizadas)

Las librerías propietarias o personalizadas son librerías desarrolladas por el propio programador o equipo de desarrollo para satisfacer necesidades específicas que no están cubiertas por las librerías estándar o de terceros. En el contexto de C++, PlatformIO y Arduino, crear librerías propietarias permite organizar el código de manera modular, reutilizar funcionalidades y mejorar el mantenimiento y escalabilidad de los proyectos.

---

## 3.1. Introducción a las Librerías Propietarias

### 3.1.1. Ventajas de Crear Librerías Propias

#### Reutilización y Organización del Código:
- **Modularidad:** Encapsular funcionalidades específicas en librerías facilita la comprensión y mantenimiento.
- **Reutilización:** Las librerías propietarias pueden ser usadas en múltiples proyectos, ahorrando tiempo y esfuerzo.
- **Mantenimiento Centralizado:** Actualizaciones en la librería se reflejan en todos los proyectos que la utilizan.

#### Encapsulación de Funcionalidades Específicas:
- **Abstracción:** Ocultan los detalles de implementación y proporcionan una interfaz sencilla.
- **Control de Calidad:** Tienes control total sobre la calidad y optimización de tu librería.
- **Personalización:** Adaptación de funcionalidades a requerimientos específicos que no cubren las librerías de terceros.

#### Mejora en el Mantenimiento y Escalabilidad de Proyectos:
- **Facilidad de Actualización:** Los cambios se hacen en un solo lugar y se propagan a todos los proyectos que usen la librería.
- **Escalabilidad:** Facilita ampliar las funcionalidades del proyecto.
- **Colaboración:** Los equipos pueden trabajar en partes separadas del proyecto sin interferir.

### 3.1.2. Consideraciones Previas
Antes de crear una librería propietaria, planifica y define claramente su propósito:

- **Definir el Alcance y Propósito:** Determina qué problema resuelve y qué funcionalidades ofrecerá la librería.
- **Planificación de la Estructura:** Define cómo los usuarios interactuarán con la librería (API) y cómo organizarás el código.
- **Documentación:** Planifica cómo documentar la librería para facilitar su uso y mantenimiento.

---

## 3.2. Estructura de una Librería en C++

### 3.2.1. Archivos de Cabecera (.h)
Los archivos .h contienen declaraciones de funciones, clases y estructuras. Incluyen guardas de inclusión para evitar problemas con inclusiones múltiples.

\`\`\`cpp
#ifndef MI_LIBRERIA_H
#define MI_LIBRERIA_H

// Declaraciones

#endif
\`\`\`

### 3.2.2. Archivos de Implementación (.cpp)
Los archivos .cpp contienen la implementación detallada de las funciones y métodos declarados en el archivo .h.

\`\`\`cpp
#include "MiLibreria.h"
#include <Arduino.h>

// Definiciones de funciones y métodos
\`\`\`

### 3.2.3. Organización en Directorios
Ubica la librería dentro de la carpeta `lib/` del proyecto:

\`\`\`bash
lib/MiLibreria/
  MiLibreria.h
  MiLibreria.cpp
  library.json (archivo de configuración opcional)
  src/ (para código adicional)
  examples/ (para ejemplos de uso)
\`\`\`

---

## 3.3. Creación y Uso de Funciones

### 3.3.1. Declaración y Definición
#### Sintaxis de Declaración en el Archivo .h:
Se declaran los prototipos de las funciones.

\`\`\`cpp
// MiLibreria.h
#ifndef MI_LIBRERIA_H
#define MI_LIBRERIA_H

void miFuncion(int parametro);

#endif
\`\`\`

#### Definición Detallada en el Archivo .cpp:
Se implementa la lógica de las funciones.

\`\`\`cpp
// MiLibreria.cpp
#include "MiLibreria.h"
#include <Arduino.h>

void miFuncion(int parametro) {
    // Implementación de la función
    Serial.println(parametro);
}
\`\`\`

### 3.3.2. Parámetros y Retorno
#### Paso de Parámetros por Valor y por Referencia:
- **Por Valor:** Se pasa una copia del valor, modificaciones dentro de la función no afectan al original.

\`\`\`cpp
void incrementar(int numero) {
    numero++;
}
\`\`\`

- **Por Referencia:** Se pasa la dirección de la variable, permitiendo modificar el valor original.

\`\`\`cpp
void incrementar(int &numero) {
    numero++;
}
\`\`\`

### 3.3.3. Ejemplos Prácticos
#### Creación de Funciones Utilitarias:
- **Función para Convertir Temperaturas:**

\`\`\`cpp
// En MiLibreria.h
float celsiusAFahrenheit(float celsius);
\`\`\`

\`\`\`cpp
// En MiLibreria.cpp
float celsiusAFahrenheit(float celsius) {
    return (celsius * 9.0 / 5.0) + 32.0;
}
\`\`\`

---

## 3.4. Creación y Uso de Clases

### 3.4.1. Declaración de Clases en el Archivo .h
Se definen atributos y métodos.

\`\`\`cpp
// MiClase.h
#ifndef MI_CLASE_H
#define MI_CLASE_H

class MiClase {
public:
    MiClase(int valorInicial);
    void setValor(int nuevoValor);
    int getValor();
private:
    int valor;
};

#endif
\`\`\`

---

## Conclusión

Crear librerías propietarias en C++ para PlatformIO y Arduino es una práctica que aporta organización, reutilización y eficiencia en el desarrollo de proyectos embebidos. Al encapsular funcionalidades específicas, se facilita el mantenimiento y la escalabilidad, permitiendo centrarse en los aspectos innovadores de los proyectos.

---

Recursos Adicionales:
- Guía para Crear Librerías en Arduino: https://www.arduino.cc/en/Hacking/LibraryTutorial
- Documentación de PlatformIO sobre Librerías: https://docs.platformio.org/en/latest/librarymanager/index.html
