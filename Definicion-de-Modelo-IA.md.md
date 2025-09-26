## Objetivos
Configurar el o los **modelos de IA que apoyarán la automatización del marcado**.  
Es posible utilizar una **API de Gemini** generada a través de *Google AI Studio* o un **modelo LLaMA** publicado en algún repositorio de *Hugging Face*.  
Para la ejecución local se emplean modelos en formato **`.gguf`**, lo que permite mayor compatibilidad y optimización en distintos entornos de despliegue.

## Definición

### Flujo de configuración de un modelo LLaMA desde Hugging Face

Para utilizar un modelo **LLaMA** alojado en *Hugging Face* es necesario completar el formulario de configuración:

1. **Hugging Face model name**  
   Ingresar el nombre exacto del modelo publicado en Hugging Face.  
   Ejemplo: `hugging-quants/Llama-3.2-1B-Instruct-Q4_K_M-GGUF`.

<img width="708" height="289" alt="Screenshot from 2025-09-26 11-38-13" src="https://github.com/user-attachments/assets/0ae18aed-79eb-4071-a9d3-463906fa021d" />


2. **Model file**  
   Especificar el archivo del modelo a descargar en formato **`.gguf`**.  
   Este archivo contiene los pesos del modelo optimizados.
   Ejemplo: llama-3.2-1b-instruct-q4_k_m.gguf

<img width="704" height="402" alt="Screenshot from 2025-09-26 11-45-53" src="https://github.com/user-attachments/assets/4b4f46b6-3dae-43e3-a66c-7efd6df1a206" />


3. **Hugging Face token**  
   Introducir el token personal generado en Hugging Face para poder acceder y descargar el modelo.  
   Este token se obtiene en la sección de *Settings > Access Tokens* del perfil de usuario en Hugging Face.

![image-hf1](https://github.com/user-attachments/assets/34e01450-7f44-4c90-b438-f98c01b3a5f6)


Una vez completados estos campos, el sistema podrá **descargar y preparar el modelo localmente**, permitiendo su uso en el flujo de automatización de marcado de documentos.

### Flujo de configuración de la API de Gemini

Para utilizar la **API de Gemini** es necesario:

1. **API KEY Gemini**  
   Ingresar la clave de API generada en **Google AI Studio**.  
   Esta clave permite autenticar las solicitudes y acceder a los modelos de Gemini disponibles en la nube.

<img width="210" height="539" alt="Screenshot from 2025-09-26 12-01-39" src="https://github.com/user-attachments/assets/60102580-dfb4-4200-b8ec-c5c2e23c1713" />

Con esta configuración, el sistema puede enviar solicitudes a la API de Gemini para realizar tareas de **automatización del marcado** sin necesidad de descargar un modelo local.