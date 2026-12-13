# Monitor Fronteras en Falla / Hurto (XM) — CELSIA & TULUÁ

- **GitHub Action** (cada hora): descarga el último `PubFC_Falla-Hurto<AAAA-MM-DD>.xlsx`
  del registro de XM (Res. CREG 038/2014) y lo guarda en `docs/data/latest.xlsx`.
  Es lo único que hace git: **descargar**. Sin Python, sin procesamiento.
- **Tablero** (`docs/index.html`): lee ese archivo, filtra **Agente Representante**
  = CELSIA o TULUÁ (CETSA), ordena por **Fecha Máxima de Normalización** y aplica el
  semáforo. Todo el procesamiento ocurre en el navegador. Se autoactualiza cada 10 min.

## Puesta en marcha (una vez)
1. Crea un repositorio y sube estos archivos.
2. **Settings → Pages →** Deploy from a branch → rama `main`, carpeta `/docs` → Save.
   URL en vivo: `https://<usuario>.github.io/<repo>/`
3. **Actions →** si pide habilitar workflows, acéptalo → **Descargar… → Run workflow**
   (primera corrida manual para verificar la descarga). Luego corre solo cada hora.

El tablero lee `data/latest.xlsx` de forma relativa (funciona en Pages sin configurar
nada). Si lo abres fuera de Pages, usa el botón **⚙ Fuente** para pegar la URL raw:
`https://raw.githubusercontent.com/<usuario>/<repo>/main/docs/data/latest.xlsx`

## Semáforo (Fecha Máxima de Normalización vs. hoy, zona America/Bogota)
Vencido (rojo oscuro) · Vence hoy (rojo) · Vence mañana (rojo claro) · ≤3 días (amarillo) · >3 días (normal)

## Si la descarga falla en GitHub
El endpoint de XM es público pero corre desde una IP de GitHub (EE. UU.). Si XM
restringiera por IP/geografía, el paso *Descargar* fallará; en ese caso correr el
mismo `curl` desde un equipo dentro de la red de Celsia y subir el archivo al repo.
