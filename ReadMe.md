# Tarea 11 Diego Currás

## Ej 1
Anotar en el ReadMe la lista de módilos que quedan instalados solo con Facturación.


DEPENDENCIAS 
base_setup 
onboarding 
product 
analytic 
portal 
digest 

Captura de instalación de Facturación
![alt text](/capturas/e1Facturacion.png)

## Ej 2 
Capturas de los datos de la empresa, de los ajustes de
facturación, del diario de banco con el IBAN y de tu usuario con las funciones contables
activadas.

### Captura compañía
![alt text](/capturas/e2Compañia.png)

### Captura Ajustes facturacion
![alt text](/capturas/e2FacturacionAjustes.png)

### Captura Cuenta Bancaria
![alt text](/capturas/e2Banco.png)

### Captura Diseño Facturas
![alt text](/capturas/e2Factura.png)

### Captura Funciones contables
![alt text](/capturas/e2funcionalidadescontables.png)

### Captura
## Ej 3
IMPORTACIÓN guarda en datos/importacion los ficheros tal como los importaste. 
En el README, el orden de carga, los errores que encontraste en los datos y cómo los resolviste, y capturas de las listas de contactos y productos ya cargadas, de una categoría con sus cuentas y de un producto con sus impuestos y su proveedor.

1. Etiquetas de contacto.
Los metí a mano.

2. Empresas y autónomos (clientes y proveedores).
Problemas en A Coruña, ya que en odoo está escrito como A Coruña (La Coruña); por lo que tuve que modificar el excel.
![alt text](/capturas/e3ContactosProveedores.png)

3. Personas de contacto.
![alt text](/capturas/e3CContactos.png)

4. Categorías de producto, con sus cuentas contables.
![alt text](/capturas/e3CategoriasProductos.png)


5. Productos, con sus impuestos y proveedores
![alt text](/capturas/productos.png)
Problemas:
Al insertar los id de taxes y supplier, se me ponían los id externos, así que cambié el campo de referencia a id de la base de datos


## Ej 4
NUMERACIÓN Haz una captura de la lista de facturas de cliente donde se
vean los números F2026-0101 a F2026-0106 seguidos.
![alt text](/capturas/e4.png)

## Ej 5
FACTURAS capturas de la lista de facturas emitidas con los números seguidos, de una factura en PDF, de la factura con recargo de equivalencia, de la intracomunitaria, de la lista de facturas recibidas con sus referencias y de una con
retención.

### Facturas emitidas
![alt text](/capturas/e4.png)

### Factura PDF
![alt text](/capturas/e5pdf.png)

### Recargo Equivalencia
![alt text](/capturas/e5retencion.png)

### Intracomunitaria
![alt text](/capturas/e5intracomunitario.png)

### Facturas recibidas
![alt text](/capturas/e5facturasRecibidas.png)

### Factura Retención
![alt text](/capturas/e5facturaRetencion.png)


## Ej 6
EXPORTACIÓN Y VERIFICACIÓN completa la tabla en el README, guarda las exportaciones en datos/exportacion y haz una exportación para la gestoría solo con los campos necesarios.

 Modelo | Filas en la Hoja | Registros en Odoo | Diferencia y causa |
| :--- | :--- | :--- | :--- |
| Clientes | 8 | 8 | Son iguales, no hay diferencia de datos. |
| Proveedores | 5 | 5 | Son iguales, no hay diferencia de datos. |
| Personas de Contacto | 12 | 12 | Son iguales, no hay diferencia de datos. |
| Productos | 14 | 17 | 3 Filas de diferencia. Esto debido a que Odoo realiza 3 productos por defecto al iniciarlo. |
| Facturas Emitidas | 13 | 6 | 7 Filas de diferencia. Por cada producto de la factura, era una fila más en la hoja, sin embargo, Odoo junta estos datos en una sola fila de factura, no realiza más filas porque haya más productos. |
| Facturas Recibidas | 8 | 5 | 3 Filas de diferencia. Por cada producto de la factura, era una fila más en la hoja, sin embargo, Odoo junta estos datos en una sola fila de factura, no realiza más filas porque haya más productos. |

## Ej 7
MÓDULO ADICIONAL instálala, configúrala e introduce algún dato real del supuesto (por ejemplo, un proyecto de mantenimiento para un cliente, o los empleados de la tienda). Explica en el README por qué la elegiste frente a las otras.

### Documentación de los módulos

Project
https://www.odoo.com/documentation/19.0/es/applications/services/project.html

Funciones Básicas:
Creación de proyectos, tareas y asignaciones.

Funciones Enterprise:
Hojas de hora avanzadas y planificación.

<br>
Point of Sale

https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale.html

Funciones Básicas:
Venta, cobros y pedidos de productos, también tiene funciones de caja y devoluciones.

Funciones Enterprise:
Integraciones avanzadas específicas de ciertos sectores.

<br>
Employees

https://www.odoo.com/documentation/19.0/es/applications/hr/employees.html

Funciones Básicas:
Hojas de personal, departamentos y equipos.

Funciones Enterprise:
Funciones avanzadas, como firmas electrónicas, evaluaciones, etc.

### Opción Escogida (Employees-Empleados en español)
Me he decantado por esta opción porque siento que es un apartado fundamental en una empresa  y por tratar de ser más realista con el proyecto, de esta forma estableciendo los empleados de PargelaPlus de forma sencilla y rápida.

He implementado los empleados: Bob Esponja, Calamardo y Don Cangrejo. (Me dolía la cabeza no tenía imaginación para más en ese momento).
![alt text](/capturas/e7.png)

## Incidencias
 Fecha | Explicación | Problema | Solución |
| :--- | :--- | :--- | :--- |
| 20-11-2026 | Me confundí con el correo de entrada de odoo. | Pensaba que era el que se puso en el env | No hubo solución, empecé la base de datos desde 0. |
| 30-11-2026 | Datos duplicados | Resulta, que mientras importaba datos, estaba haciendo pruebas de importación y sin querer forcé ciertas columnas, las cuales a futuro resultarían ser duplicados | Borré las duplicaciones antes de realizar ninguna acción con estos duplicados. |
| 01-12-2026 | Servidores Odoo | Cuando trataba de buscar información sobre módulos nuevos para el ejercicio 7, dió la coincidencia de que los servidores de odoo estaban en mantenimiento, por lo que no pude informarme de los módulos cuando podía| Busqué las características por otros medios, como foros e IA, al final me acabé decantando por la opción de Employees porque es la que veía más urgente en una situación real (Aunque la IA me decía Projects) |

## Declaración del uso de IA
 La utilicé para ver los fallos al iniciar el odoo, esto con **chatgpt** en preguntas puntuales.<br>
 La utilicé para poder informarme de los módulos del ejercicio 7 mientras los servidores de Odoo estaban en mantenimiento.