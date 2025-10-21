# Normalización de Base de Datos hasta 3NF

**Nombre del estudiante:** César González  
**Curso:** Bases de Datos  

---

## Objetivo

Aplicar los principios de normalización de bases de datos relacionales hasta la **Tercera Forma Normal (3NF)**, estructurando la información de manera que los datos sean consistentes, no redundantes y fáciles de mantener.

---

## Contexto inicial

La universidad guarda información en una sola tabla llamada `Registro_Cursos`, con la siguiente estructura:

| ID_Registro | Curso | Profesor | Email_Profesor | Estudiantes | Emails_Estudiantes | Créditos | Facultad |
|--------------|--------|-----------|----------------|--------------|--------------------|-----------|-----------|
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | Luis, María, Jorge | luis@uni.edu, maria@uni.edu, jorge@uni.edu | 4 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Pedro, Ana, Lucía | pedro@uni.edu, ana@uni.edu, lucia@uni.edu | 5 | Ingeniería |

---

## Análisis inicial (0NF)

### Problemas estructurales:

- Los campos `Estudiantes` y `Emails_Estudiantes` contienen múltiples valores en una sola celda, lo cual viola la atomicidad.  
- Hay redundancia: la Facultad “Ingeniería” puede repetirse en varios cursos.  
- No hay una clave primaria única que relacione correctamente estudiantes, profesores y cursos.  
- Existen dependencias mal definidas (por ejemplo, `Email_Profesor` depende del profesor, no directamente del curso).  

Por tanto, la tabla no cumple los principios de una base de datos bien estructurada.

---

## Primera Forma Normal (1NF)

### Reglas para cumplir 1NF
1. Todos los valores deben ser atómicos (una celda = un valor).  
2. No deben existir grupos repetitivos o listas.  
3. Cada fila debe ser única.

### Aplicación
Descomponemos los campos multivaluados (`Estudiantes`, `Emails_Estudiantes`) para que cada combinación de curso-estudiante ocupe una fila.

### Nueva estructura (1NF)

| ID_Registro | Curso | Profesor | Email_Profesor | Estudiante | Email_Estudiante | Créditos | Facultad |
|--------------|--------|-----------|----------------|-------------|------------------|-----------|-----------|
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | Luis  | luis@uni.edu  | 4 | Ingeniería |
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | María | maria@uni.edu | 4 | Ingeniería |
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | Jorge | jorge@uni.edu | 4 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Pedro | pedro@uni.edu | 5 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Ana   | ana@uni.edu   | 5 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Lucía | lucia@uni.edu | 5 | Ingeniería |

Ahora todos los campos contienen valores atómicos.

---

## Segunda Forma Normal (2NF)

### Reglas para cumplir 2NF
1. La tabla debe estar en 1NF.  
2. Todos los atributos no clave deben depender de toda la clave primaria, no solo de una parte (sin dependencias parciales).

### Aplicación
En esta tabla, la clave compuesta sería `(Curso, Estudiante)`.

Observamos que `Email_Profesor`, `Créditos` y `Facultad` dependen solo del curso, no del estudiante.  
Por lo tanto, separamos los datos en dos tablas.

### Tablas resultantes (2NF)

**Tabla: Curso**

| ID_Curso | Nombre_Curso     | Profesor     | Email_Profesor | Créditos | Facultad |
|-----------|------------------|---------------|----------------|-----------|-----------|
| 1 | Bases de Datos     | Ana Torres   | ana@uni.edu   | 4 | Ingeniería |
| 2 | Programación Web   | Carlos López | carlos@uni.edu | 5 | Ingeniería |

**Tabla: Inscripción**

| ID_Curso | Estudiante | Email_Estudiante |
|-----------|-------------|------------------|
| 1 | Luis  | luis@uni.edu  |
| 1 | María | maria@uni.edu |
| 1 | Jorge | jorge@uni.edu |
| 2 | Pedro | pedro@uni.edu |
| 2 | Ana   | ana@uni.edu   |
| 2 | Lucía | lucia@uni.edu |

Con esto, eliminamos las dependencias parciales.  
Cada atributo depende completamente de su clave primaria.

---

## Tercera Forma Normal (3NF)

### Reglas para cumplir 3NF
1. La tabla debe estar en 2NF.  
2. No debe haber dependencias transitivas, es decir, ningún atributo no clave debe depender de otro atributo no clave.

### Aplicación
En la tabla `Curso`, el campo `Facultad` depende del curso, pero también puede tener sus propios datos (nombre, ubicación, decano, etc.).  
También observamos que el `Profesor` y su correo pueden ser tratados como una entidad aparte.

### Tablas resultantes (3NF)

**Tabla: Facultad**

| ID_Facultad | Nombre_Facultad |
|--------------|-----------------|
| 1 | Ingeniería |

**Tabla: Profesor**

| ID_Profesor | Nombre_Profesor | Email_Profesor |
|--------------|------------------|----------------|
| 1 | Ana Torres   | ana@uni.edu   |
| 2 | Carlos López | carlos@uni.edu |

**Tabla: Curso**

| ID_Curso | Nombre_Curso | Créditos | ID_Profesor | ID_Facultad |
|-----------|----------------|-----------|--------------|--------------|
| 1 | Bases de Datos   | 4 | 1 | 1 |
| 2 | Programación Web | 5 | 2 | 1 |

**Tabla: Estudiante**

| ID_Estudiante | Nombre_Estudiante | Email_Estudiante |
|----------------|--------------------|------------------|
| 1 | Luis  | luis@uni.edu  |
| 2 | María | maria@uni.edu |
| 3 | Jorge | jorge@uni.edu |
| 4 | Pedro | pedro@uni.edu |
| 5 | Ana   | ana@uni.edu   |
| 6 | Lucía | lucia@uni.edu |

**Tabla: Inscripción**

| ID_Curso | ID_Estudiante |
|-----------|----------------|
| 1 | 1 |
| 1 | 2 |
| 1 | 3 |
| 2 | 4 |
| 2 | 5 |
| 2 | 6 |

Ahora:
- No hay redundancia.  
- Cada tabla representa una entidad única.  
- Las relaciones se gestionan mediante claves foráneas.  
- Los datos son fáciles de actualizar, mantener y consultar.

---

## Conclusión

Durante el proceso:

- En 0NF, los datos estaban desorganizados y con redundancia.  
- En 1NF, se convirtieron en datos atómicos.  
- En 2NF, se eliminaron dependencias parciales entre atributos.  
- En 3NF, se eliminaron dependencias transitivas para separar entidades.  

### Beneficios obtenidos:
- Se evita la duplicación de información.  
- Se mejora la integridad referencial.  
- Las relaciones son claras, escalables y mantenibles.  
- La base de datos puede crecer sin comprometer la consistencia.

---
