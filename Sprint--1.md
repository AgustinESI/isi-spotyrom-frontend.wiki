# Índice

1. [Introducción](#id1)
    - 1.1 [Nombre y logo de la compañía](#id1.1)
    - 1.2 [Explicación base de nuestro proyecto](#id1.2)
    - 1.3 [Integrantes del equipo y roles tecnológicos](#id1.3)
2. [Motivación](#id2)
3. [Objetivos y subobjetivos](#id3)
4. [Diagramas de casos de uso](#id4)
5. [TAM & SAM, perfil cliente](#id5)
6. [Business model canvas, customer journey](#id6)
7. [KPIs & OKRs](#id7)
    - 7.1 [KPI](#id7.1)
    - 7.2 [OKR](#id7.2)
8. [Repositorio](#id8)

# 1. Introducción <a name="id1"></a>

¿Alguna vez has tarareado una melodía pegajosa pero no puedes recordar el nombre de la canción o quién la canta? ¿Te has preguntado cuál es la letra exacta de esa canción que te llega al corazón? ¿O tal vez te mueres por ver el último videoclip de tu artista favorito? Si alguna de estas situaciones te resulta familiar, estás en el lugar indicado. Bienvenido a SpotyROM, tu compañero perfecto para explorar el vasto mundo de la música.

SpotyROM es mucho más que un simple buscador de canciones. Es una herramienta poderosa que te brinda acceso instantáneo a información detallada sobre cualquier pista musical, artista o álbum que desees. ¿Quieres conocer más sobre el último éxito de la radio? ¿O prefieres explorar joyas musicales de décadas pasadas? Con SpotyROM, la música está al alcance de tus dedos.

Nuestra plataforma no solo te permite descubrir datos fascinantes sobre tus canciones favoritas, como su letra completa o fragmentos destacados, sino que también te ofrece la posibilidad de sumergirte en el mundo visual de la música con acceso directo a videoclips y contenido multimedia exclusivo.

Ya sea que estés buscando inspiración, información o simplemente una forma divertida de explorar nuevas melodías, SpotyROM está aquí para ti. Disfruta de la música como nunca antes, con una experiencia de búsqueda rápida, fácil y disponible en cualquier dispositivo. Sumérgete en el universo sonoro que tanto amas y deja que SpotyROM te guíe en tu viaje musical.


<p align="center">
  <img src="https://github.com/AgustinESI/spotyrom-frontend/assets/73068658/d05fdf07-ef33-404a-8bf2-211599566927" alt="SpotyROM Ejemplo" width="50%">
</p>




## 1.1 Nombre y logo de la compañía <a name="id1.1"></a>


<div>
  <img src="https://github.com/AgustinESI/spotyrom-frontend/assets/73068658/7213f87e-7626-49ff-a004-7aa5c5090bbe" alt="Image" width="25%" align="left" />
  <p align="justify">La aplicación se llama `SpotyROM` por una combinación de dos elementos clave: `Spoty` y `ROM`.

La aplicación se llama `SpotyROM` por una combinación de dos elementos clave: `Spoty` y `ROM`.

Por un lado `Spoty` es una abreviatura o variación de `Spotify`, que es una plataforma de streaming de música muy popular. Al incluir este término en el nombre, se establece una conexión inmediata con el mundo de la música en línea y la idea de acceso a una amplia gama de canciones y contenido musical.

Y por otro `ROM` que son las iniciales que representa `Repertorio de Música Online`. Esta interpretación enfatiza la amplia gama de música disponible en la plataforma, sugiriendo que SpotyROM es un vasto repertorio de canciones listas para ser exploradas y disfrutadas en línea. La palabra "Repertorio" implica una colección diversa y bien organizada de música, mientras que "Online" destaca la accesibilidad y disponibilidad de la plataforma a través de internet. En conjunto, "Repertorio de Música Online" sugiere un lugar donde los usuarios pueden encontrar todo tipo de música, desde éxitos populares hasta gemas ocultas, todo ello al alcance de sus dedos con solo unos clics.
</p>
</div>

## 1.2 Explicación base de nuestro proyecto <a name="id1.2"></a>

El funcionamiento del sistema será el siguiente:

* El usuario introduce en el buscador el nombre de la canción o de un cantante.
* A continuación el sistema hará una búsqueda consumiendo el servicio web de `Spotify`, la interfaz aparecerá un listado con los 10 primeros resultados de la búsqueda.
* Se deberá hacer seleccionar un resultado de la lista para visualizar la información.
* Una vez seleccionada la canción aparecerán datos de la canción:
  * Mediante el uso de la API `Genius` se mostrarán datos como titulo, cantante/s, fecha, descripción de la canción.
  * Con el uso de la API de `Youtube` se mostrará el videoclip oficial.
  * Para conocer la letra de la canción se hace uso del servicio `Lyrics.ovh`.
  * Finalmente, se genera un código QR mediante la API de `white.qrd.by` que facilita la reproducción de la canción en dispositivos móviles a través de Spotify, permitiendo un acceso rápido y sencillo desde cualquier lugar.


En conclusión, el sistema ofrece una experiencia completa y eficiente para los usuarios que buscan información y contenido relacionado con canciones y artistas. Mediante la integración de diferentes servicios web se proporcionan datos precisos, acceso a videoclips, letras de canciones y una forma conveniente de reproducir la música deseada. Con un enfoque en la usabilidad y la accesibilidad, este sistema satisface las necesidades de los amantes de la música, brindando una plataforma intuitiva y funcional para explorar y disfrutar de su música favorita.

## 1.3 Integrantes del equipo y roles tecnológicos <a name="id1.3"></a>

**Agustín Sánchez Martín**, como desarrollador `full stack`, lidera el diseño, desarrollo y mantenimiento del sistema, abarcando tanto el frontend como el backend. Su rol incluye la creación de interfaces intuitivas, la implementación de la lógica de negocio y la garantía de un funcionamiento óptimo del sistema a lo largo del tiempo.

# 2. Motivación <a name="id2"></a>

En el vasto mundo de la música, cada canción es un universo por descubrir, una historia por contar. En nuestro viaje para llevar esta experiencia directamente a tus manos, nos hemos comprometido a crear un servicio que no solo te conecte con tus canciones favoritas, sino que también te sumerja en su mundo de manera más profunda y significativa.

Imagina un lugar donde, con solo unas pocas pulsaciones en tu teclado, puedas abrir las puertas a un vasto océano de música. Donde cada búsqueda te lleve a un viaje de descubrimiento, con los diez primeros resultados esperando para ser explorados. Este es el poder que queremos poner en tus manos.

Pero no nos detenemos ahí. Creemos en la importancia de comprender la historia detrás de cada canción, de conocer a los artistas que las crearon y el contexto en el que nacieron. Por eso, hemos integrado las mejores herramientas, como la API de Genius, para brindarte una visión más profunda de cada obra maestra musical que encuentres.

Y qué sería de una canción sin su vídeo musical, su visualización perfecta que complementa y enriquece la experiencia auditiva. Con la API de YouTube, te traemos directamente a la pantalla de tu dispositivo el videoclip oficial de cada canción, para que puedas ver y sentir la música en toda su gloria.

Pero no nos olvidamos de la esencia misma de la música: las letras que nos conmueven, que nos inspiran, que nos hacen sentir. Con el servicio Lyrics.ovh, te proporcionamos las letras de cada canción, para que puedas sumergirte en sus palabras y encontrar un significado más profundo en cada verso.

Y finalmente, para llevar esta experiencia más allá de tu pantalla, hemos creado un puente directo a tu dispositivo móvil. Con la generación instantánea de códigos QR a través de la API de white.qrd.by, te ofrecemos un acceso rápido y sencillo a cada canción, para que puedas disfrutar de tu música favorita dondequiera que vayas.

En resumen, estamos aquí para llevarte en un viaje a través de la música, para conectar más profundamente contigo y con las canciones que amas. Este servicio es más que una herramienta: es un compañero de viaje en tu búsqueda de la melodía perfecta, el ritmo perfecto y la experiencia perfecta. Únete a nosotros en este viaje, y juntos, exploremos el mundo de la música de una manera que nunca antes habías imaginado.


# 3. Objetivos y subobjetivos <a name="id3"></a>

## **Objetivos del Sistema:**

Hacer que sea super fácil para la gente encontrar y disfrutar de su música favorita. ¡Que la música esté al alcance de todos, ya sea el vídeo, la letra o la reproducción en el móvil!

## **Subobjetivos:**

### **1. Hacer que sea fácil de usar:**

Que la página sea tan fácil de usar que ni siquiera se requiera de un manual. Queremos que los usuarios puedan navegar por nuestra plataforma con la misma facilidad con la que tararean su canción favorita.

### **2. Que todo el mundo pueda usarlo:**

Queremos que nuestra plataforma sea inclusiva y accesible para todos. Desde los jóvenes que usan sus teléfonos hasta los mayores que prefieren su ordenador de escritorio, ¡todos deberían poder acceder a su música sin problemas!

### **3. Que sea super fiable:**

Nuestra prioridad número uno es la confiabilidad. No hay nada peor que perderse la canción favorita porque la plataforma está caída. Nos comprometemos a mantener nuestro servicio funcionando sin problemas, 24/7, para que nuestros usuarios nunca tengan que perderse ni una nota de su música. Y, por supuesto, nos aseguraremos de que toda la información y datos de nuestros usuarios estén seguros y protegidos en todo momento.

# 4. Diagramas de casos de uso <a name="id4"></a>

En el siguiente diagrama de casos de uso, podemos observar algunas de las acciones que el usuario podrá realizar en nuestra aplicación. Este diagrama representa visualmente la interacción entre los actores externos y el sistema, proporcionando una visión clara y concisa de las funcionalidades que nuestra aplicación ofrece.

Cada caso de uso representa un escenario específico en el que un usuario interactúa con el sistema para lograr un objetivo particular. Desde la búsqueda de canciones hasta la reproducción en dispositivos móviles, estos casos de uso abarcan una amplia gama de acciones que permiten a los usuarios disfrutar plenamente de la experiencia musical que ofrecemos.

<p align="center">
  <img src="https://github.com/AgustinESI/spotyrom-frontend/assets/73068658/b4623b36-a8d4-4d2d-a88e-cb7c14a1f6d6" alt="SpotyROM_cdu drawio" width="50%">
</p>


# 5. TAM & SAM, perfil cliente <a name="id5"></a>

Primero, es crucial comprender el alcance de los usuarios activos de las aplicaciones que planeamos integrar en nuestro servicio. Spotify, como una de las principales plataformas de música en streaming, cuenta actualmente con una impresionante base de 381 millones de usuarios activos. 

Por otro lado tambien debemos definir el `TAM` (Tamaño del Mercado Total) nos permite comprender el mercado potencial interesado en el uso de aplicaciones musicales. Considerando esta combinación, nuestro TAM se estima en alrededor de 300 millones de usuarios, lo que representa un mercado amplio y prometedor. En el caso del `SAM` (Tamaño del Mercado Accesible), también tenemos el mismo número de usuarios.

En última instancia, nuestro servicio está dirigido a todos aquellos que disfrutan de la música, independientemente de su edad o habilidades TIC. Enorgullece ofrecer una experiencia musical inclusiva, diseñada para satisfacer las preferencias de una amplia gama de usuarios.

# 6. Business model canvas, customer journey <a name="id6"></a>

![image](https://github.com/AgustinESI/spotyrom-frontend/assets/73068658/1ff4c428-652e-4c76-8b3f-6f47ae52cd2b)

Por otro lado el `Customer Journey` esta compuesta por 4 fases:

<p align="center">
  <img src="https://github.com/AgustinESI/spotyrom-frontend/assets/73068658/b9b7225c-ac20-4dd8-8de7-65c347db3e14" alt="Customer Journey" width="50%">
</p>


* **Descubrimiento**, Mediante una cuenta profesional en cada una de las redes sociales y mediante posicionamiento `SEM`; se refiere a estrategias de marketing digital para aumentar la visibilidad en buscadores mediante anuncios pagados.
* **Consideración**, Al ingresar a la aplicación, se le presentará de manera clara qué encontrará y qué acciones podrá llevar a cabo. Además, se le informará sobre los beneficios y ventajas que ofrece pagando por la versión premium del software.
* **Comprar** La principal diferencia entre los usuarios normales y los premiun es la visualización de anuncios, aquellos que paguen tendrán una interfaz libre de publicidad.
* **Retención**, para facilitar la retención se propone tanto registro mediante el propio sistema como por Google, a través de la verificación que proponen.
* **Recomendación**, El cliente podrá explorar características ofrecidas y compartir mediante comentarios positivos hacía el servicio. De ésta forma obtendrán beneficios sobre la plataforma y la oportunidad de obtener prueba gratuitas de la herramienta.

# 7. KPIs & OKRs <a name="id7"></a>

# 7.1. KPI <a name="id7.1"></a>

Con el fin de medir el rendimiento de la aplicación se define un listado de KPIs (Key Performance Indicators):

1. **Número de búsquedas realizadas:** Para medir la cantidad de veces que los usuarios utilizan el buscador de la aplicación.
2. **Tasa de conversión de búsquedas a reproducciones:** Calcula el porcentaje de búsquedas que resultan en la reproducción de una canción.
3. **Número de reproducciones por canción:** Registra cuántas veces se reproduce cada canción dentro de la aplicación.
4. **Tasa de interacción con la información de la canción:** Mide cuántos usuarios seleccionan un resultado de búsqueda para ver la información detallada de una canción.
5. **Tiempo promedio de visualización del videoclip:** Calcula la duración media que los usuarios pasan viendo el videoclip oficial de una canción.
6. **Número de visitas a la letra de la canción:** Registra cuántas veces los usuarios acceden scroll hasta la parte inferior para visualizar la letra de una canción.
7. **Número de códigos QR generados:** Mide la cantidad de códigos QR creados para facilitar la reproducción de canciones en dispositivos móviles.
8. **Tasa de conversión de códigos QR a reproducciones:** Calcula el porcentaje de códigos QR escaneados que resultan en la reproducción de una canción en Spotify.

# 7.2. OKR <a name="id7.2"></a>

En contraposición OKR nos define como llegar a cumplir los objetivos de la aplicación, para ello se define la siguiente lista:

### Objetivo 1: Mejorar la experiencia del usuario en la búsqueda y reproducción de canciones

- **Resultado clave 1:** Aumentar el número de búsquedas realizadas en un 20% respecto al trimestre anterior.
- **Resultado clave 2:** Mejorar la tasa de conversión de búsquedas a reproducciones en un 15%.
- **Resultado clave 3:** Incrementar el tiempo promedio de visualización del videoclip en un 10%.

### Objetivo 2: Optimizar el acceso a información detallada de las canciones

- **Resultado clave 1:** Aumentar en un 25% la tasa de interacción con la información detallada de las canciones.
- **Resultado clave 2:** Incrementar en un 20% el número de visitas a la letra de las canciones.
- **Resultado clave 3:** Mejorar la tasa de conversión de visitas a reproducciones de canciones en un 10%.

### Objetivo 3: Facilitar la reproducción de canciones en dispositivos móviles mediante códigos QR

- **Resultado clave 1:** Generar un 30% más de códigos QR para facilitar la reproducción de canciones.
- **Resultado clave 2:** Aumentar en un 20% la tasa de conversión de códigos QR escaneados a reproducciones de canciones.
- **Resultado clave 3:** Mejorar la experiencia del usuario al reproducir canciones a través de códigos QR en un 15%.

# 8. Repositorio<a name="id8"></a>

Para mas información y visualización del código se recomienda revisar el [repositorio](https://github.com/AgustinESI/spotyrom-frontend) de github