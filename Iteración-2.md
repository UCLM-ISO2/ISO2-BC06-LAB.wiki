# Análisis y Requisitos
Para el caso de uso de registrarse en un evento, la precondición es tener registrados los horarios de todos los eventos
para así registrarse en cualquiera de ellos. No hay límite de eventos en los que un usuario se pueda registrar, pero un usuario
no se puede registrar en un evento que se solape con otro puesto que sólo se puede asistir a un evento a la vez.

Una vez el usuario elija la opción de registrarse en un evento, se abrirá un calendario en el que el usuario puede elegir un día 
concreto. Una vez elegido el día, se mostrará en pantalla una lista con los eventos disponibles en la que el usuario
tendrá las opciones de registrarse en cualquiera de ellos, anular un registro o volver al calendario. Si se eligen dos eventos que
se solapen entre sí, por pantalla aparecerá un aviso prohibiendo el registro y se volverá a la lista de eventos.

Diagrama de análisis:






![image](https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146239789/8425ff18-c377-4d41-a095-e2bc9cf7e425)





https://github.com/UCLM-ISO2/ISO2-BC06-LAB/issues/10

# Diseño

![image](https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/114430358/a930d0b2-a7a2-4e6d-9607-032b4a40fae7)

https://github.com/UCLM-ISO2/ISO2-BC06-LAB/issues/11

# Implementación

Interfaz:

<img width="268" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/f9b89bdd-e933-45a7-8b08-ff2ddc819a1a">
<img width="270" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/7535f51f-375c-4063-a2eb-abe9f4d1d1e2">

Domino:

<img width="272" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/b20af5ca-959d-46ab-a1b0-05b19cec870d">
<img width="333" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/d0d72701-f85b-42e2-b42d-ffe031abcff1">

https://github.com/UCLM-ISO2/ISO2-BC06-LAB/issues/12

# Pruebas

Interfaz:

<img width="670" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/ca9239e3-735e-4179-80b6-4d2cdc3d8f5a">
<img width="670" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/2b6c0aee-78b5-4587-a47f-6fb1f48e0d56">

Dominio:

<img width="789" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/440e619a-9d5d-44a2-9b8e-34a544a7c40e">
<img width="769" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/ffa26b86-e690-4b3f-a505-a5da931703b2">


https://github.com/UCLM-ISO2/ISO2-BC06-LAB/issues/13