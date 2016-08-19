#DSM2 RC Radio

##Basic Operation
DSM2 and DSMX are common standards for remote control plane and car radios. Typically, a receiver outputs pulse width modulated signals to individual servos or ESCs over separate servo connectors. Commonly a satellite-receiver is mounted on the outside of an RC plane to provide better signal strength and sends the same information as a serial packet over a 3-pin wire. These receivers have nothing to do with satellites but instead are named due to their remote mounting away from the standard receiver.

The Robotics Cape supports direct connection of satellite receivers as well as binding to transmitters without the need for a standard receiver and bind plug as is traditionally used. The software has been tested with Orange brand DSM2 receivers, as well as Spektrum and JR brand DSMx receivers. The balance, fly, and drive example programs implement this functionality along with the below example programs.

Calling initialize_dsm2() starts a background thread that monitors the UART4 serial channel connected to the 3-pin DSM2 plug. When new data is available, is_new_dsm2_data() will return 1. The data sent by the transmitter is essentially a sequence of pulse widths for each channel in units of microseconds. These widths are available with the get_dsm2_ch_raw() function. The channel argument is an integer from 1 to 9 as we support up to 9-channel radios. It is likely that a normalized value from -1 to 1 corresponding to the range of joystick motion is more useful to you. For this, call get_dsm2_ch_normalized. Note that you may have to run the calibrate_dsm2 example discussed below for these values to be accurate. Finally, get_dsm2_frame_rate will return 11 or 22 to indicate if your transmitter is transmitting at 11ms or 22ms intervals.

`int initialize_dsm2();`

`float get_dsm2_ch_normalized(int channel);`

`int get_dsm2_ch_raw(int channel);`

`int is_new_dsm2_data();`

`int get_dsm2_frame_rate();`

###Example Program: test_dsm2
***


A bare-bones example test_dsm2 is installed with the Robotics Cape installer package for quick testing of the radio function. Call this from the command line anywhere with a satellite receiver connected. Make sure the receiver's LED is on indicating it's successfully communicating with a bound transmitter.

Here is the main loop from the test_dsm2 example. This is the basic method you can copy to your own program.

`while(get_state()!=EXITING){`

  `if(is_new_dsm2_data()){	`

    `printf("\r");// keep printing on same line`
	
    `// print framerate`

    `printf("   %dms    ", get_dsm2_frame_rate());`
		
    `//print all channels`

    `for(i=0;i<RC_CHANNELS;i++){`

      `printf("% 0.2f  ", get_dsm2_ch_normalized(i+1));`

    `}`

    `fflush(stdout);`

  `}`

  `else{`

    `printf("\rNo New Radio Packets ");`

  `}`

  `fflush(stdout);`

  `usleep(25000);`

`}`

###Example Program: bind_dsm2
***

In the old days of 27MHz and 75Mhz radios with crystals, it was easy to accidentally transmit on someone else's frequency and crash their car or plane. DSM2 and DSMX standards instead use a binding process to pair as many receivers as you like to a single transmitter. This binding information is stored in the satellite receiver and not in your BeagleBone.

Satellite receivers must be put into binding mode immediately once they receive power, so the binding process requires unplugging and plugging the receiver cable back into the cape. Furthermore, there are multiple binding modes depending on the desired frame rate and whether or not you are using a DSM2 or DSMX transmitter. These modes are listed here.

pulses      mode        
  3      DSM2 1024/22ms 
  5  	DSM2 2048/11ms
  7  	DSMX 1024/22ms: 
  9  	DSMx 2048/11ms: 
Receivers usually fall back to a lower mode if the transmitter does not support the requested mode. Therefore if you are unsure of which mode to pick, start with the 4th mode and work backwards if it fails. Call bind_dsm2 from the command line and follow the on-screen instructions to complete the binding procedure.

###Example Program: calibrate_dsm2
***

The integers returned by `get_dsm2_ch_raw()` are the pulse widths in microseconds received from the transmitter without modification. To accurately scale this to a normalized value from -1 to 1 the limits must be known. Straight from the factory, Orange and Spektrum transmitters have the range 1142 to 1858 for all channels. This changes once the user fiddles with the end point adjustment and trim.

If you wish to reset these ranges for each channel for your exact radio, run the calibrate_dsm2 example program from the command line. This will walk you through moving the joysticks through their range and saves a new calibration file to `/root/robot_config/dsm2.cal` then ren test_dsm2 again to confirm the ranges are normalized.