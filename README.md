# Biblioteca API REST

Este es un servidor REST simple construido con Node.js y Express para gestionar un catálogo de libros.

## Requisitos
- [Node.js](https://nodejs.org/) instalado.

## Instalación
1. Clona o descarga este repositorio.
2. Abre una terminal en la carpeta del proyecto.
3. Instala las dependencias:
   ```bash
   npm install
   ```

## Ejecución
Para iniciar el servidor en modo desarrollo (con recarga automática):
```bash
npm run dev
```
Para iniciar el servidor normalmente:
```bash
npm start
```
La API estará disponible en `http://localhost:3000`.

## Endpoints

### GET /libros
Obtiene la lista de todos los libros.

### POST /libros
Crea un nuevo libro.
Cuerpo (JSON):
```json
{
  "titulo": "Rayuela",
  "autor": "Julio Cortázar",
  "anio": 1963
}
```

### PUT /libros/:id
Actualiza un libro existente por su ID.

### DELETE /libros/:id
Elimina un libro por su ID.
