# Docuverter

![Versión](https://img.shields.io/badge/version-v1.0-blue.svg)
![Plataforma](https://img.shields.io/badge/platform-Windows-0078D6.svg)
![Licencia](https://img.shields.io/badge/license-MIT-green.svg)

**Docuverter** es una herramienta de línea de comandos (CLI) simple y potente para convertir documentos de Word (`.docx`) a formato PDF con alta fidelidad. Ha sido empaquetada como un ejecutable portable y autónomo, por lo que no requiere ninguna instalación de Python, Pandoc u otras dependencias en la máquina del usuario.

 
*(Sugerencia: Puedes hacer una captura de pantalla de tu app funcionando y reemplazar el enlace de arriba para mostrarla aquí)*

---

## ➤ Características Principales

*   **Interfaz Sencilla:** Una CLI interactiva que te guía en cada paso del proceso.
*   **Conversión de Alta Calidad:** Utiliza el motor de Pandoc para asegurar que el formato, las imágenes y los estilos de tu documento Word se preserven en el PDF final.
*   **Totalmente Portable:** Descarga, descomprime y ejecuta. No necesitas instalar nada más. Todas las dependencias complejas (Pandoc, GTK, etc.) están incluidas en el paquete.
*   **Sin Complicaciones:** Diseñado para ser una solución rápida y eficiente para una tarea común.

## ➤ Descarga e Instalación

No hay un proceso de instalación. Para empezar a usar Docuverter, sigue estos pasos:

1.  **Ve a la sección de [Releases](https://github.com/UNKchr/docuverter/releases)** de este repositorio.
2.  Descarga el archivo `.zip` de la última versión disponible (ej. `docuverter-v1.0-windows.zip`).
3.  Descomprime el archivo en la ubicación que prefieras.

¡Y eso es todo! La carpeta descomprimida contiene todo lo necesario para ejecutar la aplicación.

## ➤ ¿Cómo se Usa?

1.  Abre una terminal (como **Command Prompt**, **PowerShell** o **Windows Terminal**).
2.  Navega hasta la carpeta que acabas de descomprimir usando el comando `cd`.
    ```bash
    # Ejemplo:
    cd C:\Users\tu-usuario\carpeta\converter
    ```
3.  Ejecuta la aplicación:
    ```bash
    .\converter.exe
    ```
4.  La aplicación te pedirá que introduzcas la ruta del archivo Word que quieres convertir y la ruta donde quieres guardar el PDF resultante. ¡Sigue las instrucciones en pantalla y listo!

## ➤ Pila Tecnológica

Este proyecto fue posible gracias a la combinación de varias herramientas y librerías de código abierto:

*   **Lenguaje:** [Python](https://www.python.org/)
*   **Interfaz CLI:** [Rich](https://github.com/Textualize/rich)
*   **Motor de Conversión:** [Pandoc](https://pandoc.org/)
*   **Motor de PDF:** [WeasyPrint](https://weasyprint.org/)
*   **Empaquetador:** [PyInstaller](https://pyinstaller.org/)

## ➤ Licencia

Este proyecto está distribuido bajo la Licencia MIT. Consulta el archivo `LICENSE` para más detalles.
