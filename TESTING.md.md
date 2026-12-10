# Estrategia de Calidad y Testing - InmoSmart Mobile (Sprint 2)

Este documento detalla la estrategia de pruebas aplicada al proyecto InmoSmart Mobile, incluyendo pruebas funcionales, pruebas de integración con el backend, validaciones de accesibilidad y el registro de los resultados obtenidos durante el Sprint 2.

El objetivo fue verificar el correcto funcionamiento de las funcionalidades principales de la aplicación, la comunicación con la API REST y la experiencia de uso desde dispositivos móviles.

## 1. Estrategia y capas de pruebas

Para verificar la calidad de la aplicación se realizaron distintos tipos de pruebas:

* **Pruebas de Integración y API (Postman)**: Validación de los endpoints del backend desarrollado con Django REST Framework. Se probaron funcionalidades de autenticación, gestión de turnos, favoritos, perfil de usuario y contacto.

* **Pruebas Funcionales Manuales** (APK): Ejecución de pruebas sobre la aplicación instalada en un dispositivo Android, verificando la navegación, los formularios, las acciones disponibles y las respuestas mostradas al usuario.

* **Pruebas de Accesibilidad**: Se utilizó la aplicación móvil Prueba de accesibilidad desde un teléfono Android para analizar distintas pantallas de InmoSmart Mobile e identificar posibles inconvenientes de accesibilidad.

* **Pruebas de Seguridad**: Verificación del funcionamiento de la autenticación mediante tokens JWT y del acceso a funcionalidades protegidas.

## 2. Entorno y herramientas de pruebas

Elemento | Herramienta o tecnología
-- | --
Aplicación cliente | InmoSmart Mobile (APK)
Sistema operativo | Android
Backend | Django REST Framework
Base de datos | MySQL
Pruebas de API | Postman
Pruebas funcionales | Aplicación instalada en dispositivo Android
Accesibilidad | Aplicación Prueba de accesibilidad
Autenticación | JWT

## 3. Planilla consolidada de casos de prueba

El diseño de los casos de prueba, sus precondiciones, datos de prueba, pasos de ejecución, resultados esperados y evidencias se encuentran centralizados en la siguiente planilla:

**[Acceso a la Planilla de Test Cases - InmoSmart Sprint 2](https://docs.google.com/spreadsheets/d/1rCJHZQB-g4zZsZ-U36eFaELe5WAfWA9jfZoXq8VyGXg/edit?usp=sharing)**


## 4. Resumen de casos ejecutados

Durante el Sprint 2 se registraron 11 casos de prueba correspondientes a diferentes funcionalidades de la aplicación.

Los resultados obtenidos fueron los siguientes:

| ID | Caso de prueba | Resultado |
| :--- | :--- | :---: |
| TC-INMO-01 | Baja lógica de usuario | PASS |
| TC-INMO-02 | Rechazo de inicio de sesión para usuario inactivo | PASS |
| TC-INMO-03 | Cancelación de baja de cuenta | PASS |
| TC-INMO-04 | Registro de nuevo usuario | PASS |
| TC-INMO-05 | Autenticación y generación de JWT | PASS |
| TC-INMO-06 | Creación de turno vinculado a propiedad y usuario | PASS |
| TC-INMO-07 | Alta de relación Propiedad-Favorito | PASS |
| TC-INMO-08 | Eliminación de relación Propiedad-Favorito | PASS |
| TC-INMO-09 | Eliminación o cancelación de turno por ID | PASS |
| TC-INMO-10 | Envío de formulario de contacto | PASS |
| TC-INMO-11 | Modificación de datos del perfil | PASS |

Resultado general: Los 11 casos de prueba originales fueron aprobados.

## 5. Pruebas de accesibilidad

Se realizaron pruebas de accesibilidad utilizando la aplicación Prueba de accesibilidad directamente desde un dispositivo móvil Android.

El objetivo fue analizar la interfaz de InmoSmart Mobile e identificar posibles inconvenientes que pudieran dificultar el uso de la aplicación.

Se revisaron las pantallas mediante las recomendaciones y observaciones proporcionadas por la herramienta, prestando atención a los siguientes aspectos:

* Tamaño y legibilidad de los textos.

* Contraste entre el texto y el fondo.

* Tamaño de los elementos interactivos.

* Identificación y descripción de los componentes visuales.

* Facilidad de interacción con los controles de la interfaz.

Se adjuntan 15 capturas de pantalla individuales generadas durante el análisis de accesibilidad de distintas pantallas de la aplicación. Estas evidencias contienen las observaciones y recomendaciones identificadas por la herramienta.

https://drive.google.com/drive/folders/1ZfDBS201In0ycQbLMuYlawzsjqviQqct?usp=sharing

Las observaciones obtenidas permitieron revisar la presentación y accesibilidad de los componentes de la aplicación.

## 6. Casos de prueba pendientes

Además de los casos aprobados, se incorporó un escenario que requiere una validación específica:

**TC-INMO-12: Prevención de turnos duplicados para un mismo usuario**

* **Descripción**: Verificar que un usuario no pueda registrar dos veces el mismo turno para una misma propiedad.

* **Precondiciones**: Usuario autenticado y con un turno previamente registrado para una propiedad.

* **Datos de prueba**: Mismo usuario, misma propiedad y misma fecha y hora del turno existente.

 **Pasos de ejecución:**
  1. Iniciar sesión en la aplicación.
  2. Ingresar al detalle de una propiedad.
  3. Seleccionar la misma fecha y hora de un turno previamente registrado.
  4. Intentar confirmar nuevamente el agendamiento.

* **Resultado esperado**: El sistema debe impedir la creación del turno duplicado y mostrar un mensaje informando que ya existe un turno registrado para esa propiedad en esa fecha y hora.

* **Estado**: NOT RUN (pendiente de ejecución).

Este escenario queda identificado para su validación y eventual corrección en una próxima iteración.

## 7. **Conclusión**

Durante el Sprint 2 se realizaron pruebas funcionales y de integración sobre las principales funcionalidades de InmoSmart Mobile, verificando la comunicación entre la aplicación Android y el backend Django mediante la API REST.

También se llevaron a cabo revisiones de accesibilidad utilizando una herramienta instalada directamente en un dispositivo móvil Android.

Los 11 casos de prueba originales fueron aprobados. Además, se identificó un escenario pendiente relacionado con la prevención de turnos duplicados para un mismo usuario, cuya ejecución y validación deberán realizarse en una próxima iteración.

Estas actividades permitieron comprobar el funcionamiento de las funcionalidades desarrolladas e identificar aspectos que requieren seguimiento para continuar mejorando la calidad de la aplicación.