## Discos virtuales

`qemu-img create -f qcow2 disk.qcow 10G`
Es preferible esta opción porque se le da formato.

`qemu-img create image.img 20G`

Para convertir discos de VirtualBox a discos de QEMU podemos usar el siguiente comando:

`qemu-img convert -f vdi -O qcow2 win10.vdi -p -S 512 win10.qcow2`

## Arquitecturas

Esto especifica la arquitectura de la máquina virtual.

`qemu-system-x86_64`
Arquitectura amd64 (64 bits).

`qemu-system-i386`
Arquitectura Intel de 32 bits.

`qemu-system-alpha`
Arquitectura ALPHA de 64 bits.

`qemu-system-arm`
Arquitectura arm de 32 bits.

`qemu-system-aarch64`
Arquitectura arm de 64 bits.

`qemu-system-ppc`
Arquitectura powerpc de 32 bits.

`qemu-system-ppc64`
Arquitectura powerpc de 64 bits.

`qemu-system-sparc`
Arquitectura SPARC. Ideal para Sun Solaris.

## Parámetros

### Memoria

`-m`
Éste parámetro indica la cantidad de memoria RAM que se utilizará.

Ejemplos:

`-m 512M`
`-m 1G`

### Núcleos e hilos

`-smp`
Cantidad de núcleos e hilos que se utilizarán.

Ejemplos:

`-smp 2`
`-smp 2, cores=1,threads=2`

### CD-ROM/DVD-R (virtual)

`-cdrom`
Indica la imagen que se emulará en una lectora de CD-ROM/DVD-R.

Ejemplos:

`-cdrom Ubuntu-16.04.iso`

### Discos duros (virtuales)

`-hda`
Indica el disco duro virtual.

Ejemplos:

`-hda image.qcow2`
`-hda image.img`

### Aceleración de gráficos

`-enable-kvm`
Habilita la virtualización por KVM.

`-vga virtio -display sdl,gl=on`
Habilita la aceleracion grafica.

`-vga virtio -display gtk,gl=on`
Habilita la aceleracion grafica pero usa gtk en vez de sdl.

### Redes

Para poder conectarse a la maquina virtual, por ejemplo por SSH, podemos usar el siguiente comando:

`-net user,hostfwd=tcp:127.0.0.1:4444-10.0.2.5:22`

Y para poder hacer SSH:

`ssh root@127.0.0.1 -p 4444`

### REFERENCIAS

https://wiki.ubuntu.com/ARM64/QEMU

https://wiki.archlinux.org/title/QEMU_(Espa%C3%B1ol)

https://wiki.qemu.org/Features/HelperNetworking

https://github.com/sej7278/virt-installs

https://askubuntu.com/questions/1486227/how-to-connect-via-ssh-to-different-qemu-instances