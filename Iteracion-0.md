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

![image](https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/114430358/fb47c06d-0390-4859-a38f-9466026bd096)

# Implementación

- Capa de dominio
<img width="264" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/9ce85ff2-be43-4a71-a763-b3b7c5048855">
<img width="277" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/269b2ca6-08c1-4a59-bd46-19de9feaca64">
<img width="290" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/fdcb5e13-3418-4d2b-97e5-106d2b359441">
<img width="270" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/4ec09845-63eb-42cc-bc66-b94ad6b0b51d">
<img width="287" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/4e334c48-2519-4e34-8ce5-f8e258304e19">
<img width="332" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/569a72c9-fbf9-4cb8-a9a6-3eae5d19fbd7">
<img width="129" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/56193771-2799-433a-911a-40161d892a1f">

- Capa de presentación
<img width="351" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/9e687994-16f3-4bd4-89ba-a7fa3b2a07d7">
<img width="266" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/629b2bc4-de81-40ae-a3c2-199f7f70fe4e">
<img width="280" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/4b408229-5684-4329-b6b5-80079c038c9c">
<img width="266" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/05868421-aa74-4fb1-99ae-9a1c11a44c0f">

- Capa de persistencia
<img width="268" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/a36036a7-e71b-4672-8616-ae024d220b5c">
<img width="252" alt="image" src="https://github.com/UCLM-ISO2/ISO2-BC06-LAB/assets/146855794/7f51d5a1-1503-4296-97ea-bd278413f92d">

