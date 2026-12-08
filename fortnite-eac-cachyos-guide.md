# Dual‑Boot Fortnite + EAC con CachyOS Secure Boot + GRUB para Arch Linux

## One‑shot EAC entry (GRUB → firmware → systemd‑boot)

- **Why not chainload?** Easy Anti‑Cheat da error 206 al encadenar desde GRUB. La única vía que acepta es que el firmware cargue directamente la entrada `Boot0006`.
- La entrada personalizada `Fortnite (CachyOS EAC) - reinicia en EAC` hace `bootnext 0006; reboot`. Al seleccionarla el equipo se reinicia una sola vez y entra al systemd‑boot firmado de CachyOS (EAC 301).
- Después el menú GRUB vuelve a aparecer; selecciona **Arch normal** o **Windows** como de costumbre.

## Kernel y Secure Boot

- `linux‑cachyos‑eac` (versión 7.3.7‑3‑cachyos‑eac en este equipo).
- Secure Boot **activo** con claves propias + Microsoft + CachyOS EAC CA (ver con `sbctl status`).
- **No uses** la entrada `Arch Linux, with Linux linux-cachyos-eac` para jugar; le faltan `lockdown=integrity` y `kexec_load_disabled=1`.

## Configuración gráfica Fortnite

### Modo Rendimiento (recomendado para iGPU Vega 8)

1. Ajustes → Vídeo → Modo de renderizado → **Rendimiento** → Aplicar.
2. Ajustes dentro de **Rendimiento**:
   - 3D Resolution: **100 %** (baja a 90 % / 80 % si no llega a 60 FPS).
   - Límite de FPS: **60**.
   - Distancia: **Media**.
   - Texturas & mallas: **Bajas**.
   - Sombras, efectos, postproceso: **Bajos**.
   - Césped: **Apagado**.
   - Motion Blur: **Apagado**.
   - VSync: **Off**.
   - Pantalla completa (si te deja).

### Modo DX12 respaldo (si el anterior no basta)

1. Ajustes → Vídeo → **DirectX 12** → Aplicar.
2. Ajustes:
   - 3D Resolution: **50 %**.
   - TSR Low → **TAA / FXAA** en el menú.
   - Vegetación: **Baja** (`sg.FoliageQuality=0`).
   - Césped: **Desactivado** (`bShowGrass=False`).
   - Distancia: **Media** (`sg.ViewDistanceQuality=1`).
   - Texturas: **Bajas** (`sg.TextureQuality=0`).
   - Sombras, efectos, postproceso: **Bajos**.

## Recuperación

- **Fallback:** Menú de arranque del portátil (F12/F11/Esc) → **CachyOS EAC (`Boot0006`)**.
- **GRUB roto:** `sudo cp grub.cfg.before‑bootnext‑*.* /boot/grub/grub.cfg && sudo grub-mkconfig -o /boot/grub/grub.cfg`.
- **INI Fortnite roto:** `cp /var/lib/arch-eac/Fortnite‑GameUserSettings.ini.before‑fix‑*.* .config/...`.
- **Windows no arranca:** Verificar `Boot0000`; nunca desactivar Secure Boot.

## Advertencias

- Esta guía usa **claves y kernel de CachyOS**; no es soporte oficial de Arch.
- Actualizaciones de CachyOS, Epic o firmware pueden romper la firma EAC; vuelve a firmar con `sbctl` si falla.
- **No publiques logs sin redactar**: contienen tokens de Epic, IDs de cuenta, IPs y rutas absolutas.
- **No desactives Secure Boot** para “probar”. Si lo haces, EAC dejará de funcionar.
- Los UUIDs y rutas `0006`, `Boot0006` son específicos de este ESP; no los hardcodees en una guía genérica. Usa placeholders y explica cómo encontrarlos con `efibootmgr -v`.

## Agradecimientos

- CachyOS por el kernel EAC y las claves de Secure Boot.
- La comunidad de r/linux_gaming y r/archlinux por los datos de GRUB/EFI.
- Secure‑Boot con claves propias + Microsoft + CachyOS EAC CA.

---

*Probado en: [[[TX16PRO]]], [[[Ryzen 7 5700U]]], [[[Fortnite 44.00]]], [[[kernel 7.3.7‑3‑cachyos‑eac]]], [[[GRUB 2.16]]], [[[systemd‑boot 262.2]]], [[[Secure Boot enabled]]].*