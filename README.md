# Preentrega 4 — Manager de Depósito

**Lucas Ariel Barros · Automatización con IA Avanzado**

El workflow de n8n integra Gmail, Slack y HubSpot para procesar consultas de depósito y dejar la respuesta lista para revisión humana.

## Cómo funciona

1. **Gmail** recibe la consulta. El flujo filtra correos automáticos y prepara el remitente y el texto para el agente.
2. **El Manager de Depósito** identifica la intención y deriva la consulta al worker correspondiente. Para una consulta de estado, el worker busca el pedido por su ID.
3. **Gmail y Slack** gestionan la revisión. n8n crea un borrador en Gmail y publica un aviso en `#deposito-pruebas`. El envío del correo queda a cargo de quien revisa el borrador.
4. **HubSpot** busca el contacto por correo. Cuando encuentra un ID, continúa por la rama verdadera. La rama falsa conecta con el nodo de creación o actualización del contacto.

## Evidencias de funcionamiento

La prueba integrada se ejecutó manualmente en n8n con datos de entrada fijados en el **Gmail Trigger**. La consulta pedía el estado del pedido **PED-0001**. Las capturas muestran los resultados en las aplicaciones conectadas.

### 1. Ejecución en n8n

El flujo recibió el dato de prueba por la entrada de Gmail y finalizó correctamente.

![Ejecución exitosa del workflow con entrada de prueba fijada](evidencias/01-n8n-ejecucion.png)

### 2. Borrador en Gmail

El borrador muestra que el pedido **PED-0001**, correspondiente a una llave ajustable de 12 pulgadas, está **Pendiente**.

![Borrador de respuesta con el estado del pedido PED-0001](evidencias/02-gmail-borrador.png)

### 3. Aviso en Slack

El canal **#deposito-pruebas** recibió el aviso para revisar el borrador en Gmail.

![Aviso de revisión publicado en el canal deposito-pruebas](evidencias/03-slack-aviso.png)

### 4. Contacto existente en HubSpot

La búsqueda encontró un contacto y el nodo **¿Existe el contacto?** devolvió un ítem por **True Branch**. En esta prueba, la rama de alta quedó sin ítems. La creación de un contacto nuevo queda como caso de prueba adicional.

![Resultado del nodo de existencia de contacto con un ítem en la rama verdadera](evidencias/04-hubspot-contacto.png)
