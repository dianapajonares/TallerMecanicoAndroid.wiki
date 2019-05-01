## Descripcion del caso de uso

| **Nombre del Caso de Uso** | **Eliminar reparación**                                      |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Diana Laura Pajonares Trejo                                  |
| **Fecha de creación**      | 27 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador elimina una reparación de un automóvil determinado. |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador ha seleccionado un automóvil<br />- El administrador ha presionado “Reparaciones del automóvil”<br />- El administrador ha seleccionado una reparación<br />- El administrador se encuentra en la ventana “Consultar reparación” |
| **Flujo normal**           | 1. El sistema recupera y muestra los datos de la REPARACIÓN (Tipo de reparación, kilometraje, costo, descripción de la falla y descripción del mantenimiento) (EX 1)<br />2. El administrador presiona “Eliminar”<br />3. El sistema muestra mensaje “¿Desea eliminar esta reparación?”<br />4. El administrador presiona “Eliminar” (FA 1)<br />5. El sistema elimina la REPARACIÓN de la base de datos (EX 1)<br />6. El sistema muestra mensaje “Se ha eliminado la reparación correctamente” <br />7. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - Presiona Cancelar**<br />1. El administrador presiona “Cancelar”<br />2. El sistema muestra la pantalla “visualizar reparaciones”<br />3. Fin del caso de uso |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se elimina la reparación de la base de datos.                |

## Diagrama de Robustez

![Robustez - Eliminar Reparacion]()

## Diagrama de Secuencia
