# Análisis y requisitos



El administrador del evento debe ser capaz de administrar las horas de cada uno de los eventos. No está condicionado por ningún requisito anterior.
Al administrador se le desplegarán las fechas disponibles, y una vez elegida la fecha se mostrará la lista de aulas junto con sus horas disponibles.
Después aparecerá un menú que permita al administrador añadir, editar, borrar y mostrar información sobre los horarios reservados. 
Para cada uno de los casos anteriores tendran diferente impacto sobre la infraestructura de la aplicacion, en el caso de añadir daremos la opcion a 
los usuarios de poder apuntarse al evento, en el caso de editar (sólo se pueden editar eventos previamente añadidos) se les informara por medio del correo electronico 
la modificacion del evento y si desean continuar apuntados al evento, y por ultimo en el caso de borrar evento, al igual que en el anterior se les comunicara por medio del
correo electronico junto con las causas por las que el evento será cancelado.
Una vez completado este caso de uso se podrá administrar la asistencia a los eventos.

https://github.com/UCLM-ISO2/ISO2-BC06-LAB/issues/2

# Diseño

![image](https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/114430358/40f6c83b-f04d-4fd8-a01c-20ba4e6bc64a)

https://github.com/UCLM-ISO2/ISO2-BC06-LAB/issues/4


# Implementación

- Capa de dominio
<img width="264" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/9ce85ff2-be43-4a71-a763-b3b7c5048855">
<img width="287" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/4e334c48-2519-4e34-8ce5-f8e258304e19">
<img width="129" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/56193771-2799-433a-911a-40161d892a1f">

- Capa de interfaz
<img width="351" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/9e687994-16f3-4bd4-89ba-a7fa3b2a07d7">
<img width="280" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/4b408229-5684-4329-b6b5-80079c038c9c">

- Capa de persistencia
<img width="250" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/ee0caffb-d6b6-4cd6-ae58-4bf85b104c78">


# Pruebas
* Capa de Dominio
<img width="737" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/65f3f8b9-5c24-4aa5-94e6-b79fd7f11f29">
<img width="682" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/589739f7-0678-4a28-9287-250f1859e1bc">
<img width="567" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/454e24c4-163b-4790-9f4c-b3e2da9ac695">

* Capa de Interfaz
<img width="459" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/c91892bd-ba96-4388-9afa-e4bca5037188">
<img width="400" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/abbe30dc-ad9d-4dc2-91a2-9f4d8f2555a9">

* Capa de Persistencia
<img width="465" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/121812801/253cffe3-abaa-43fa-9d65-8834d35ff63e">


https://github.com/UCLM-ISO2/ISO2-BC06-LAB/issues/5#event-11027468466
