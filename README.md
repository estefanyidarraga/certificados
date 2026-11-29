# Certificados para ADSO CodeFest 2026
## Descripción del proyecto 

Este proyecto ayuda a  generar de manera rápida certificados personalizados para los participantes del evento ADSO CodeFest 2026, además de facilitar su descarga, ademas los certificados cambian de color según el puesto obtenido o el rol de la persona, utilizando colores diferentes para los tres primeros lugares, mentores y jurados.

## Objetivo

Facilitar la creación de certificados y reducir el trabajo manual.

## Requisitos

* Tener Python instalado.
* Contar con los archivos del proyecto.

## ¿Cómo ejecutar el proyecto?

1. Descargar o clonar el repositorio.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Abrir una terminal dentro de la carpeta.
4. Ejecutar el siguiente comando:

```
python generar_certificados.py
```

Si `python` no funciona en tu computador, usa `py`.

Los certificados quedan en la carpeta `certificados`. Para imprimir uno o guardarlo en PDF, ábrelo y presiona **Ctrl + P**.

## Los tres archivos del proyecto

| Archivo | Descripción | 
|---|---|
| `participantes.csv` | Contiene los nombres, roles, equipos, respectivo proyecto y el puesto que ocupo el participante.| 
| `plantilla.html` | El diseño del certificado. Las palabras entre `{{ }}` se reemplazan por los datos de cada persona. | 
| `generar_certificados.py` | Contiene el código encargado de generar los certificados.| 

## Lo que vas a aprender con este script

| Concepto | Dónde está en el código | Qué hace |
|---|---|---|
| **Variable** | `PLANTILLA = Path("plantilla.html")` | Guarda un dato para usarlo después |
| **Lista** | `MESES = ["enero", "febrero", ...]` | Guarda varios valores en orden |
| **Diccionario** | `persona["nombre"]` | Cada fila del CSV es un diccionario: columna → valor |
| **Función** | `def llenar_plantilla(plantilla, persona):` | Un bloque de código con nombre, que se puede usar muchas veces |
| **Ciclo `for`** | `for persona in participantes:` | Repite lo mismo con cada persona de la lista |
| **Reemplazar texto** | `texto.replace("{{nombre}}", valor)` | Cambia una parte de un texto por otra |
| **Módulos** | `import csv`, `import webbrowser` | Herramientas que ya trae Python: leer el CSV y abrir el navegador |
| **f-string** | `f"Generé {len(participantes)} certificados"` | Arma un texto con valores adentro |

## Cómo está organizado el código

1. **Configuración** (arriba): de dónde se leen los datos y la plantilla, y dónde se guardan los certificados.
2. **`fecha_bonita()`**: escribe la fecha de hoy en español.
3. **`nombre_de_archivo()`**: convierte el nombre de la persona en un nombre de archivo.
4. **`llenar_plantilla()`**: reemplaza cada `{{campo}}` por el dato de la persona, asi como el color que le corresponde.
5. **`generar()`**: lee el CSV, crea un certificado por persona y la página índice, y mide cuánto se demoró.
6. **`if __name__ == "__main__":`**: lo que se ejecuta cuando corres `python generar_certificados.py`.

## Captura de los certificados
![primerlugar](<Captura de pantalla 2026-11-29 182957.png>)
![segundolugar](<Captura de pantalla 2026-11-29 183021.png>)
![tercerlugar](<Captura de pantalla 2026-11-29 183040.png>)
![jurado](<Captura de pantalla 2026-11-29 183059.png>)

## Integrantes del equipo
* Estefany Idárraga Pérez
* Julio César Sotelo Lugo