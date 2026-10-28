## Diagrama de modulos: 

<img width="1398" height="1622" alt="mermaid-diagram (4)" src="https://github.com/user-attachments/assets/ae4a0c41-3e2b-40ce-9c0b-42fdbf31323d" />


### La arquitectura se organiza en tres capas: el cliente, que proporciona las interfaces web y móvil; el servidor de aplicaciones, que concentra la lógica de negocio, las integraciones, la seguridad y el procesamiento asincrónico; y la capa de datos, que almacena la información en una base de datos independiente. El servidor se comunica con los servicios externos mediante APIs y con la base de datos mediante operaciones de lectura y escritura.

---

## Diagrama de componentes y conectores:

<img width="996" height="1524" alt="Diagrama_de_modulos_iteracion_1" src="https://github.com/user-attachments/assets/69720882-dbb6-4fa0-821c-7cf7f01a5901" />

En este diagrama, las flechas representan los conectores de comunicación. Las solicitudes entre el cliente y el servidor son sincrónicas, mientras que los eventos enviados al bus se procesan asincrónicamente.