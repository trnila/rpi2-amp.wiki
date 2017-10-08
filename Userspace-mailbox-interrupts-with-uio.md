## Requirements
- [patched irq-bcm2836 controller.](https://github.com/trnila/linux/blob/rpi2-freertos/drivers/irqchip/irq-bcm2836.c)

- setup uio devices for each mailbox and core
```
 user_io@0 {
        compatible = "mailbox,generic-uio,ui_pdrv";
        status = "okay";
        interrupt-parent = <&local_intc>;
        interrupts = <10>;
    };
```
| irq | core | mailbox  |
| --- |:----:| --------:|
| 10  | 0    |   1      |
| 11  | 0    |   2      |
| 12  | 0    |   3      |
| 13  | 1    |   1      |
| 14  | 1    |   2      |
| 15  | 1    |   3      |
| 16  | 2    |   1      |
| 17  | 2    |   2      |
| 18  | 2    |   3      |
| 19  | 3    |   1      |
| 20  | 3    |   2      |
| 21  | 3    |   3      |

_Note: mailbox 0 is already used by Linux for each core_

- add `uio_pdrv_genirq.of_id=mailbox,generic-uio,ui_pdrv` to */boot/cmdline.txt*