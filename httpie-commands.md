# HTTPie Commands - Laboratorio 3 (The Dog API)

> Reemplaza `TU_API_KEY` por tu API key real antes de ejecutar.

## 0) Variables de shell (opcional)
```bash
export DOG_BASE="https://api.thedogapi.com/v1"
export DOG_KEY="TU_API_KEY"
```

## 1) Listar breeds (Happy Path)
```bash
http GET "$DOG_BASE/breeds" x-api-key:$DOG_KEY Accept:application/json limit==5 page==0 order==ASC
```

## 2) Breed por ID (Happy Path)
```bash
http GET "$DOG_BASE/breeds/1" x-api-key:$DOG_KEY Accept:application/json
```

## 3) Buscar breeds por query (Happy Path)
```bash
http GET "$DOG_BASE/breeds/search" x-api-key:$DOG_KEY Accept:application/json q==husky limit==5 page==0 order==ASC
```

## 4) Filtro avanzado en images/search (Happy Path)
```bash
http GET "$DOG_BASE/images/search" x-api-key:$DOG_KEY Accept:application/json limit==3 page==0 order==DESC has_breeds==true include_breeds==true breed_groups==Hound
```

## 5) Paginación page 0 (Happy Path)
```bash
http GET "$DOG_BASE/breeds" x-api-key:$DOG_KEY Accept:application/json limit==5 page==0 order==ASC
```

## 6) Paginación page 1 (Happy Path)
```bash
http GET "$DOG_BASE/breeds" x-api-key:$DOG_KEY Accept:application/json limit==5 page==1 order==ASC
```

## 7) Segundo recurso images/search (Happy Path)
```bash
http GET "$DOG_BASE/images/search" x-api-key:$DOG_KEY Accept:application/json limit==1 include_breeds==true
```

## 8) Error 404 intencional
```bash
http GET "$DOG_BASE/breeds/999999999999" x-api-key:$DOG_KEY Accept:application/json
```

## 9) Error 400 / 422 intencional (body inválido)
```bash
http POST "$DOG_BASE/votes" x-api-key:$DOG_KEY Content-Type:application/json Accept:application/json value:=99 sub_id=uvg-lab3-bad
```

## 10) Error 401 intencional (sin API key)
```bash
http POST "$DOG_BASE/favourites" Content-Type:application/json Accept:application/json image_id=abc123 sub_id=uvg-lab3-demo
```

## 11) Error 403 intencional (endpoint Admin only)
> Si obtienes 404, es porque `accountId` no es válido. Usa uno válido si lo conoces para documentar 403.
```bash
http GET "$DOG_BASE/accounts/REEMPLAZA_ACCOUNT_ID/overview" x-api-key:$DOG_KEY Accept:application/json
```

## 12) Solicitud real (crear voto)
### 12.1 Obtener una imagen real para votar
```bash
http GET "$DOG_BASE/images/search" x-api-key:$DOG_KEY Accept:application/json limit==1 has_breeds==true include_breeds==true
```

### 12.2 Crear voto real (reemplaza IMAGE_ID)
```bash
http POST "$DOG_BASE/votes" x-api-key:$DOG_KEY Content-Type:application/json Accept:application/json image_id=IMAGE_ID sub_id=uvg-lab3-demo value:=1
```

### 12.3 Verificar voto (reemplaza VOTE_ID)
```bash
http GET "$DOG_BASE/votes/VOTE_ID" Accept:application/json
```

## Tips para capturar evidencia
- Agrega `--print=HhBb` si quieres guardar headers + body
- Puedes usar `| tee salida.txt` para guardar salida en archivo

Ejemplo:
```bash
http --print=HhBb GET "$DOG_BASE/breeds" x-api-key:$DOG_KEY Accept:application/json limit==5 page==0 order==ASC | tee evidencia_breeds.txt
```
