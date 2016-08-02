
On the BeagleBone with a 4.4 kernel:

First some setup required for the TI PRU support package makefiles:

`mkdir /usr/share/ti/cgt-pru/bin`

`cd /usr/share/ti/cgt-pru/bin`

`ln -s /usr/bin/clpru clpru`

`echo -e "\nexport PRU_CGT=/usr/share/ti/cgt-pru\n" >> ~/.bashrc`

`. ~/.bashrc`

Now clone the TI PRU support package:

`cd`

`git clone git://git.ti.com/pru-software-support-package/pru-software-support-package.git`

To build an example package:

`cd pru-software-support-package/examples/am335x/PRU_RPMsg_Echo_Interrupt0`

`make`

`cp gen/PRU_RPMsg_Echo_Interrupt0.out /lib/firmware/am335x-pru0-fw`

To load pru_rproc driver, which attempts to load /lib/firmware/am335x-pru0-fw to PRU 0 and /lib/firmware/am335x-pru1-fw to PRU 1:

`modprobe pru_rproc`

You can try the test code:
`echo "Hello, World!" > /dev/rpmsg_pru30 && cat /dev/rpmsg_pru30`

If all goes well, you should see "Hello, World!" echoed back from the PRU.

To unload:
`modprobe -r pru_rproc`