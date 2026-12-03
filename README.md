# Unidad 2 Práctica 1: Agente de soporte al cliente

Agente de inteligencia artificial en Python que lee automáticamente las quejas o sugerencias registradas en un **Google Form** (almacenadas en **Google Sheets**), las analiza mediante la **API de Gemini** para clasificarlas y detectar su sentimiento, y actualiza la hoja de cálculo marcando cada registro como procesado.

## Flujo de funcionamiento

```text
Google Forms (entrada del usuario)
        │
        ▼
Script Python (agente_soporte.py) ──► Gemini AI (clasificación y sentimiento)
        │
        ▼
Google Sheets (actualiza columnas D, E y F)
```

## Estructura del proyecto

```text
.
├── agente_soporte.py             # Script principal del agente de soporte
├── client_secrets.example.json   # Plantilla de ejemplo para credenciales OAuth 2.0
├── requirements.txt              # Dependencias de Python
├── .gitignore                    # Exclusión de credenciales y archivos temporales
└── README.md                     # Documentación del proyecto
```

## Requisitos previos

- Python 3.9 o superior
- Cuenta de Google (para Google Forms, Google Sheets y Google Cloud Console)
- Clave de API de Gemini (obtenida en Google AI Studio)

## Instalación

1. Clona este repositorio y entra en la carpeta del proyecto:
   ```bash
   git clone https://github.com/ozzielcruz2004-ops/Unidad-2-Practica-1-Agente-de-soporte-al-cliente.git
   cd Unidad-2-Practica-1-Agente-de-soporte-al-cliente
   ```

2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```

## Configuración

### 1. Google Forms y Google Sheets
1. Crea un formulario llamado **`Formulario de Quejas y Sugerencias`** con las preguntas:
   - `Tu Nombre` (Respuesta corta, opcional)
   - `Describe tu queja, sugerencia o comentario` (Párrafo)
2. Vincula las respuestas a una hoja de cálculo llamada exactamente **`Respuestas de Quejas (Base de Datos)`**.
3. Agrega manualmente los encabezados en la fila 1 de las columnas D, E y F:
   - **D1:** `Clasificación IA`
   - **E1:** `Sentimiento IA`
   - **F1:** `Agente Ejecutado`

### 2. Credenciales OAuth 2.0 (`client_secrets.json`)
1. En [Google Cloud Console](https://console.cloud.google.com/), crea un proyecto (ej. `Agente de Soporte`) y habilita:
   - **Google Sheets API**
   - **Google Drive API**
2. Configura la pantalla de consentimiento OAuth como **External** y agrega tu correo en **Test users**.
3. Crea un **ID de cliente de OAuth 2.0** (*Aplicación de escritorio*), descarga el JSON, renómbralo a `client_secrets.json` y colócalo en la raíz del proyecto (puedes guiarte con `client_secrets.example.json`).

### 3. API Key de Gemini
Configura tu clave de [Google AI Studio](https://aistudio.google.com/app/api-keys) como variable de entorno antes de ejecutar el script:

- **PowerShell (Windows):**
  ```powershell
  $env:GEMINI_API_KEY="TU_API_KEY_REAL"
  ```
- **Bash (Linux/macOS):**
  ```bash
  export GEMINI_API_KEY="TU_API_KEY_REAL"
  ```

*(También puedes reemplazar el valor por defecto en `agente_soporte.py` solo para pruebas locales, evitando subirlo al repositorio).*

## Ejecución

```bash
python agente_soporte.py
```

- La primera vez se abrirá el navegador para autorizar el acceso OAuth 2.0 a Google Sheets y Drive.
- El agente ejecuta un ciclo inmediato al iniciar y luego revisa la hoja cada `INTERVALO_MINUTOS` (15 minutos por defecto).

## Casos de prueba verificados

| Cliente | Comentario | Clasificación IA | Sentimiento IA | Agente Ejecutado |
| :--- | :--- | :--- | :--- | :--- |
| Cliente de Prueba | Mi pedido llegó tarde y la caja estaba rota. Muy mal servicio. | Logística | Negativo | SI |
| Ana | No entiendo cómo funciona la nueva app, el botón de ayuda no sirve. | Soporte Técnico | Negativo | SI |
| Carlos | Me atendió un vendedor llamado Juan y fue increíble, ¡resolvió todo! 10/10. | Ventas | Positivo | SI |
| María | Mi paquete lleva 2 semanas sin llegar y nadie me da información. | Logística | Negativo | SI |

## Nota de seguridad

Los archivos `client_secrets.json`, `authorized_user.json` y `.env` están incluidos en `.gitignore` para evitar la exposición de credenciales privadas en el repositorio.
