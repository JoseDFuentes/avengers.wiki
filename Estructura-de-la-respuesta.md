La respuesta para todas las APIs tiene la misma estructura para todas las solicitudes. La estructura es válida si la respuesta de la operación es *200 OK*

## Estructura de respuesta

**$id:** es un atributo generado automáticamente por los servicios de Dynamics 365 Finance and Operations no tiene relación con el servicio o la solicitud.

**Operation:** Es la descripción de la operación a la cual se le hizo la solicitud.

**LogId:** Es un identificador generado para poder tener una referencia entre la respuesta obtenida y la bitácora de integraciones en la aplicación en Dynamics 365

**Result:** Es un valor booleano (true o false) que indica si la operación se realizó con éxito.

**Messages:** es un listado de textos que se devolverá si existieran mensajes de validación o mensajes de control de excepciones. En general si la operación fue exitosa (true) el listado no contendrá ningún mensaje, sin embargo es posible que exista alguna advertencia no bloqueante que pudiera generar alguna entrada del mensaje.


##Ejemplo de respuesta con excepciones.

```
{
    "$id": "1",
    "Operation": "Devolución orden de compra",
    "LogID": "{64B6A53C-CFE6-4F85-BB5B-74CF4693CBFA}",
    "Result": false,
    "Messages": [
        "La referencia de devolucion 000241DbT3 para la orden de compra 000241, ya fue usada en la orden 000311",
        "La actualización fue cancelada"
    ]
}
```

##Ejemplo de respuesta correcta


```
{
    "$id": "1",
    "Operation": "Devolución orden de compra",
    "LogID": "{7E2BD405-4C8E-42CD-B3C2-C87D4A261775}",
    "Result": true,
    "Messages": []
}
```