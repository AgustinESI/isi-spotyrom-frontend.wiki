1. [Introducción](#id1)
2. [Arquitectura](#id2)
3. [Tecnologías](#id3)
4. [Interfaces y estructuras de datos](#id4)
5. [ Mockup de GUI y user experience](#id5)


# 1. Introducción <a name="id1"></a>

En el siguiente Sprint se realizan las primeras aproximaciones del sistema comentado anteriormente. 

# 2. Arquitectura <a name="id2"></a>

En la aplicación SpotyROM solo es necesario almacenamiento de los usuarios. Todos aquellos que paguen la versión premium tendrán una interfaz limpia y sin molestos anuncios. El pago también ayuda al desarrollador al mantenimiento del sistema. Es por esto que el sistema esta basado en el siguiente diagrama de clases:

<div style="margin: 0 auto;" align="center">

| <p align="center"><img src="https://github.com/AgustinESI/isi-spotyrom-frontend/assets/73068658/197a7dac-c777-4bc1-bcb6-0b80bd4b09c7" width="230" height="488"/></p> |
|:--:|
| *Diagrama de clases* |

</div>

# 3. Tecnologías <a name="id3"></a>

Las tecnologías usadas para el desarrollo del proyecto son:
* **app.diagrams.net**, para el desarrollo de vía [web](https://app.diagrams.net/) de diagramas.
* **Visual Studio Code**, este IDE ha sido empleado para la programación por completo del sistema.
* **Postman**, para las pruebas de todos las APIS, empleadas en nuestro sistema.
* **Angular**, como framework de desarrollo de aplicaciones web.
* **Firebase**, para la implementación de la base de datos a través del módulo de Authentication

# 4. Interfaces y estructuras de datos <a name="id4"></a>

La elección de utilizar Firebase para la implementación de la base de datos a través del módulo de Authentication es una decisión estratégica inteligente por varias razones:

1. **Facilidad de uso**: Firebase ofrece una interfaz intuitiva y fácil de usar para configurar la autenticación de usuarios. Esto permite a los desarrolladores implementar rápidamente un sistema de inicio de sesión seguro sin tener que preocuparse por la complejidad de la gestión de usuarios y contraseñas.

2. **Seguridad integrada**: Firebase proporciona medidas de seguridad integradas para proteger los datos del usuario, incluido el cifrado de extremo a extremo y la protección contra ataques de fuerza bruta. Esto garantiza que la información personal de los usuarios esté protegida de manera efectiva.

3. **Escalabilidad**: Firebase está diseñado para escalar fácilmente, lo que significa que puede manejar un gran volumen de usuarios y datos sin comprometer el rendimiento. Esto es especialmente importante para aplicaciones en crecimiento que esperan una alta demanda de usuarios.

4. **Compatibilidad multiplataforma**: Firebase es compatible con una amplia variedad de plataformas, incluidas aplicaciones web, móviles y de escritorio. Esto permite a los desarrolladores crear una experiencia de usuario coherente en diferentes dispositivos y sistemas operativos.

5. **Funcionalidades adicionales**: Además de la autenticación, Firebase ofrece una amplia gama de servicios complementarios, como bases de datos en tiempo real, almacenamiento en la nube, análisis de usuarios y notificaciones push. Esto facilita la integración de características adicionales en la aplicación sin tener que recurrir a múltiples proveedores.

A nivel general las tecnologías usadas en el sistema son la integración de 6, todas ellas comentadas en el [Sprint 1](https://github.com/AgustinESI/isi-spotyrom-frontend/wiki/Sprint--1#12-explicaci%C3%B3n-base-de-nuestro-proyecto-)
* `Genius`.
* `Spotify`.
* `Youtube`.
* `Lyrics.ovh`.
* `white.qrd.by`.
* `Firebase`.

La implementación que se hace de todas ellas es la siguiente:


<div style="margin: 0 auto;" align="center">

| <p align="center"><img src="https://github.com/AgustinESI/isi-spotyrom-frontend/assets/73068658/c892b57b-dc35-4d1b-9f0f-45ba9d788281" width="2000" height="300"/></p> |
|:--:|
| *Diagrama Arquitectura* |

</div>

Todas las pruebas y primeras aproximaciones se han hecho utilizando la herramienta de Postman. Se adjuntan las [colecciones](https://github.com/AgustinESI/isi-spotyrom-frontend/files/14526417/colecciones_postman.zip)  de todas las llamadas de ejemplo, dentro de cada colección en el apartado de variables aparecen todas las claves necesarias.

# 5. Mockup de GUI y user experience <a name="id5"></a>

Una primera aproximación del sistema es el siguiente:

- En la parte superior se encontrará la publicidad (en caso de usuario no premium).
- A continuación un buscador, según el usuario escriba caracteres en el campo de texto, la aplicación hará la búsqueda en todo el conjunto de sistemas mencionados anteriormente.
- En la parte central:
  - En la izquierda se mostrarán los resultados de la búsqueda, una vez se haga click sobre uno de los resultados se realizarán la búsqueda y generación de la canción seleccionada.
  - En la derecha, se muestra la información de la canción, artistas, fecha, una descripción de la canción, una texto descriptivo en caso en el que la canción tenga contenido explicito, un reproductor de 30 segundos de la canción, una imagen con el código QR para el escaneo y asi poder escuchar la canción desde la aplicación Spotify en el teléfono y por último el video clip en YouTube.
  - En la parte inferior se muestra la letra de la canción.


<div style="margin: 0 auto;" align="center">

| <p align="center"><img src="https://github.com/AgustinESI/isi-spotyrom-frontend/assets/73068658/14464dd7-b7a8-4703-93b7-3ea4543a7b0f" width="900" height="1080"/></p> |
|:--:|
| *MockUp de SpotyROM* |

</div>


