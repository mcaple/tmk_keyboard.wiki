# how PS/2 scan code mapped in TMK
With PS/2 scan code or Code Set 2 some key can be multi-bitye code like PrintScreen while most of others are one-byte.
In TMK firmware the multi-byte PS/2 scan codes are translated into TMK specific one-byte code internally used to simplify process of them. One-byte PS/2 scan codes(0x00-7F) are mapped to themselves in TMK interanl code area(0x00-7F) without translation. Basically two-byte E0-prifixed scan codes(Up key for example) are mapped into the latter half of TMK internal code area(0x80-FF) simply which is not used as original PS/2 scan code. And as you described, PrintScreen scan code is mapped to 0xFC exceptioanlly,  for example. This translation happens in matrix.c.

You can refer this about the translation.
https://github.com/tmk/tmk_keyboard/blob/master/converter/ps2_usb/matrix.c#L144-L383

This explains for some exceptional keys including PrintScreen.
https://github.com/tmk/tmk_keyboard/blob/master/converter/ps2_usb/matrix.c#L81-L143