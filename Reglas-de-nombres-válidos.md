Aquí hay que describir una expresión regular para poder validar nombres válidos.

Por ahora, tenemos esta:
```
/([A-Z a-z ñ Ñ]){3,}/
```

Se puede probar en [regexr](https://regexr.com/5qb89) con algunos casos de prueba.

## Casos de prueba
```
# Pasan
Gas
ñel
Deku
uwu

# No pasan
Cb
M m
M  
.
..
~~~
```
