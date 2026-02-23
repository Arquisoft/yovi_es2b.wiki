Tenemos que elegir entre MongoDB (base de datos no relacional) y PostreSQL (base de datos relacional)

## BENEFICIOS DE BBDD RELACIONALES
* Más robusta
* Experiencia previa (no en específico con PostgreSQL)
* Integridad
* Tenemos modelos

## BENEFICIOS DE MONGODB
* Más sencilla de montar como servidor
* Orientada a JSON (aunque PosgreSQL también soporta)
* Más fácil de aprender desde 0


Hemos decidido usar MongoDB, por lo que tendremos que una serie de consecuencias:
- Todos debemos aprender a usar la base de datos desde 0, ya que ninguno lo ha usado
- Al ser no relacional, hay que tener en cuenta que tenemos que asegurarnos de la integridad (sin repeticiones, estados invalidos, ...) manualmente, y no automáticamente