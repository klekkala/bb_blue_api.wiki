**Description**: On Beaglebone Blue there are 2 buttons additional to Reset and Power namely: Mode and Pause. Apart from the 4 User LEDs, there is a Red and Green LED for generating output.

**Usage**
We are just using the GPIO kernel driver for creating the APIs to access these.
To test the LED and Buttons on Beaglebone Blue, upload the [overlay](https://github.com/kiran4399/bb_blue_api/blob/master/install_files/2016-05-01/overlays/BBB_BUTLED-00A0.dts) to the slots and run the [test_buttons](https://github.com/kiran4399/bb_blue_api/tree/master/examples/test_buttons)