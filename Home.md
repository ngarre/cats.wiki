# Bienvenido a la wiki de cats!

***

## **DOCUMENTACIÓN**
### URL Base
http://localhost:8080/

### Endpoints
1. Devolver todos los gatos

`GET /gatos`

Ejemplo de respuesta:

```
[
  {
    "id": 2,
    "nombre": "Azucar",
    "edad": 7,
    "raza": "Naranja",
    "propietario": "juanito",
    "id_propietario": 6
  },
  {
    "id": 3,
    "nombre": "Miyuki",
    "edad": 4,
    "raza": "persa",
    "propietario": "florecita",
    "id_propietario": 7
  }
]
```

2. Devolver un gato según el id 

`GET /gatos/:id`

Descripción: Devuelve un gato dado un id

Parámetros URL
| Parámetro | Tipo   | Requerido | Descripción    |
|-----------|--------|-----------|----------------|
| id        | entero | si        | Id del gato    |

Ejemplo de respuesta

```
{
  "id": 5,
  "nombre": "nube",
  "edad": 8,
  "raza": "naranja",
  "propietario": "gatuno",
  "id_propietario": 6
}
```

3. Hacer nuevo registro de gato

`POST /gatos`

Sin respuesta
```

```


4. Modificar los datos de un determinado gato dado su id

`PUT /gatos/:id`

Sin respuesta
```

```

5. Eliminar un gato dado su id

`DELETE /gatos/:id`

Parámetros URL
| Parámetro | Tipo   | Requerido | Descripción    |
|-----------|--------|-----------|----------------|
| id        | entero | si        | Id del gato    |

Sin respuesta
```

```

6. Devolver todos los propietarios

`GET /propietarios`

Ejemplo de respuesta:

```
[
  {
    "id": 8,
    "nickname": "lila",
    "nombre": "Lilina",
    "edad": 29,
    "nacionalidad": "mexico"
  },
  {
    "id": 9,
    "nickname": "tiem",
    "nombre": "timothy",
    "edad": 45,
    "nacionalidad": "colombia"
  },
  {
    "id": 10,
    "nickname": "salsa",
    "nombre": "sara",
    "edad": 36,
    "nacionalidad": "venezuela"
  },
]
```

7. Devolver un propietario dado su id

`GET /propietarios/:id`

Parámetros URL
| Parámetro | Tipo   | Requerido | Descripción    |
|-----------|--------|-----------|----------------|
| id        | entero | si        | Id del gato    |


Ejemplo de respuesta:

```
  {
    "id": 8,
    "nickname": "lila",
    "nombre": "Lilina",
    "edad": 29,
    "nacionalidad": "mexico"
  },
```

8. Recupera información de un usuario dado su nickname

`GET /propietarios/buscar/:nickname`
Parámetros URL
| Parámetro | Tipo   | Requerido | Descripción          |
|-----------|--------|-----------|----------------------|
| nickname  | texto  | si        | nickname del usuario |

Ejemplo de respuesta:

```
{
  "id": 12,
  "nickname": "yupi",
  "nombre": "juana",
  "edad": 16,
  "nacionalidad": "inglesa"
}
```

9. Registrar un nuevo propietario

`POST /propietarios`

Sin respuesta
```

```

10. Modificar un propietario dado su id

`PUT /propietarios/:id`

Parámetros URL
| Parámetro | Tipo   | Requerido | Descripción    |
|-----------|--------|-----------|----------------|
| id        | entero | si        | Id del gato    |

Sin respuesta
```

```

11. Eliminar un propietario dado su id

`PUT /propietarios/:id`

Parámetros URL
| Parámetro | Tipo   | Requerido | Descripción    |
|-----------|--------|-----------|----------------|
| id        | entero | si        | Id del gato    |

Sin respuesta
```

```

12. Ver los gatos de un propietario dado el id de un propietario

`GET /propietarios/:id/gatos`

Parámetros URL
| Parámetro | Tipo   | Requerido | Descripción           |
|-----------|--------|-----------|-----------------------|
| id        | entero | si        | Id del propietario    |

Ejemplo de respuesta

```
[
  {
    "id": 4,
    "nombre": "cremoso",
    "edad": 4,
    "raza": "blanca",
    "propietario": "lila",
    "id_propietario": 8
  },
  {
    "id": 5,
    "nombre": "pistacho",
    "edad": 5,
    "raza": "amarilla",
    "propietario": "lila",
    "id_propietario": 8
  },
  {
    "id": 8,
    "nombre": "bizcocho",
    "edad": 1,
    "raza": "peluche",
    "propietario": "lila",
    "id_propietario": 8
  }
]
```




