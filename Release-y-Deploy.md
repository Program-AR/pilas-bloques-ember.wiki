## Release
Para sacar una nueva versión del producto hay que seguir los siguientes pasos:
1. Escribir los cambios más detallados tipo para devs [acá](https://github.com/Program-AR/pilas-bloques/blob/master/notasDeVersion.md) y los cambios de interfaz para la gente de a pie [acá](https://github.com/Program-AR/pilas-engine-bloques-website/blob/master/app/templates/notas-de-version.hbs) (en texto lindito y con gifs!) y **mandar los PRs**. Usar la fecha tentativa del deploy.
2. Este punto es opcional. Crear un release **borrador** de la nueva versión desde [acá](https://github.com/Program-AR/pilas-bloques/releases), copiando la idea de los que están. (Atenti a no publicar un release de posta que le avisa a todos los pilasbloques del mundo que hay nueva versión XD). Travis al detectar un tag nuevo crea un release borrador, así que no hace falta técnicamente este punto.
3. **Mergear** los PRs de las notas de versión y luego mergear `develop -> master` (para ser más ordenamos tiramos un PR y lo mergeamos al toque).
4. **Crear el tag** de la nueva versión en el último commit de master. Para eso usamos `ember release`, ver las opciones el _Makefile_ del proyecto. 
 > Nota: El comando `ember release` conviene realizarse con el origin clonado por ssh. ¿Por qué? Porque hace 2 push sucesivos, entonces pide user/pass 2 veces, y _el segundo prompt del nombre está escondido_, no se nota que te está pidiendo user y pass.
 > 
 > Si sucedió error, antes de pasar al siguiente punto asegurarse de que estén pusheados todos los commits.
5. Pushear el tag `--tags` a github para que lo vea Travis. Cuando travis se encuentra con un tag nuevo, y los tests corren, **arma los ejecutables** y los sube a un release borrador que esté asociado a ese tag creado en el punto 2.
6. Ver que se hayan subido los ejecutables al _pre-release_ luego de que corra Travis. **Mandar un mail** avisando al equipo de Program.ar para que nos ayuden a testear la app y que no hay problemas.
7. Una vez que estamos seguros que la nueva versión está lista para distribuirse, destildar el check de pre-release para que se convierta en un **release _del posta_**. Esto hace que le salte una notificación de que hay una nueva versión para descargar a todos los que tengan Pilas Bloques instalado en el mundo!!
8. Luego de todo esto, no olvidar hacer un _merge_ de `master -> develop` para tener en develop toda la historia!

## Deploy Web
El deploy de la versión web se hace desde el sitio: https://github.com/Program-AR/pilas-engine-bloques-website. El proceso de deploy se explica en el [Makefile del proyecto](https://github.com/Program-AR/pilas-engine-bloques-website/blob/master/Makefile).