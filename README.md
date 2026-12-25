# Velax Space

Independent AI operating system, shipped as bootable GPT disk images.

| Edition | Image | Models / network |
|---|---|---|
| China Edition | `velax.space` | China-hosted models, mainland networks |
| Global Edition | `i_velax.space` | US-hosted models, global networks |

Both images are 1,915,765,248 bytes, x86 / RTX terminals, Android app compatibility
(experimental — verified under QEMU only).

## Download

See [Releases](https://github.com/jahchiang-del/velax-space/releases). Verify SHA-256 before
writing; the **Velax Space Console** in the Microsoft Store does the download and the hash check.

## Write to a USB drive

Rufus (DD mode) or balenaEtcher. The image holds an EFI system partition plus model and help
partitions, so choose "DD image" when Rufus asks.

## Legal

Images are provided as-is for evaluation. The Console app is licensed separately from the OS images.