## TMK impl.
Seems that it should read data line at ~~rising~~ falling edge of clock accroding to TechRef schematic and waveforms, but this code reads at falling edge(or low level).

### TODO
- Configuring interrupt at rising edge of clock line and `wait_clock_lo(20);` doesn't seem to be reasonable.
- else clause cannot be reached.
- start/stop bit may be handled tricky to work with weird XT keyboards like Zenith.

### IBM XT and Zenith/Leading Edge(without start bit)
To distinguish the two variants of protocol it reads data line at the first falling edge and IBM XT if data is low and otherwise Zenith/Leading Edge.

#### IBM XT protocol
Reading at falling egdes:
```
first edge(0), start(1), bit0, bit1, bit2, bit3, bit4, bit5, bit6, bit7
```

#### Zenith protocol
Reading at falling edges:
```
first edge(1), bit0, bit1, bit2, bit3, bit4, bit5, bit6, bit7
```

### code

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
### PC/XT Technical Reference:
http://www.reenigne.org/crtc/PC-XT.pdf

- pp.146  keyboard interface on system board schematic
- pp.148  keyboard schematic
- pp.83   Keyboard interface Block Diagram(FF and clock connection is probably incorrect)

http://www.minuszerodegrees.net/manuals/IBM_5150_Technical_Reference_6322507_APR84.pdf

- pp.64  Block diagram

http://bitsavers.org/pdf/ibm/pc/xt/

### Code Set 1
http://www.computer-engineering.org/ps2keyboard/scancodes1.html

### XT protocol:
https://www.cs.cmu.edu/~jmcm/info/key2.txt
Description of signal handling is different from what schematics of Tech Ref depict.

### PC/XT wave form:
http://www.kbdbabel.org/signaling/kbd_signaling_pcxt.png

### XT Zenith Z-150:
https://deskthority.net/keyboards-f2/xt-zenith-z-150-converter-t12972-30.html

### Leading edge DC-2014:
https://geekhack.org/index.php?topic=17458.msg701240#msg701240

### IBM Model F XT wave form:
https://geekhack.org/index.php?topic=62168.msg1469706#msg1469706

### waveform
From this post it seems like IBM XT keyboard sends 10th clock for stop bit(0/low).

https://geekhack.org/index.php?topic=87633.msg2367619#msg2367619




## Waveforms
### kbdbabel.org
![](http://www.kbdbabel.org/signaling/kbd_signaling_pcxt.png)

### IBM PC XT and Lynk 122 Key terminal(LX-122-US)
![](https://i.imgur.com/AS3oAIU.png)

This shows "Q"(0x10).

https://geekhack.org/index.php?topic=62168.msg1469706#msg1469706

### Unknown without start bit
![](https://i.imgur.com/7t2zfnI.png)

No startbit. This shows "A"(0x1E) on left and "S"(0x1F) on right.

https://geekhack.org/index.php?topic=17458.msg2564783#msg2564783

### Leading Edge DC-2014
![](https://i.imgur.com/ri9WCn3.png)

This shows released "Z"(0xAC).


## Problematic Keyboards
### Zenith Z-150
- https://github.com/tmk/tmk_keyboard/pull/437
- https://github.com/namato/tmk_z150

![](http://i.imgur.com/9EaWXlh.png)

No stop bit?

# Interface
### TechRef 84
![](https://i.imgur.com/Hys1DVZl.png?1)





### LS175 D Flip-Flop
D inputs is stored during the LOW to HIGH clock transition.

http://www.uni-kl.de/elektronik-lager/417744

With two flip-flops clock signal gets synchronized and inverse, this gives positive-edge on CLK pin of shift register at falling edge of clock signal from keyboard.

Two clock domains synchronization. Clock signal from keyboard and XT system internal clock.

https://www.eetimes.com/document.asp?doc_id=1276114


### S74 Positive-edge D Flip-Flop
http://www.ti.com/lit/ds/symlink/sn74ls74a.pdf

### 8-bit Shift Register
https://www.unicornelectronics.com/ftp/Data%20Sheets/74ls322.pdf


# Soarer's converter
https://geekhack.org/index.php?topic=17458.0

- Lynk 122 Key terminal keyboard doesn't work with the latest firmware, use version 1.03 instead.
https://geekhack.org/index.php?topic=62168.msg1490354#msg1490354