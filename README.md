# Creando consultas utilizando funciones SQL

A partir de un caso planteado, tendrás que utilizar sentencias SQL (y Scripts) para realizar algunos reportes de interés, para obtener información de análisis en un formato y orden específico. 

## Descripción del Proyecto :scroll:

⭐⭐ Caso planteado: 

La empresa de venta de calzados “ShiverSale” es una PYME chilena que ha experimentado un crecimiento sostenido gracias a la dedicación y visión de sus fundadores. Este éxito ha impulsado a la organización a dar un nuevo paso estratégico: consolidarse en el mercado nacional y posicionarse entre las principales empresas del rubro de calzado para hombres y mujeres.
Con ese objetivo, ShiverSale busca aprovechar los beneficios económicos, legales y de desarrollo de capital humano que diversas instituciones públicas y privadas ofrecen a las pequeñas y medianas empresas. Entre ellas se encuentran CORFO, BancoEstado, SERCOTEC, SENCE, Startup Chile y PYME.cl, entre otras.
Para acceder a estos programas —ya sean fondos concursables, beneficios tributarios o capacitaciones para el personal—, dichas entidades solicitan información detallada sobre el giro, constitución, crecimiento y recursos humanos de la empresa.

Entre las principales iniciativas que ShiverSale está considerando se encuentran:

- la apertura de nuevas sucursales,
- la contratación de personal de ventas y administrativo,
- la optimización de la gestión de bodegas e inventarios, y
- la disponibilidad de información oportuna para la toma de decisiones.
 
Con el fin de respaldar estas acciones, la empresa ha decidido iniciar una fase de levantamiento y rediseño de su base de datos. En esta etapa, se deberá analizar el modelo de datos actual y proponer mejoras en su estructura, de manera que soporte nuevas funcionalidades y requerimientos del sistema.
Cabe destacar que el sistema existente fue desarrollado bajo una arquitectura orientada a servicios (SOA), lo que facilitará su actualización e integración con futuras aplicaciones empresariales.

Paso 1: Creación y poblado de tablas del Modelo Relacional

<img width="1592" height="840" alt="Captura de pantalla 2025-11-03 222952" src="https://github.com/user-attachments/assets/2de8c415-3301-45ba-8199-ca8cf3a9633c" />


### ✨Requisitos   ✨

Paso 2: Casos
A continuación, se detallan los casos que debes completar:


👉 Caso 1: Análisis de Facturas

Para ShiverSale es importante llevar una clasificación de ventas, esto con el fin de crear módulos de contabilidad dentro de la empresa.  Existen hoy en día 3 proyectos vigentes donde fuiste elegido por la habilidad de realizar los desarrollos de base de datos.
El primer módulo contará con información precisa y con formato especifico de cada factura emitida por la empresa.  Esto con el fin de darle valor agregado, rapidez, y por sobre todo ayudar a los contadores a realizar las cuadraturas y cierres mensuales de información monetaria de la empresa.  El módulo además será de ayuda para en el futuro implementar inteligencia de negocios y aplicar estrategias basados en datos reales de las ganancias y pérdidas del negocio.
Tablas Involucradas: FACTURA.
- Para clasificar el total la empresa ha decidido una escala la cual será de 0 a 50000 se considera ”Bajo”, de 50001 hasta 100000 se considera “Medio” y cualquier monto superior a 100000 se considera “Alto”.
- Así también la clasificación de formas de pago cuando el código de pago sea 1 entonces 'EFECTIVO', cuando sea 2 entonces 'TARJETA DEBITO', cuando sea 3 entonces 'TARJETA CREDITO' y cualquier otro será 'CHEQUE'.
- Los rut siempre deberán tener un largo de 10 colocando 0 a la izquierda los que no cumplan con el largo establecido.
- Como medida de optimización de fin de año se requiere que siempre se muestre las fechas en orden descendente y por monto neto de forma descendente.
- Considerar SOLO facturas emitidas el año anterior al año de ejecución.  Es decir, si el módulo se ejecuta en el año 2018, el informe mostrará las facturas emitidas en el año 2017.

Requerimientos para la construcción
A partir de lo expuesto anteriormente, construye la sentencia SQL considerando los siguientes requerimientos: 
- Debes considerar los alias de cada columna.
- Se deben respetar los formatos de cada columna de la Figura 2.
- La información debe ordenarse de forma descendente por fecha de factura.
- 
- La sentencia SQL deberá contener:
- Funciones SQL de una fila: caracteres, fecha, nulos, condicionales y/o conversión.
- Restricción de datos
- o	Cláusula de Ordenamiento de datos
- No aplica el uso de la cláusula WITH.
 


👉 Caso 2: Clasificación de Clientes

El segundo módulo se dedicará específicamente a la clasificación de clientes. ShiverSale tiene como regla de negocio que sus clientes tengan crédito para realizar sus compras, así también el saldo de cada uno. La categorización de estos se caracteriza por un estado, donde ShiverSale tendrá el listado poder ofrecer aumento de cupo a sus clientes más fieles, de lo contrario penalizará a los que no se encuentran en buen estado con la empresa. Para poder comunicarse con sus clientes es necesario que cada cliente se especifique el RUT y su fono de contacto como información relevante.
El objetivo de este informe será generar un reporte de clientes con datos validados, categorización de crédito y mensajes personalizados para nulos.

Tablas Involucradas: CLIENTE.

- El RUT de los clientes debe mostrarse ordenado de derecha a izquierda y rellenando los espacios en blanco con *
- Manejar los datos nulos en los campos teléfono (Sin teléfono), comuna (Sin comuna) y correo (Correo no registrado).
- Recuperar los registros de los clientes cuyo estado sea A con crédito mayor a 0.
- Para priorizar el envío de información, se requiere obtener el dominio de los correos.
  
- Es necesario categorizar el crédito en base a la relación SALDO / CREDITO y definir:
- Bueno: Si es menor al 50%. Mostrar diferencia entre crédito y saldo formateado.
- Regular: Entre 50% y 80%. Mostrar saldo actual formateado.
- Crítico: Mayor al 80%.

Requerimientos para la construcción
A partir de lo expuesto anteriormente, construye la sentencia SQL considerando los siguientes requerimientos: 
- Debes considerar los alias de cada columna.
- Se deben respetar los formatos de cada columna de la Figura 3.
- La información debe ordenarse de forma ascendente por nombre de cliente.
  
- La sentencia SQL deberá contener:
- Funciones SQL de una fila: caracteres, fecha, nulos, condicionales y/o conversión.
- Restricción de datos
- Cláusula de Ordenamiento de datos
- No aplica el uso de la cláusula WITH.

 


👉Caso 3: Stock de productos

El cliente actualmente posee un sistema de inventariado de productos, pero estos se actualizan 1 vez a la semana. Para ser más versátil, el cliente ha decidido mejorar este componente de su negocio y potenciarlo, por esta razón necesita que el encargado pueda ingresar una vez al día umbrales de stock para todos los productos que el negocio posea. Tener el stock actualizado diariamente ayudará a la empresa a decidir al instante viendo sus datos actualizados en el horario que el supervisor estime conveniente. 
El cliente exige que la información que presente el reporte sea capaz de visualizarse de la forma más rápida posible y con cálculos fidedignos, para asegurar la integridad de las ventas y/o ofertas que se realicen por medio de esta mejora.
Deberás generar un reporte de productos con cálculos de rentabilidad, categorización de prioridad y alertas de stock. La información que el cliente necesita se especificará a continuación.

Tablas Involucradas: PRODUCTO

- Mostrar el valor de compra en dólares. Aquellos valores nulos mostrar ‘Sin registro’
- Realizar la conversión del valor de compra en dólares en pesos, considerando el tipo de cambio en pesos CLP.
  
- Genera ALERTAS DE STOCK de 4 niveles:

1.	Sin datos: Si TOTALSTOCK es nulo.
2.	¡ALERTA stock muy bajo!: Si el stock está por debajo de UMBRAL_BAJO.
3.	Reabastecer pronto!: Si el stock está entre UMBRAL_BAJO y UMBRAL_ALTO.
4.	OK: Si supera UMBRAL_ALTO.

- Se mostrarán SOLO los productos que tenga en la descripción zapato y cuya procedencia sea i.
- Usar variables de sustitución para tipo de cambio dólares, umbrales de stock bajo y alto.

Requerimientos para la construcción
A partir de lo expuesto anteriormente, construye la sentencia SQL considerando los siguientes requerimientos: 
- Debes considerar los alias de cada columna.
- Se deben respetar los formatos de cada columna de la Figura 4.
- La información debe ordenarse de forma descendente por id de producto.
- La sentencia SQL deberá contener: 
  o	Funciones SQL de una fila: caracteres, fecha, nulos, condicionales y/o conversión.
  o	Restricción de datos
  o	Cláusula de Ordenamiento de datos
  o	Variables de sustitución: TIPOCAMBIO_DOLAR, UMBRAL_BAJO, UMBRAL_ALTO.
- No aplica el uso de la cláusula WITH.


## Solución planteada:


<img width="988" height="796" alt="Captura de pantalla 2025-11-03 213840" src="https://github.com/user-attachments/assets/afcf3d1f-80bd-45eb-b144-a2c2a3d53982" />

<img width="1035" height="783" alt="Captura de pantalla 2025-11-03 214937" src="https://github.com/user-attachments/assets/e3ce569f-b040-4115-a35b-bd94360ac25a" />

<img width="1020" height="812" alt="Captura de pantalla 2025-11-03 221551" src="https://github.com/user-attachments/assets/f33955d7-70ee-4a6e-a743-97fc002b3f4f" />


## Autora ⚡ 

- **Andrea Rosero** ⚡  - [Andrea Rosero](https://github.com/andreaendigital)
- **Javiera Mulchi Mulchi**  ⚡ 
