# Frameworks Pruebas

## Cucumber
Para realizar los flujos completos sobre la aplicación se hará uso del framework Calabash. Este framework permite hacer pruebas BDD (Behavioral-Driven-Testing) en un lenguaje sencillo especificando los features a probar, los escenarios que se corren sobre cada feature y los pasos a ejecutar en cada escenario.

![Arquitectura pruebas Calabash](https://github.com/jcbages/practicoPruebas2/blob/master/images/calabash.png?raw=true)

Calabash provee un conjunto de pasos predefinidos que se pueden usar en los escenarios. Ejemplos de estos pasos son hacer click en un botón específico o escribir cierto texto. Ademas de esto, es posible crear pasos propios usando el lenguaje de programación Ruby. La sintaxis con la que se describen los escenarios es similar a la usada por Cucumber.

## Ressemble.JS
Una vez se corren los flujos y se tienen las capturas de pantalla, se necesita una herramientas para realizar VRT. En este caso se usará Ressemble.JS, una librería de JavaScript que permite realizar VRT generando un resultado de similitud y resaltando diferencias entre dos imágenes dadas. Ressemble.JS posee parámetros configurables que se tienen en cuenta al momento de comparar las imágenes. Sin embargo, para estas pruebas usaremos las opciones por defecto las cuales realizar VRT de forma exitosa.

![Ejemplo Ressemble](https://github.com/jcbages/practicoPruebas2/blob/master/images/ressemblejs.png?raw=true)