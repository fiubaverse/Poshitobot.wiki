Funcionamiento del Bot

# Standalone
Cuando una persona quiere entrar a FIUBAVerse, se tiene que poner a hablar con el bot. Esto es lo que pasa:

1. Hablarle al bot fiubaverse
2. Chequea inicialmente que tengas un nombre y alias que cumpla con las [[Reglas de nombres válidos]]
Si el nombre es válido, te pide tu mail fiuba. Si no, te pone al tanto
3. Le decis tu email fiuba
4. Te manda un mail con un link de activación
5. Al hacer click el link, pone tu telegram id en la lista de usuarios habilitados, ¿junto con el mail? Asumo que no vamos a almacenar el mail, sino un hash.
(Si el mail ya estaba en uso, se banea al usuario anterior de todos los grupos fiubaverse, y se toma como valido el nuevo).

Una vez validado, el bot te brinda todos los links de acceso a los grupos con un bonito menu navegable.
.

# Como admin de grupos
## Verificación de nombres válidos
En cada mensaje que se manda, el bot verifica que el nombre de usuario sea válido.
Si se detecta un nombre que no cumple con las [[Reglas de nombres válidos]], el bot contesta el mensaje con una advertencia y le da un tiempo de 1h para proceder al ban.

#### Chequeo cíclico
Opcionalmente, o adicionalmente, el bot puede hacer un chequeo de todos los usuarios de un grupo. Y en caso de encontrar un nombre que no cumpla con las reglas, le manda un mensaje (por el grupo) avisando de tal situación, y la advertencia.

## Ban
### Baneo global
Un admin puede banear globalmente a un usuario de telegram de todos los grupos del fiubaverse. Ejemplo:
```/fiuban @Rafa Actividad deshonesta``` 

Adicionalmente el hash del mail se marca como baneado y no se permite utilizar nuevamente en fiubaverse para registrar una cuenta.

### Baneo temporal
Respondiendo un mensaje con el comando ``/ban <tiempo> <motivo>`` se banea el usuario del grupo actual, durante un cierto tiempo.


