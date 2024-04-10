# Análisis de Viabilidad

El análisis de viabilidad es un proceso fundamental en la planificación y ejecución de proyectos, ya que proporciona una evaluación exhaustiva de la factibilidad y potencial éxito de una iniciativa. En esta sección, exploraremos en detalle qué implica este análisis, cómo se lleva a cabo y por qué es crucial para la toma de decisiones informada en cualquier proyecto.

## Viabilidad técnica

En el apartado de Viabilidad Técnica, es crucial evaluar si la tecnología y los recursos disponibles son adecuados para implementar el proyecto con éxito.

### Requisitos Técnicos
El proyecto requiere una plataforma tecnológica capaz de integrar diferentes servicios gratuitos y proporcionar funcionalidades de búsqueda de canciones, letras, videoclips, información sobre artistas y fechas de lanzamiento. Para cumplir con estos requisitos, hemos seleccionado `Angular` como framework de desarrollo front-end y `Firebase` como plataforma de backend y base de datos en tiempo real.

### Experiencia disponible
El equipo cuenta con experiencia sólida en el desarrollo web utilizando `Angular` y la integración de servicios basados en la nube. Se ha trabajado en proyectos similares anteriormente, lo que nos proporciona un conocimiento profundo de las mejores prácticas y los desafíos potenciales asociados con la implementación de este tipo de aplicaciones.
En éste caso la integración de `Firebase` es básicamente la de integrar otra API-Rest más por lo tanto no supone una complejidad significante en contraposición de `Angular`.

### Capacidades Tecnológicas
Las capacidades tecnológicas necesarias para este proyecto incluyen la gestión de bases de datos en tiempo real, la autenticación de usuarios, el almacenamiento de archivos multimedia y la optimización del rendimiento de la aplicación web. `Firebase` proporciona todas estas funcionalidades de forma nativa, lo que simplifica considerablemente el desarrollo y la implementación del proyecto.

## Viabilidad económica

Con el desarrollo de este servicio no se pretende obtener grandes montantes de dinero si no generar un beneficio de forma pasiva mediante alguna subscripción por algún cliente y por la integración de los anuncios.

Se estiman los siguientes datos económicos:


En este caso las suposiciones se hacen sobre el primero año de implementación. A partir del primer año se propone aumentar la visibilidad del servicio y de tal modo que se puedan duplicar las cantidades.

| **Método**   | **Mes**              | **Año**                | **Precio**               | **Total** |
|--------------|----------------------|------------------------|--------------------------|-----------|
| Subscripción | 5 usuarios           | 60 usuarios            | 6€/c. usuario            | 360€      |
| Anuncios     | 1200 visualizaciones | 14.400 visualizaciones | 1€/1.000 visualizaciones | 14€       |

Lo que supone un total de 374€. La cuantía es baja pero está asociada a la simplicidad del sistema. Necesita poco mantenimiento ya que solo se debe tener en cuenta que la aplicación este disponible las 24 horas al día.

En contraposición se deben tener en cuenta los precios en este caso del hosting de la aplicación. Tras revisar diferentes variables se ha decantado por [swhosting](https://www.swhosting.com/es/hosting). Y de todos los planes se ha elegido el plus. Lo que supone un gasto de 17.88€ durante el primer año y 22,8€ para los años consecuentes.

$Total = 1 año → 374 (ingresos) - 17.88 (gastos) = 356,12€$ 

$Total > 1 año → 748 (ingresos) - 22,8 (gastos) = 725,2€$

Sin tener en cuenta la mano de obra ya que es un proyecto personal a pequeña escala. El proyecto aparentemente es viable economicamente.

## Viabilidad Jurídica

### Marco Legal:
Antes de proceder con el desarrollo y la implementación del proyecto, es crucial evaluar su viabilidad jurídica dentro del marco legal existente. Para nuestro proyecto de `Angular` con `Firebase`, es necesario revisar las leyes y regulaciones relacionadas con la protección de datos, la propiedad intelectual y el cumplimiento de las normativas de privacidad en línea.

### Cumplimiento de Normativas:
Nos comprometemos a garantizar el cumplimiento de todas las normativas legales y regulaciones pertinentes en cada etapa del proyecto. Esto incluye el cumplimiento de la Ley de Protección de Datos Personales y cualquier legislación local o internacional aplicable en materia de privacidad y seguridad de datos.

### Licencias y Derechos de Autor:
Es importante asegurarnos de que todos los recursos utilizados en el proyecto, como bibliotecas de código abierto, imágenes y contenido multimedia, estén debidamente licenciados y que tengamos los derechos necesarios para utilizarlos en nuestra aplicación. Además, nos comprometemos a respetar los derechos de autor y a obtener permisos cuando sea necesario para cualquier contenido de terceros utilizado en el proyecto.

