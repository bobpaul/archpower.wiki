|  Type    |  Note        |
|----------|:-------------:|
| SYS | NewWorld PowerMac / PowerBook / iBook |
| CPU | 604e [1], G3 [1], G4 |
| RAM | 256MB [2] |
| GPU | Nvidia, ATI Radeon, Matrox G200 |


[1] There are limitations since some packages have altivec enabled and thus will not function

[2] The installer will likely not be able to decompress the initramfs into RAM with less, an installed system can do with much less given enough swap and an optimized - read: much smaller - initramfs.