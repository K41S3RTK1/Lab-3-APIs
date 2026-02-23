# Laboratorio 3 - APIs (UVG)

Implementación del **Laboratorio 3** usando **The Dog API** (API REST) con:
- investigación de API
- colecciones de Postman
- ambiente de Postman
- comandos HTTPie
- reporte en Markdown

## API elegida
**The Dog API**  
Base URL: `https://api.thedogapi.com/v1`

## Estructura del repositorio sugerida
```text
.
├── README.md
├── API_ONBOARDING_REPORT.md
├── httpie-commands.md
└── postman
    ├── TheDogAPI-Lab3.postman_environment.json
    ├── HappyPath.postman_collection.json
    ├── Errores.postman_collection.json
    └── SolicitudReal.postman_collection.json
```

## Qué debes hacer para completarlo
1. Crear una cuenta gratis en The Dog API y obtener tu API key.
2. Importar en Postman:
   - `postman/TheDogAPI-Lab3.postman_environment.json`
   - las 3 colecciones
3. Editar la variable `apikey` del environment.
4. Ejecutar las colecciones y guardar evidencia (capturas / respuestas).
5. Completar los campos marcados como `TODO` en `API_ONBOARDING_REPORT.md`.
6. Ejecutar los comandos de `httpie-commands.md` y guardar salidas relevantes.
7. Hacer commit y push al repositorio.

## Instalación de HTTPie (macOS)
```bash
brew install httpie
```

## Importar en Postman
- Postman → Import → selecciona los 4 archivos JSON de `postman/`
- Activa el environment **TheDogAPI - Lab3**
- Reemplaza `REEMPLAZA_CON_TU_API_KEY` por tu key real

## Git (flujo sugerido)
```bash
git clone <URL_DE_TU_REPO>
cd <NOMBRE_REPO>

# copia estos archivos al repo
git add .
git commit -m "feat: add lab 3 api onboarding report, postman collections and httpie commands"
git push origin main
```

## Nota importante
El request de error **403** usa un endpoint marcado como **Admin only**.  
Si te devuelve `404` por `accountId` inválido, reemplaza `{{accountId}}` por uno válido si lo tienes y vuelve a intentar para documentar el `403`.
