Por la necesidad actual del mercado las empresas que disponen de un departamento de compras tienen la necesidad de los requerimientos de compras de los demás departamentos. Actualmente el proceso de solicitud de compras se conforma por formularios manuales que son introducidos por los diferentes departamentos de la empresa y entregados al encargado del departamento de compras esta es una situación muy incómoda ya que no se tiene control total de los documentos recibidos ni se tiene el estado de las solicitudes ni las fechas estimadas de entrega.
Se espera que esta solución eficientice el proceso de las solicitudes aplicando medidas de control supervisión y seguimiento, se entiende que este es un proceso estándar en todo negocio y que de gran utilidad.

Requerimientos Superficiales:

Botón encima del módulo de órdenes de compras para ir de acuerdo al flujo de compras.

En el menú “Compras - Proveedores” la opción “Solicitudes de Compras” debe ir encima de la opción “Orden de Compra”.

		
 
La pantalla del módulo de solicitud debe ser exactamente parecida al módulo de órdenes de compras para que la integridad sea transparente al usuario.

La interfaz gráfica  se construirá con el sceenpainter que provee el SBO y se tomara como base al modulo “Orden de Compra”

	


 Numeración automática de solicitudes que permite la creación de series adicionales según sea necesario (idéntico a todos los módulos del sistema).

Las series es donde se define múltiples numeraciones para un documento. En este caso lo utilizaremos para que cada departamento tenga su propia numeracion de documento.



Selección de proveedor del listado de Socios de NegociosBP (los tipo Proveedores únicamente).
Se realizara una búsqueda en la base de datos en donde se filtrara la información y solo se visualizaran los que son proveedores.



(Esta funcionalidad esta omitida)  Los precios deben venir automáticamente según la lista de precio seleccionada para ese proveedor en los datos maestros de socios de negocios.

El precio unitario del producto varía según la lista de precios que utilice el proveedor, *Se requiere que SAP maneje internamente el precio que refleja cada producto según el proveedor.
	Consulta: SELECT T3.[ItemCode], T3.[ItemName],  T2.[Price] FROM 		OCRD T0  INNER JOIN OPLN T1 ON T0.ListNum = T1.ListNum INNER 	JOIN ITM1 T2 ON T1.ListNum = T2.PriceList INNER JOIN OITM T3 ON 	T2.ItemCode = T3.ItemCode WHERE T0.[CardType]  = 'S' and T0.[CardCode]  =[%0]




 
Tener la capacidad de crear solicitudes de artículos o de servicio. En caso de artículos que liste los productos de los datos maestros de inventario (solo los productos marcados que sean de compras y no estén bloqueados) y se le introduzca cantidad y precio. Para servicio un texto para cometarios, una cuenta contable y el monto del servicio.

Para esta ocasión solo se le daría funcionalidad a los requerimientos de los artículos; 



 El Add-on debe poder generar una pantalla con la información de los últimos precios del producto seleccionado para ese proveedor (igual que el módulo de compras donde en la columna de precio se le da a Control+Tab).

Se debe indagar mas para gestionar la manera en la que SAP lo haga automáticamente.



Cada línea dentro de la solicitud de compras debe poder indicársele si lleva o no impuesto (código de impuesto).

El propósito con esto es que el usuario pueda saber que tipo de impuesto tiene el producto que solicita



 La solicitud debe tener un formato de impresión configurable para ser adaptado según las necesidades.

Los consultores que manejan crystal reports se encargaran del desarrollo de esta funcionalidad



Diferentes estados de la solicitud: Abierto, Abierto: Impreso, Cancelado, Cerrado.
	

 
Búsquedas de las solicitudes creadas por: Proveedor, Número de solicitud, Estado, etc.

De esta parte se entiende que se encargara el sistema.



Creación de solicitudes en cualquiera de las monedas definidas en la compañía. En caso de otra moneda diferente a pesos que traiga la tasa del día y que permita la modificación de esta tasa para esa solicitud, calculando los montos a pesos de igual manera según la tasa establecida. Por igual aunque se seleccione pesos guarde la información de la tasa de ese día en la solicitud para calcular los dólares.

Dentro de los recursos que tenemos para realizar esta operación esta un query para traer la tasa del día: “(SELECT T0.Rate  FROM ORTT T0 WHERE T0.Currency = 'USD' AND T0.RateDate = [Fecha])”



Aprobación de solicitudes lo cual generaría la cotización (cerrando la solicitud).

Esta es la función “Copy To” de los documentos, una vez se seleccione esta opción el modulo copiara la data al modulo de cotizacion.

