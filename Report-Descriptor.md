On Linux     
-------- 

### lsusb
http://www.slashdev.ca/2010/05/08/get-usb-report-descriptor-with-linux/

    
### Usbhid-dump
https://github.com/DIGImend/usbhid-dump
             
To install on debian system
             
    $ sudo apt-get install usbutils
    $ sudo apt-get install hidrd

And dump descriptor and parse it

    $ sudo usbhid-dump -d046d -i0
    001:005:000:DESCRIPTOR         1468982571.405056
     05 01 09 02 A1 01 09 01 A1 00 05 09 19 01 29 08
     15 00 25 01 95 08 75 01 81 02 95 00 81 03 06 00
     FF 09 40 95 02 75 08 15 81 25 7F 81 02 05 01 09
     38 15 81 25 7F 75 08 95 01 81 06 09 30 09 31 16
     01 F8 26 FF 07 75 0C 95 02 81 06 C0 C0          
             
    $ sudo usbhid-dump -d046d -i0 |grep -v : | xxd -r -p | hidrd-convert -o spec
    Usage Page (Desktop),               ; Generic desktop controls (01h)
    Usage (Mouse),                      ; Mouse (02h, application collection)
    Collection (Application),
        Usage (Pointer),                ; Pointer (01h, physical collection)
        Collection (Physical),
            Usage Page (Button),        ; Button (09h)
            Usage Minimum (01h),
            Usage Maximum (08h),
            Logical Minimum (0),
            Logical Maximum (1),
            Report Count (8),
            Report Size (1),
            Input (Variable),
            Report Count (0),
            Input (Constant, Variable),
            Usage Page (FF00h),         ; FF00h, vendor-defined
            Usage (40h),
            Report Count (2),
    ...
 

On Windows
----------
Not tested.
- http://www.thesycon.de/eng/usb_descriptordumper.shtml
