# Configuración del entorno backend con Node.js/npm y construcción del primer servidor con Express.js que responde peticiones HTTP.

API REST desarrollada con Node.js y Express para gestionar información de estudiantes, incluyendo nombre, correo electrónico y nota.

---

## Tecnologías utilizadas

- Node.js
- Express
- dotenv

---

## Requisitos previos

- Node.js instalado (v18 o superior)
- npm

---

## Instalación y ejecución

1. Clona el repositorio:
```bash
   git clone <url-del-repositorio>
```

2. Entra a la carpeta del proyecto:
```bash
   cd nombre-de-la-carpeta
```

3. Instala las dependencias:
```bash
   npm install
```

4. Crea un archivo `.env` en la raíz del proyecto:
PORT=3000

5. Inicia el servidor:
```bash
   node index.js
```

6. El servidor estará disponible en:
http://localhost:3000

## Endpoints disponibles

| Método | Ruta | Descripción | Código de éxito |
|--------|------|-------------|-----------------|
| GET | `/estudiantes` | Obtiene la lista de todos los estudiantes | 200 |
| GET | `/estudiantes/:id` | Obtiene un estudiante por su ID | 200 |
| POST | `/estudiantes` | Registra un nuevo estudiante | 201 |
| PUT | `/estudiantes/:id` | Actualiza parcialmente un estudiante | 200 |
| DELETE | `/estudiantes/:id` | Elimina un estudiante por su ID | 200 |

---

## Ejemplos de uso

### GET /estudiantes
```http
GET http://localhost:3000/estudiantes
```

### GET /estudiantes/:id
```http
GET http://localhost:3000/estudiantes/1
```

### POST /estudiantes
```http
POST http://localhost:3000/estudiantes
Content-Type: application/json

{
  "nombre": "Ana Pérez",
  "correo": "ana.perez@email.com",
  "nota": 8.0
}
```

### PUT /estudiantes/:id
```http
PUT http://localhost:3000/estudiantes/1
Content-Type: application/json

{
  "nota": 9.5
}
```

### DELETE /estudiantes/:id
```http
DELETE http://localhost:3000/estudiantes/5
```

---

## Códigos de respuesta

| Código | Significado |
|--------|-------------|
| 200 | Solicitud exitosa |
| 201 | Recurso creado exitosamente |
| 400 | Datos inválidos o incompletos |
| 404 | Estudiante no encontrado |
| 409 | Conflicto (correo ya registrado) |

---

## Estructura del proyecto

├── index.js        # Servidor principal y endpoints

├── .env            # Variables de entorno (no incluir en git)

├── .gitignore      # Archivos ignorados por git

├── package.json    # Dependencias y configuración

└── README.md       # Documentación del proyecto

---

## Notas

- Los datos se almacenan en memoria, por lo que se reinician al detener el servidor.
- La nota debe ser un valor numérico entre **0 y 10**.
- El correo electrónico debe ser único por estudiante.

## Presentado por: Saraí Castaneda
