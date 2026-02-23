# API Onboarding Report - Laboratorio 3

## 1. Selección de API
- **API elegida:** The Dog API
- **Tipo:** REST
- **Razón de selección:** Permite cubrir todos los requisitos del laboratorio con endpoints de lectura y escritura, autenticación por API key, búsqueda, paginación y múltiples recursos.

## 2. Información general de la API
- **Base URL:** `https://api.thedogapi.com/v1`
- **Autenticación:** Header `x-api-key`
- **Formato de respuesta:** JSON
- **Documentación oficial:** `https://docs.thedogapi.com/reference`

## 3. Recursos y endpoints identificados

### Recurso principal: Breeds
1. `GET /breeds`  
   Lista razas con paginación (`limit`, `page`) y orden (`order`)

2. `GET /breeds/{id}`  
   Obtiene detalle de una raza por ID

3. `GET /breeds/search?q=...`  
   Búsqueda por nombre parcial con parámetros como `q`, `limit`, `page`, `order`

### Recurso secundario: Images
4. `GET /images/search`  
   Búsqueda de imágenes con filtros (`limit`, `page`, `order`, `breed_groups`, `has_breeds`, `include_breeds`)

### Recurso para solicitud real (write)
5. `POST /votes`  
   Crea un voto real usando `image_id` y `value`

6. `GET /votes/{vote_id}`  
   Verifica el voto creado

## 4. Variables de entorno (Postman)
Variables mínimas pedidas por el laboratorio:
- `baseURL`
- `resource`
- `id`
- `query`
- `apikey`

Variables adicionales usadas para facilitar pruebas:
- `page`
- `limit`
- `order`
- `breed_group`
- `image_id`
- `vote_id`
- `sub_id`
- `accountId`

## 5. Happy Path (colección)
### Requests incluidos
- Listar recurso principal
- Obtener un item por ID
- Búsqueda por query
- Filtro avanzado
- Paginación (page 0 y page 1)
- Segundo recurso (`images/search`)

### Evidencia (TODO)
Pega aquí capturas o extractos de respuestas:
- **Listar breeds (200):**
```json
{
  "TODO": "Pega aquí una muestra real de respuesta"
}
```

- **Breed por ID (200):**
```json
{
  "TODO": "Pega aquí una muestra real de respuesta"
}
```

- **Búsqueda (200):**
```json
{
  "TODO": "Pega aquí una muestra real de respuesta"
}
```

- **Filtro avanzado images (200):**
```json
{
  "TODO": "Pega aquí una muestra real de respuesta"
}
```

- **Paginación page0 vs page1 (200):**
```json
{
  "TODO": "Describe diferencia entre resultados de page 0 y page 1"
}
```

## 6. Errores intencionales (colección)
### Casos incluidos
- **404**: `GET /breeds/999999999999`
- **400**: `POST /votes` con body inválido
- **401**: `POST /favourites` sin `x-api-key`
- **403**: endpoint admin (`GET /accounts/{accountId}/overview`) con cuenta normal

### Evidencia de errores (TODO)
- **400**
```json
{
  "TODO": "Pega respuesta real del error 400/422"
}
```

- **401**
```json
{
  "TODO": "Pega respuesta real del error 401"
}
```

- **403**
```json
{
  "TODO": "Pega respuesta real del error 403"
}
```

- **404**
```json
{
  "TODO": "Pega respuesta real del error 404"
}
```

## 7. Solicitud real (colección)
### Flujo
1. `GET /images/search` para obtener `image_id`
2. `POST /votes` para crear un voto real
3. `GET /votes/{vote_id}` para verificar la creación

### Evidencia (TODO)
- **Body enviado en POST /votes**
```json
{
  "image_id": "TODO",
  "sub_id": "uvg-lab3-demo",
  "value": 1
}
```

- **Respuesta del POST /votes**
```json
{
  "TODO": "Pega respuesta real con id del voto"
}
```

- **Verificación GET /votes/{vote_id}**
```json
{
  "TODO": "Pega respuesta real de verificación"
}
```

## 8. HTTPie
Los comandos equivalentes están en `httpie-commands.md`.  
Se incluyen más de 10 comandos cubriendo:
- headers
- auth correcta
- auth incorrecta / faltante
- happy path
- errores
- solicitud real

## 9. Conclusiones (redacción sugerida)
The Dog API cumple con un diseño REST claro y permite probar fácilmente operaciones de lectura, búsqueda, filtrado y paginación. El uso de `x-api-key` simplifica la autenticación en Postman y HTTPie. Los endpoints de `votes` y `favourites` son útiles para demostrar solicitudes reales y manejo de errores. La documentación oficial facilita el onboarding al describir parámetros, cuerpos y ejemplos de respuesta.
