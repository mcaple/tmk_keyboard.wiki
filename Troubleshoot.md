# USB
## Linux: "device descriptor read/64, error -62"
`-62` means "Timer expired" according to [errno.h](http://www-numi.fnal.gov/offline_software/srt_public_context/WebDocs/Errors/unix_system_errors.html).

You will see this error in /var/log/kern.log when slow startup prevents USB enumeration process.
It is important to make control endpoint responsive to packets form host in early stage.

### LUFA solution
1) if `INTERRUPT_CONTROL_ENDPOINT` is defined you have to enable interrupt by `sei()` earlier as possible
2) otherwise `USB_USBTask()` should be called earlier and more frequently
