## TMK impl.
Seems that it should read data line at ~~rising~~ falling edge of clock accroding to TechRef schematic and waveforms, but this code reads at falling edge(or low level).

- Configuring interrupt at rising edge of clock line and `wait_clock_lo(20);` doesn't seem to be reasonable.
- else clause cannot be reached.
- start/stop bit may be handled tricky to work with weird XT keyboards like Zenith.

```
#define XT_INT_INIT()  do {    \
    EICRA |= ((1<<ISC11) |      \
              (0<<ISC10));      \
} while (0)
```
https://github.com/tmk/tmk_keyboard/blob/a9bce90c6090803a728592ae7ea563e2f3286e38/converter/xt_usb/config.h#L58-L60


```
ISR(XT_INT_VECT)
{
    static uint8_t state = 0;
    static uint8_t data = 0;

    if (state == 0) {
        if (data_in())
            state++;
    } else if (state >= 1 && state <= 8) {
        wait_clock_lo(20);
        data >>= 1;
        if (data_in())
            data |= 0x80;
        if (state == 8)
            goto END;
        state++;
    } else {
        goto DONE;
    }
    goto RETURN;
END:
    pbuf_enqueue(data);
DONE:
    state = 0;
    data = 0;
RETURN:
    return;
}
```
https://github.com/tmk/tmk_keyboard/blob/a9bce90c6090803a728592ae7ea563e2f3286e38/tmk_core/protocol/xt_interrupt.c#L67-L94




## Resource
### Technical Reference
http://bitsavers.org/pdf/ibm/pc/xt/

http://www.reenigne.org/crtc/PC-XT.pdf

### others
https://www.cs.cmu.edu/~jmcm/info/key2.txt

https://deskthority.net/keyboards-f2/xt-zenith-z-150-converter-t12972-30.html#p354189

https://geekhack.org/index.php?topic=62168.msg1469706#msg1469706


## Waveforms
### kbdbabel.org
![](http://www.kbdbabel.org/signaling/kbd_signaling_pcxt.png)

### IBM PC XT and Lynk 122 Key terminal(LX-122-US)
![](https://i.imgur.com/AS3oAIU.png)

https://geekhack.org/index.php?topic=62168.msg1469706#msg1469706

## Problematic Keyboards
### Zenith Z-150
- https://github.com/tmk/tmk_keyboard/pull/437
- https://github.com/namato/tmk_z150

![](http://i.imgur.com/9EaWXlh.png)

No stop bit?

## Interface
### TechRef 84
![](https://i.imgur.com/Hys1DVZl.png?1)

- With LS175 flip-flops clock signal gets inverse?

Seems that this block diagram is not correct, refer to schematic above.

https://i.imgur.com/pMby5vNl.png

### LS175 D Flip-Flop
D inputs is stored during the LOW to HIGH clock transition

http://www.uni-kl.de/elektronik-lager/417744

### S74 Positive-edge D Flip-Flop
http://www.ti.com/lit/ds/symlink/sn74ls74a.pdf

### 8-bit Shift Register
https://www.unicornelectronics.com/ftp/Data%20Sheets/74ls322.pdf
