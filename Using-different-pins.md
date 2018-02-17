It is possible but not trivial to use different pins than the ones listed in the instructions for your converter. It requires editing ``config.h`` to 

1. set the correct port/pin number
2. set the correct interrupt


## Pins && ports

The way pins are labelled on the physical board and referenced in software often differs. On the board pins are often simply numbered sequentially. Internally, however, each pin corresponds to a single bit in an (8-bit) byte. Since there are usually more than 8 pins on a board, unique identification of a pin requires the bit number as well as the  port (=byte). This is why these lines appear in the ``config.h``:

    /* Pin configuration */
    #define IBM4704_CLOCK_PORT  PORTD
    #define IBM4704_CLOCK_PIN   PIND
    #define IBM4704_CLOCK_DDR   DDRD
    #define IBM4704_CLOCK_BIT   1
    #define IBM4704_DATA_PORT   PORTD
    #define IBM4704_DATA_PIN    PIND
    #define IBM4704_DATA_DDR    DDRD
    #define IBM4704_DATA_BIT    0

In this case the port (byte) is ``D`` and the bit numbers are ``0`` and ``1``. If I for example wanted to use pins D10 and D11 on an arduino micro or a leonardo (which doesn't work, but I'll come to that) I would have to use port ``B`` and bits ``6`` and ``7``.

Unfortunately there doesn't seem to be a straightforward correspondence between pin labels and port/number, so you would have to find the pinout for your board to be sure (which usually isn't that hard to find, however).

## Interrupts

Finding and setting the correct port and pin is, however, only the first step required to make this work. 

Instead of checking the signal on a pin in regular intervals the firmware can ask to be told as soon as the signal changes in a pre-defined way. This is called an interrupt. There are different types of interrupts but the ones relevant here are called 'external interrupt'. Each board defines a certain number of external interrupts for some (but not all!) of its pins. The converter uses the external interrupt of the pin connected to CLOCK to be notified of a rising signal. The functions that do so are conveniently defined in ``config.h``:

    /* Pin interrupt on rising edge of clock */
    #define IBM4704_INT_INIT()  do { EICRA |= ((1<<ISC11)|(1<<ISC10)); } while (0)
    #define IBM4704_INT_ON()    do { EIFR |= (1<<INTF1); EIMSK |= (1<<INT1); } while (0)
    #define IBM4704_INT_OFF()   do { EIMSK &= ~(1<<INT1); } while (0)
    #define IBM4704_INT_VECT    INT1_vect

If you want to use a different pin for CLOCK you have to replace all occurrences of ``1`` in the macro names on the right hand side (except for the last ``1`` in ``ISC11``) with the number of your interrupt. 

Again, the way to find interrupt numbers would be to look up the pinout of your board. Note also that only some pins have external interrupts associated with them (on the leonardo for example pins 10 and 11 have pin change but not external interrupts, which is the reason why the example I gave above wouldn't work) and that higher number interrupts might work slightly differently. More information [here](http://medesign.seas.upenn.edu/index.php/Guides/MaEvArM-pcint).