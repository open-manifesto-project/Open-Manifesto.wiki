> Versión estándar: Open Manivesto v1.0 <br/>
> Fecha de creación: 9.7.19

El proceso de estandarización de los programas electorales a la versión OM 1.0 se desarrolla a través de una secuencia lineal. Las etapas y tareas asociadas son detalladas a continuación.

### 1. Recolección de los programas electorales.
* Identificar los partidos políticos y coaliciones que hayan obtenido representación. En el caso de las coaliciones, identificar los partidos políticos que las conforman.
* Elaborar un listado con los datos descriptivos de los programas electorales de los partidos identificados. El listado ha de contener los siguientes campos: 
  - *political_party*: Nombre del partido político.
  - *title*: Título del programa electoral.
  - *publication_date*: Fecha de publicación del programa electoral.
  - *election_date*: Fecha de las elecciones.
  - *type_of_elections*: Tipo de elecciones (Generales/Autonómicas/Municipales/Europeas)
  - *geographical_area*: Área geográfica (nombre del país, comunidad autónoma o municipio)
  - *pages*: Número de páginas del programa.
  - *num_proposals*: Número de propuestas del programa.

* Descargar los programas electorales en el formato publicado por los partidos políticos. 

### 2. Procesamiento de los programas electorales.
* Identificar las proposiciones contenidas en cada uno de los programas electorales.
  - Sintaxis. Frases en las que el partido político se compromete a la realización de una o varias acciones sobre aspectos específicos.
  - Extensión. Las proposiciones deben estar contenidas en párrafos completos, con una o varias oraciones.
* Elaborar sistema de categorías temáticas.
  
  A partir de un análisis de la realidad sociopolítica del país determinar el sistema de categorías temáticas en las que serán clasificadas todas las propuestas electorales identificadas. 

  El sistema ha de cumplir las siguientes características:
  - Objetividad. Las categorías deben resultar inteligibles y no ser susceptibles a multiplicidad de interpretaciones.
  - Pertinencia. Las categorías han de ser relavantes y adecuadas.
  - Exhaustividad. Cualquier propuesta electoral debe poder ser ubicada en alguna de las categorías.
  
  En el caso de España, el sistema de clasificación está formado por las siguientes categorías: 

  |                              |                      |                |                        |
  |------------------------------|----------------------|----------------|------------------------|
  | Ciencia y tecnología         | Comercio             | Cultura y ocio | Demografía             |
  | Deporte                      | Economía             | Educación      | Empleo                 |
  | Energía                      | Hacienda             | Industria      | Legislación y justicia |
  | Medioambiente                | Medio Rural          | Salud          | Sector público         |
  | Seguridad                    | Sociedad y bienestar | Transporte     | Turismo                |
  | Urbanismo e infraestructuras | Vivienda             |                |                        |

c. Crear una hoja de cálculo para cada uno de los programas electorales con dos hojas:
  - Hoja 1: Programa. Incluye los datos descriptivos del programa electoral.

    ![Ejemplo datos descriptivos](https://omp.webs.upv.es/wp-content/uploads/2019/07/2019-07-09-PSOE-generales-2019_datos_descriptivos.png)
    *Figura 1. Ejemplo de hoja con datos descriptivos.*

  - Hoja 2: Propuestas. Contiene los siguientes campos:
    - *id*: Identificador numérico de la propuesta (incremental desde  
    - *body*: Texto de la propuesta.
    - *topics*: categorías temáticas abordadas en la propuesta.
    - *tags*: Subtemas o palabras clave abordados en la propuesta.
    - *priority*: Prioridad de la propuesta asignada por el partido (baja, media, alta o NA)
    - *budget*: Presupuesto para el desarrollo de la propuesta.
    - *non_negotiable*: Si la propuesta es negociable “línea roja” (verdadero, falso o NA)
    - *agents*: Lista de agentes incluidos o mencionados en la propuesta.

    ![Ejemplo propuestas](https://omp.webs.upv.es/wp-content/uploads/2019/07/2019-07-09-PSOE-generales-2019_propuestas.png)
    *Figura 2. Ejemplo de hoja con propuestas.*

d. Codificación de los programas electorales.
  - Para cada una de las propuestas electorales asignar en el campo *topic* de la hoja de calculo creada las categorías temáticas abordadas.
  - Ejecutar el proceso XXXXXX para completar de manera automática el campo *tags*.
     
