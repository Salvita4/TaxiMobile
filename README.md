# TaxiMobile
Taxi mobile TDD
## Requerimientos
### Entrevista
Objetivo: Desarrollar un sistema para celulares para que los pasajeros de taxis puedan solicitar el taxi más cercano y saber su ubicación y demora en todo momento.
A continuación se transcribe parte de la entrevista realizada al experto en el dominio:
Product Owner (PO): ¿La idea es que el pasajero pueda llamar a una central sabiendo dónde está el taxi que va a pedir? ¿Cómo pide un taxi el pasajero?
Experto en el Dominio (ED): El pasajero debe ingresar a la aplicación, la cual activará el sistema de posicionamiento. El sistema detecta dónde está el pasajero y le muestra los 5 taxis más próximos a su ubicación, visualizados en un mapa, e informa ubicación, distancia y tiempo estimado. El pasajero selecciona el taxi deseado y esta acción envía una notificación a la central de taxis y al taxista a su celular. De esta forma ambos identifican el pedido de un móvil, y el taxista puede saber a dónde está el pasajero
PO: ¿Y cómo sabe el taxista quién es el pasajero?
ED: Cuando se instala la aplicación en el celular se pedirán los datos mínimos para registrarlo como usuario. Estos datos se pueden obtener de Facebook y el número de celular del mismo aparato donde se instala la aplicación.
PO: ¿Y los taxistas cómo trabajan con esta aplicación?
ED: Como taxista también es necesario instalar una aplicación en su celular. El taxista debe estar registrado en una central que haya contratado el servicio de taxi-mobile. Cuando instale la aplicación se solicitarán sus datos identificatorios como taxista y de su móvil (nro. de chapa), y la selección de la central a la que pertenece. La aplicación también utiliza el sistema de posicionamiento que tiene el teléfono, para poder informar en qué lugar se encuentra el taxista.
PO: ¿Si estoy entendiendo bien, tanto el pasajero como el taxista deben contar con un Smart Phone con sistema de posicionamiento para que la aplicación funcione?
ED: Así es, sino la aplicación no puede ubicar al taxi ni al pasajero.
PO: ¿Y una vez que el pasajero sube al taxi, cómo se indica que ya está en viaje?
ED: El taxista debe asentar esto en la aplicación con la opción correspondiente. De esta forma la central está al tanto de la situación. Igualmente, cuando el pasajero descienda el taxista debe indicarlo, para que el taxi quede libre en la aplicación, y se muestre a un próximo pasajero.
PO: ¿La aplicación sólo muestra taxis libres?
ED: A los pasajeros sí, en la central se pueden ver con distintos colores los taxis ocupados, los libres, los solicitados y los que están fuera de servicio. Pasando el mouse sobre el ícono del auto deben poder visualizarse los datos del viaje si el taxi está ocupado (hora de inicio y costo) y los datos del pasajero (nombre, apellido y número de teléfono celular). Si el taxi está solicitado, sólo se visualizarán los datos del pasajero.
PO: ¿Y la aplicación para la central también es mobile?
ED: No, debería ser una aplicación web. Y podrán utilizarse filtros por Barrio, por Estado y por chapa del taxi para visualizarlos en el mapa.
PO: ¿La idea es que la aplicación del pasajero y del taxista sean con touch screen?
ED: Los elementos centrales de la aplicación son el mapa y el taxi. Siempre a través de la selección del taxi se indicarán las acciones que quieren realizarse, como llamarlo, indicar que está ocupado, que está libre, tanto por parte del pasajero como del taxista.

### Paleta de colores
https://coolors.co/000000-303030-2f7025-fdb813-f8c90a-f80f0f-ffffff
<img width="1600" height="1200" alt="taximobile" src="https://github.com/user-attachments/assets/0b253bb7-4ea1-403e-aac7-95f350dfd59c" />

### User
<img width="845" height="625" alt="imagen" src="https://github.com/user-attachments/assets/d82523d0-376a-4980-8fa7-3ff3e7d99703" />
