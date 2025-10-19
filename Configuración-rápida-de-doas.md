`doas` es una alternativa a `sudo` para elevar provilegios.

La configuración rápida sería:

1. Encontrar el archivo de configuración:

Generalmente se encuentra en:

**GNU+Linux:**

`/etc/doas.conf`

2. Dentro de éste tenemos que poner:

`permit :wheel`

Ojo, el usuario (ajeno a root obviamente) debe estar en el grupo wheel. Para añadirlo se usaría:

**En GNU+Linux:**

`usermod -aG wheel usuario`

También puede existir la posibilidad de que el grupo no haya sido creado, entonces:

`groupadd wheel`

### Referencias

https://wiki.gentoo.org/wiki/Doas

https://wiki.archlinux.org/title/Doas