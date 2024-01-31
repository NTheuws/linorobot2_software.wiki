While doing research on the Linorobot2, a version of the robot got build and tested. The developer tested the functionality of each optional hardware component, however not all combination of hardware are tested. The parts used for the robot we've built and tested will be shown.

Hardware:
* Wheels: 4x Mecanum
* Motor drivers: 2x Cytron 13A dual channel
* Motor: 12v DC motor with encoder
* IMU: MPU9250
* Laser sensor: LD06 LIDAR
* Depth sensor: Intel RealSense D435
* Micro controller: Teensy 4.1
* Robot computer: Raspberry pi 3B+
* Battery: Actif energy battery 20/40V
* Body: Set with [body+wheels](https://nl.aliexpress.com/item/4001120250864.html?spm=a2g0o.detail.pcDetailTopMoreOtherSeller.1.3f90345bt0AMxm&gps-id=pcDetailTopMoreOtherSeller&scm=1007.40050.354490.0&scm_id=1007.40050.354490.0&scm-url=1007.40050.354490.0&pvid=98fa3d0c-781c-4575-a082-14519258a1c5&_t=gps-id:pcDetailTopMoreOtherSeller,scm-url:1007.40050.354490.0,pvid:98fa3d0c-781c-4575-a082-14519258a1c5,tpp_buckets:668%232846%238110%231995&isseo=y&pdp_npi=4%40dis%21EUR%2180.52%2176.49%21%21%2185.20%2180.94%21%40211b80e117066931887597232edf44%2110000014546290481%21rec%21DE%21%21AB&utparam-url=scene%3ApcDetailTopMoreOtherSeller%7Cquery_from%3A)

This is how the parts are connected
![image](https://github.com/NTheuws/linorobot2_software/assets/43367956/21b14634-66c7-49ae-848d-bb2f6aee17fd)

This setup has been tested until the quick-start. When following all the steps provided in the tutorial, you'll be able to get to this point without problems. Starting from the quick-start, there will be some issues that will need to be resolved mostly surrounding the frames of the laser/depth sensors.