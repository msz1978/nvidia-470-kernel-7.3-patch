# nvidia-470 kernel 7.3 patch: remove `struct acpi_driver`

Patch dla sterownika **NVIDIA Tesla 470.256.02** (pakiet Debian/MX `nvidia-tesla-470`),
naprawiający budowę modułu DKMS na jądrze **Linux 7.3+** (np. `7.3.6-1-liquorix-amd64`).

## Problem

W kernelu 7.3 upstream usunął `struct acpi_driver`, `acpi_bus_register_driver()` i
`acpi_bus_unregister_driver()` (commit
[`541b293ab186`](https://github.com/torvalds/linux/commit/541b293ab186195855a3a8c5e015b6b3cf1a68b8)
„ACPI: bus: Eliminate struct acpi_driver"). W efekcie `nvidia/nv-acpi.c` nie kompiluje się:

```
nvidia/nv-acpi.c:79:21: error: variable 'nv_acpi_driver_template' has initializer but incomplete type
nvidia/nv-acpi.c:184:14: error: implicit declaration of function 'acpi_bus_register_driver'
Error! Bad return status for module build on kernel: 7.3.6-1-liquorix-amd64
```

## Co robi patch

- Cały kod używający `struct acpi_driver` jest owinięty w
  `#if LINUX_VERSION_CODE < KERNEL_VERSION(7, 3, 0)`.
- `nv_acpi_init()` / `nv_acpi_uninit()` dostają stub zwracający `0` na kernelach >= 7.3
  (zastępcze API — `platform_driver` — jest GPL-only, więc nie może być użyte w tym module).
- Pozostała obsługa ACPI (notify handlery przez `nv_install_notifier`, metody NVIF/WMMX/_PSR)
  działa bez zmian.

**Skutek uboczny:** przestaje działać obsługa hotkey/display-switch przez legacy ACPI video
driver — nie wpływa na podstawowe funkcje sterownika.

Adapted from RPMFusion `nvidia-390xx-kmod-0109-kernel-7.3-remove-struct-acpi_driver.patch`
(Nicolas Viéville), dostosowane do źródeł 470.256.02.

## Instalacja (Debian/MX, pakiet dkms nvidia-tesla-470)

```bash
sudo install -m644 0100-kernel-7.3-remove-struct-acpi_driver.patch \
    /usr/src/nvidia-tesla-470-470.256.02/patches/
sudo sed -i 's/conftest-prefer-arch-headers\.patch)/conftest-prefer-arch-headers.patch 0100-kernel-7.3-remove-struct-acpi_driver.patch)/' \
    /usr/src/nvidia-tesla-470-470.256.02/dkms.conf
sudo dkms build   -m nvidia-tesla-470 -v 470.256.02 -k $(uname -r)
sudo dkms install -m nvidia-tesla-470 -v 470.256.02 -k $(uname -r)
sudo update-initramfs -u -k $(uname -r)
```

Alternatywnie można zaaplikować patch bezpośrednio na źródła:

```bash
sudo patch -d /usr/src/nvidia-tesla-470-470.256.02 -p1 < 0100-kernel-7.3-remove-struct-acpi_driver.patch
```

## Status

Zweryfikowane: wszystkie 5 modułów (`nvidia`, `nvidia-modeset`, `nvidia-drm`,
`nvidia-uvm`, `nvidia-peermem`) budują się czysto na `7.3.6-1-liquorix-amd64`.
