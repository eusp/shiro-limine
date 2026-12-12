# Shiro Limine

Tema visual para equipos que arrancan con Limine. [Shiro Theme](https://github.com/eusp/shiro-theme) genera el fondo y la paleta que se aplican al menú.

> Revisión del documento: **1** · Fecha: **2026-12-11** · Base de código: [`5c5bd99`](https://github.com/eusp/shiro-limine/commit/5c5bd9951f21590087f7fdae1df710d31e31c44a)

## Aplicar el tema

Confirma primero que Limine es el cargador que usa tu instalación y localiza su `limine.conf` activo. Para GRUB, consulta [Shiro GRUB](https://github.com/eusp/shiro-grub). Esta guía supone que Shiro Theme y Shiro Limine están instalados en `~/.config/shiro-theme` y `~/.config/shiro-limine`, respectivamente.

Si tu configuración tiene un checksum registrado para Secure Boot, sigue antes el procedimiento de tu distribución. El generador se omite si encuentra `ENABLE_ENROLL_LIMINE_CONFIG=yes` en `/etc/default/limine`. La integridad depende del archivo que usa el binario EFI. Consulta la [guía de Secure Boot de CachyOS](https://wiki.cachyos.org/configuration/secure_boot_setup/) y el [manual de Limine](https://github.com/Limine-Bootloader/Limine/blob/v12.x/USAGE.md).

Tras comprobar la ruta activa y respaldarla, ejecuta solo el generador de Limine desde un checkout de Shiro Theme que hayas revisado:

```bash
sudo node ~/.config/shiro-theme/builders/limine.js
```

## Qué modifica

- Busca `limine.conf` en ubicaciones habituales de la partición de arranque, como `/boot`, `/efi` y `/boot/efi`. El generador admite `LIMINE_CONF` para indicar una ruta explícita.
- Copia el fondo junto a la configuración, en `shiro-limine/background.png`.
- Inserta o reemplaza el bloque marcado como `shiro-limine` y comenta las opciones visuales de la distribución que entran en conflicto.
- Conserva `limine.conf.bak` antes de cada aplicación y `limine.conf.shiro-orig` antes de la primera.

## Personalización y recuperación

`background.png` y `theme.conf` son archivos generados desde la [paleta activa de Shiro Theme](https://github.com/eusp/shiro-theme/blob/main/manual/02-temas.md). El generador controla el fondo, el texto de marca y los colores del menú. Para retirarlo, compara la configuración activa con el respaldo y preserva cualquier entrada de arranque o ajuste agregado después. Si el archivo está protegido con un checksum, sigue el procedimiento de tu distribución para guardar una configuración válida antes de reiniciar.
