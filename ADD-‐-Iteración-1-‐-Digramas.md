## Diagrama de modulos: 

<img width="3608" height="350" alt="mermaid-diagram (3)" src="https://github.com/user-attachments/assets/823fb3e8-fd46-45ec-b7eb-169f5c46eb2c" /><br>

### Este diagrama se divide en dos partes principales:  
El cliente, que incluye la interfaz web y la aplicación móvil para que los usuarios consulten y gestionen sus viajes, y el servidor, que contiene la API para atender las solicitudes, el módulo de gestión de viajes y reservas, la integración con servicios externos, el procesamiento asincrónico de tareas en segundo plano, la persistencia de datos y la seguridad y el control de acceso.  
Además, el servidor se comunica con proveedores turísticos, servicios de correo electrónico y redes sociales para obtener información y actualizar las reservas.

---

## Diagrama de componentes y conectores:

<img width="996" height="1524" alt="Diagrama_de_modulos_iteracion_1" src="https://github.com/user-attachments/assets/69720882-dbb6-4fa0-821c-7cf7f01a5901" />

En este diagrama, las flechas representan los conectores de comunicación. Las solicitudes entre el cliente y el servidor son sincrónicas, mientras que los eventos enviados al bus se procesan asincrónicamente.