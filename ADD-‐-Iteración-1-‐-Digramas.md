## Diagrama de modulos: 

<img width="790" height="1265" alt="image" src="https://github.com/user-attachments/assets/261255ec-2ffa-4447-92af-cbbde910f85c" />


La arquitectura se organiza en tres capas: el cliente, que proporciona las interfaces web y móvil; el servidor de aplicaciones, que concentra la lógica de negocio, las integraciones, la seguridad y el procesamiento asincrónico; y la capa de datos, que almacena la información en una base de datos independiente. El servidor se comunica con los servicios externos mediante APIs y con la base de datos mediante operaciones de lectura y escritura.

---

## Diagrama de componentes y conectores:

<img width="631" height="1584" alt="image" src="https://github.com/user-attachments/assets/8b6d5685-38d7-4c47-9e4d-e25ea2b747ad" />

En este diagrama, las flechas representan los conectores de comunicación. Las solicitudes entre el cliente y el servidor son sincrónicas, mientras que los eventos enviados al bus se procesan asincrónicamente.