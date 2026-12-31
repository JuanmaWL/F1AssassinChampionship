<div align="center">

# 🏎️ F1 Assassin Championship

**Nuestro campeonato entre amigos, con telemetría, logros y mucho pique.**

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Gemini](https://img.shields.io/badge/AI-Gemini-orange?style=for-the-badge&logo=google)

### [▶ Ver la web](https://f1-assassin-championship.vercel.app/)
<img width="100%" alt="Portada de F1 Assassin Championship" src="https://github.com/user-attachments/assets/ae01df2b-1833-4729-b883-cf321f027682" />

</div>

> Proyecto fan, hecho por diversión. Sin relación con la Fórmula 1 ni con sus propietarios.

## 🏁 Qué encontrarás

| Sección | Qué hace |
| --- | --- |
| 📊 **Clasificación** | Pilotos y constructores, podio, evolución de puntos, vueltas rápidas y duelos de equipo |
| 🌍 **Calendario** | Vuelta al mundo sobre un globo interactivo, con longitud, vueltas y zonas DRS de cada circuito |
| ⚔️ **Cara a cara** | Comparativa entre pilotos: ritmo, constancia, experiencia y capacidad de evitar abandonos |
| 🎡 **La ruleta** | Sorteo de los Grandes Premios de la temporada |
| 🛠️ **Admin** | Edición de pilotos, equipos, circuitos y resultados, con lectura de resultados desde una captura mediante Gemini |

## 🏆 Logros

Una treintena de logros calculados a partir de los resultados. Algunos:

| | Logro | Para quién |
| --- | --- | --- |
| 🥇 | **El Dominador** | El que más victorias acumula |
| ⚡ | **El Remontador** | La mayor remontada en una carrera |
| 🐢 | **El Tardío** | El que más veces ha quedado último |
| 🚜 | **El Tractor** | Tres abandonos o más |
| 🤏 | **Casi, casi** | Mucho Top 5 y ningún podio |

## 🧱 Stack

React 19 · TypeScript · Vite · Tailwind CSS · Firebase (Firestore) · Gemini API · Recharts · D3 · Motion

## Arranque en local

```bash
git clone https://github.com/JuanmaWL/F1AssassinChampionship.git
cd F1AssassinChampionship
npm install
npm run dev
```

La aplicación queda en `http://localhost:3000`.

Crea un archivo `.env` en la raíz:

| Variable | Para qué sirve |
| --- | --- |
| `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`, `VITE_FIREBASE_MEASUREMENT_ID` | Configuración de Firebase |
| `VITE_ADMIN_PASSWORD_HASH` | Hash SHA-256 de la contraseña del panel |
| `GEMINI_API_KEY` | Lectura de resultados desde imagen. Hoy se incluye en el código del navegador: no la definas en un despliegue público |
