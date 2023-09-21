## Release
Para sacar una nueva versión del producto hay que seguir los siguientes pasos (para **hotfixes** ver las aclaraciones abajo).
1. Escribir los cambios más detallados tipo para devs [acá](https://github.com/Program-AR/pilas-bloques/blob/master/notasDeVersion.md) y los cambios de interfaz para la gente de a pie [en las novedades de wordpress como dice acá](https://github.com/Program-AR/pilas-bloques/wiki/Notas-de-versi%C3%B3n-para-el-sitio:-Gu%C3%ADa-de-formato) (en texto lindito y con gifs!) y **mandar los PRs**. Usar la fecha tentativa del deploy.
2. **Mergear** los PRs de las notas de versión y luego mergear `develop -> master` (para ser más ordenamos tiramos un PR y lo mergeamos al toque).
3. **Versionar package.json y taggear** desde master. Para eso usamos `npm run release:patch` (o el que corresponde) que resuelve ambas cosas. Es importante recordar que `npm run release` realiza el versionado a partir del **ultimo tag** en el repositorio. Si por esto surgen conflictos, como por ejemplo hay un ultimo tag "9.9.9" en pre-release y se quiere hacer el release de una version "1.10.0", entonces se puede hacer el release especificando el tag con `ember release --tag 1.10.0`.
 > Nota: El comando conviene realizarse con el origin clonado por ssh. ¿Por qué? Porque hace 2 push sucesivos, entonces pide user/pass 2 veces, y _el segundo prompt del nombre está escondido_, no se nota que te está pidiendo user y pass.
 > 
 > Si sucedió error, antes de pasar al siguiente punto asegurarse de que estén pusheados todos los commits.
4. Cuando Github Actions se encuentra con un tag nuevo, y los tests corren, **arma los ejecutables** y los sube a un [release de Github](https://github.com/Program-AR/pilas-bloques/releases) que está asociado a ese tag creado en el punto 2. Ver que se hayan subido los ejecutables al release luego de que corran las actions.
5. Agregar a **descripción** al release, siguiendo las anteriores.
6. **Mandar un mail** avisando al equipo de Program.ar para que nos ayuden a testear la app y que no hay problemas. La idea es que se descarguen desde releases y prueben la nueva versión en distintos Sistemas Operativos (Huayra, Mac, Windows) y que anden los nuevos features.
7. Luego de todo esto, no olvidar hacer un _merge_ de `master -> develop` para tener en develop toda la historia!

## Deploy Web
El deploy de la versión web se hace desde el sitio: https://github.com/Program-AR/pilas-engine-bloques-website. 
Es sencillamente correr `npm run release` (ver nota arriba respecto de SSH). Luego Github Actions empaquetará el sitio y lo dejará preparado para que desde el servidor se construya la nueva imagen de docker. (Esto último no es automático)

## Sobre hotfixes
Hacemos hotfixes cuando queremos hacer un cambio especifico rápido, como un fix de un bug importante. Por esto, nos salteamos partes de la burocracia del proceso de release y deploy al hacer un hotfix. En general: 
* El cambio del hotfix se hace directamente sobre **master**, no sobre develop.
* No importan las notas de version para la gente
* No se le envia un mail avisando al equipo de Program.ar para que prueben.
* Sigue siendo importante probar los instaladores en local!
