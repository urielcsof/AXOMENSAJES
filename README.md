# TTS Voice Studio — VocalSpark

Estudio de voz para marketing: convierte textos y copys en voz profesional, alegre, dinámica y efusiva con Gemini 3.8 Flash TTS.

Repositorio: https://github.com/urielcsof/AXOMENSAJES

## Qué hace

- **Texto a voz con Gemini TTS:** genera audio a partir de cualquier texto con el modelo `gemini-3.8-flash-tts`.
- **Un locutor:** voz configurable (por defecto, Kore) y estilo de locución personalizable. El estilo por defecto es voz femenina, alegre, muy dinámica y efusiva, con tono apasionado, fresco y persuasivo de marketing viral.
- **Diálogo con dos voces:** genera conversaciones con dos locutores: Presentadora (voz Kore, femenina) y Cliente (voz Puck, masculina), cada uno con su propio estilo.
- **Mejora de copys con IA:** reescribe textos de marketing con Gemini 3.8 Flash (`POST /api/marketing/enhance`):
  - **Añadir pausas:** inserta pausas expresivas y acotaciones de voz (`<breath>`, `<laugh>`, `<gasp>`) para que la locución suene natural.
  - **Gancho para TikTok / Reels:** reescribe el texto como un guion dinámico de 15 segundos.
  - **Aversión a la pérdida:** intensifica el dolor que el cliente evita al resolver su problema.
  - **Estilo AXOMANIA:** reescribe el copy con psicología del consumidor y cierra con el lema oficial: «¡No es para todos y es por eso que funciona!».
  - **Mejora de cadencia:** pule el ritmo oral del texto.
  - Voz femenina o masculina, a elegir.
- **Servidor propio:** Express con Vite integrado; sirve la app y la API desde el mismo proceso. Incluye verificación de salud en `GET /healthz`.

## Endpoints

| Método | Ruta | Qué hace |
| ------ | ---- | -------- |
| `POST` | `/api/tts` | Genera audio (un locutor o diálogo con dos voces) |
| `POST` | `/api/marketing/enhance` | Mejora un texto de marketing con IA |
| `GET` | `/healthz` | Verifica que el servidor responde |

## Stack

- React 19 + TypeScript
- Vite 8
- Tailwind CSS 4
- Express 4 (servidor y API)
- Google Gen AI SDK (`@google/genai`)
- tsx (ejecución de TypeScript en el servidor)

## Instalación y uso

Requisitos: Node.js 20 o superior y una clave de la API de Gemini.

```bash
git clone https://github.com/urielcsof/AXOMENSAJES.git
cd AXOMENSAJES
npm install
```

Crea un archivo `.env` a partir del ejemplo y agrega tu clave:

```bash
cp .env.example .env
# GEMINI_API_KEY=tu_clave
```

Para arrancar:

```bash
npm run dev
# o
npm start
```

El servidor queda disponible en `http://localhost:3000`.

Otros comandos:

```bash
npm run build    # compila la app para producción
npm run preview  # sirve la compilación local
npm run lint     # revisa tipos con TypeScript
```

## Estructura del proyecto

```text
AXOMENSAJES/
├── server.ts        # Servidor Express: endpoints de TTS y de mejora de copys
├── src/
│   ├── App.tsx      # Interfaz del estudio de voz
│   ├── main.tsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.ts
└── .env.example
```

## Autor

Uriel Chávez Sánchez — https://github.com/urielcsof
