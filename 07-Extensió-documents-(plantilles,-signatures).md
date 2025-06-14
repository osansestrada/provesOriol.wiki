Actualmente la gestión de los documentos es una LIBRERIA dentro de GESTIO DE DADES. És una libreria porque los documentos no sólo los usa GESTIó de DADES sino que los usan el resto de MICROS tanto para consultar como para dar de alta nuevos documentos que necesita el negocio de los Micros. Por ejemplo en las notificaciones, el Micro de Notis recibe la evidencias de las notificaciones que son documentos que debe guardar a espaiDOC y quedarse su referencia en la BBDD del Micro en cuestion y a la vez persistir en el modelo de datos del ARBOL de datos el documento.

Cada documento en el arbol de datos tiene una estructura compleja formada por:

* N Documentos en modo borrador
* 1 Documento final o principal que suele estar firmado
* N Documentos cópia auténtica del principal




La idea és tenir:

1. Les pantalles tenen atributs de tipus DOCUMENT amb un catalogID = TD11-100-001_01
2. Aquest codi de Catàleg afecta a tres taules tal i com mostra en la imatge i que tenen en compte tan la subfamilia sobre la que s'està tramitant la pantalla, com l'àmbit de l'expedient sobre la que s'està tramitant la pantall.


![image](https://github.com/user-attachments/assets/7c5e5194-47b1-45b7-891b-52f6e1e93076)
