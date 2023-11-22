# Análisis y Requisitos
Para el caso de uso de registrarse en un evento, la precondición es tener registrados los horarios de todos los eventos
para así registrarse en cualquiera de ellos. No hay límite de eventos en los que un usuario se pueda registrar, pero un usuario
no se puede registrar en un evento que se solape con otro puesto que sólo se puede asistir a un evento a la vez.

Una vez el usuario elija la opción de registrarse en un evento, se abrirá un calendario en el que el usuario puede elegir un día 
concreto. Una vez elegido el día, se mostrará en pantalla una lista con los eventos disponibles en la que el usuario
tendrá las opciones de registrarse en cualquiera de ellos, anular un registro o volver al calendario. Si se eligen dos eventos que
se solapen entre sí, por pantalla aparecerá un aviso prohibiendo el registro y se volverá a la lista de eventos.