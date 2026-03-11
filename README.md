💬 ForoHub - API REST para Gestión de Foros Técnicos

ForoHub es una API REST diseñada para simular el funcionamiento de una plataforma de discusión técnica donde los usuarios pueden crear preguntas, responder dudas y marcar soluciones.

Este proyecto busca demostrar buenas prácticas del desarrollo backend moderno, utilizando autenticación segura, arquitectura en capas y una base de datos relacional correctamente estructurada.

El sistema fue desarrollado siguiendo el principio Stateless, utilizando autenticación mediante tokens y asegurando la integridad de la información dentro del sistema.

🚀 Funcionalidades Principales
🔐 Sistema de Autenticación y Seguridad

La API implementa un sistema de seguridad basado en tokens JWT, utilizando herramientas del ecosistema de Spring Security.

Características:

Autenticación segura mediante JWT

Sesiones sin estado (Stateless)

Control de acceso según roles de usuario

Protección de endpoints sensibles

Esto garantiza que cada usuario pueda acceder únicamente a los recursos permitidos.

📝 Gestión de Tópicos (CRUD)

El sistema permite la administración completa de los temas dentro del foro:

Crear nuevos tópicos

Consultar tópicos existentes

Actualizar información

Eliminación lógica de registros

Cada tópico se encuentra vinculado a:

Un autor

Un curso

Una categoría

Esto permite mantener un orden lógico y estructurado del conocimiento dentro del foro.

🧠 Sistema de Resolución de Preguntas

Una característica clave del proyecto es la lógica de resolución de dudas.

Cuando una respuesta es marcada como solución:

La respuesta se actualiza con el estado solucion = true

Automáticamente el tópico cambia su estado a SOLUCIONADO

Esto permite cerrar el ciclo de vida de una pregunta y facilita identificar rápidamente las respuestas correctas.

🗃️ Borrado Lógico de Información

En lugar de eliminar registros permanentemente, el sistema utiliza una estrategia de borrado lógico.

Se implementa un campo:

activo = false

Esto permite:

Mantener historial del sistema

Conservar estadísticas

Evitar pérdida de información

Los registros simplemente dejan de mostrarse en la aplicación.

🔎 Motor de Búsqueda y Filtrado

Se implementaron consultas personalizadas usando JPA para facilitar la exploración del contenido.

Los tópicos pueden filtrarse por:

Nombre del curso

Año de creación

Estado del tópico

Esto facilita encontrar información dentro del sistema.

🏗️ Arquitectura del Proyecto

El proyecto fue desarrollado siguiendo una arquitectura en capas, lo que facilita el mantenimiento y escalabilidad del sistema.

forohub/
│
├── controller/      # Endpoints de la API
├── domain/          # Entidades, DTOs y lógica de negocio
│
│   ├── topico/
│   ├── respuesta/
│   ├── usuario/
│   ├── perfil/
│   └── curso/
│
├── infra/           # Configuración e infraestructura
│
│   ├── security/    # Configuración de seguridad JWT
│   ├── springdoc/   # Configuración de Swagger
│   └── errores/     # Manejo global de excepciones
│
└── ForoHubApplication.java
⚙️ Tecnologías Utilizadas
Tecnología	Uso
☕ Java 17	Lenguaje principal
🌱 Spring Boot	Framework backend
🔒 Spring Security	Sistema de seguridad
🎟️ JWT	Autenticación con tokens
🗄️ Hibernate + JPA	Persistencia de datos
🐬 MySQL	Base de datos
🧰 Apache Maven	Gestión de dependencias
📜 Flyway	Migraciones de base de datos
📖 Swagger	Documentación de API
🧠 Decisiones Técnicas Importantes
Uso de Java Records

Los DTOs fueron implementados con Records, lo que permite crear estructuras de datos inmutables que garantizan la integridad de la información durante el transporte entre cliente y servidor.

Documentación de la API

Se integró documentación automática utilizando Swagger, lo que permite probar los endpoints directamente desde el navegador.

Esto facilita:

pruebas rápidas

integración con frontend

exploración de la API

Migraciones de Base de Datos

Se utilizó Flyway para controlar las versiones de la base de datos.

Cada cambio en la estructura del sistema se gestiona mediante scripts versionados que permiten:

control de cambios

despliegues seguros

mantenimiento del sistema

Manejo Global de Errores

Se implementó un manejador centralizado de excepciones para devolver respuestas claras cuando ocurren errores como:

validaciones incorrectas

recursos inexistentes

errores de autenticación

Esto mejora la experiencia de uso de la API.

🚀 Cómo ejecutar el proyecto
1️⃣ Clonar el repositorio
git clone https://github.com/tu-usuario/forohub.git
2️⃣ Configurar variables de entorno

Debes definir las siguientes variables:

DB_NAME3
DB_USERNAME
DB_PASSWORD
JWT_SECRET

Estas variables permiten proteger información sensible.

3️⃣ Configurar application.properties

Ubicado en:

src/main/resources/application.properties

Configuración:

spring.application.name=${DB_NAME3}

spring.datasource.url=jdbc:mysql://localhost:3306/forohub_db
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=none

spring.flyway.enabled=true

api.security.secret=${JWT_SECRET}
4️⃣ Ejecutar la aplicación

Pasos:

Iniciar el servidor de MySQL

Crear la base de datos:

forohub_db

Ejecutar la clase:

ForoHubApplication.java

Al iniciar, Flyway ejecutará automáticamente las migraciones necesarias.

🙌 Agradecimientos

Este proyecto fue desarrollado como parte de un proceso de aprendizaje en desarrollo backend gracias a:

Oracle Next Education (ONE) y Alura Latam, por proporcionar formación técnica enfocada en buenas prácticas de programación.

También a la comunidad de desarrolladores que comparte conocimiento constantemente.

👨‍💻 Autor

Dante Abraham Ruiz Juárez
📍 Toluca, Estado de México, México

Interesado en el desarrollo backend, programación web y tecnologías Java.
