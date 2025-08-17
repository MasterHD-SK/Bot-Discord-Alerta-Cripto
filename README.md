 Bot de Alertas Cripto para Discord

Este proyecto es un **bot básico de alertas de criptomonedas** hecho en **Python** con la librería `discord.py`.  
El objetivo es que cualquiera pueda usarlo como base para crear su propio bot, modificarlo y aprender.

---

## Funcionalidades principales
- Consulta precios de criptomonedas desde CoinGecko.
- Envía alertas automáticas cuando hay variaciones fuertes en el precio.
- Guarda un historial en **SQLite** (`data.db`).
- Genera gráficos con **matplotlib**.
- Exporta datos a CSV para análisis posterior.
- Comandos personalizables para:
  - Definir canal de alertas.
  - Cambiar moneda a trackear.
  - Ajustar intervalos de chequeo.
  - Configurar umbrales de alerta.
  - Ver historial y registros.

---

##  Requisitos
- **Python 3.10 o superior**
- Librerías necesarias:
  ```bash
  pip install -r requirements.txt
  ```

Ejemplo de `requirements.txt`:
```
discord.py
aiohttp
matplotlib
pandas
```

---

##  Configuración
1. Clona este repositorio o descarga los archivos.
2. Crea un archivo `.env` en la raíz con tu **token de Discord**:
   ```
   DISCORD_TOKEN=tu_token_aqui
   ```
   >  Nunca publiques tu token.
3. (Opcional) Configura `config.json` si querés guardar la moneda, canal o umbrales por defecto.
4. Inicia el bot:
   ```bash
   python bot.py
   ```

---

## ▶️ Comandos principales
- `!setcanal #canal` → define el canal donde manda las alertas.
- `!setmoneda <id_coingecko>` → cambia la criptomoneda (ej: ripple, bitcoin, solana).
- `!setumbrales <normal_%> <alto_%>` → define umbrales de alerta.
- `!intervalo <min>` → cada cuánto revisar precios.
- `!start` / `!stop` → iniciar o detener alertas automáticas.
- `!precio` → precio actual + gráfico 24h.
- `!historial [días]` → gráfico con el historial guardado.
- `!registro` → exporta historial a CSV.

---

## 📂 Archivos principales
- `bot.py` → código principal del bot.
- `config.json` → configuración guardada.
- `data.db` → base de datos SQLite con el historial.
- `.env` → token de Discord (no se sube a GitHub).
- `.gitignore` → lista de archivos que no se deben subir.

---

## 📜 Licencia
Este proyecto se distribuye bajo la licencia MIT.  
Podés usarlo, modificarlo y compartirlo libremente.  

---

gracias atte MasterHD
