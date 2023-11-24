Hardware:
The Khadas Edge 2 has an integrated TPU and three mipi csi camera inputs. Based on Rockchip RK3588S
https://www.khadas.com/edge2

IMX415 sensors and lenses. 
https://springershop.eu/shop/imx415-camera-for-khadas-edge-2/
https://www.aliexpress.us/item/3256804066654413.html

IMX415s are now available directly from Khadas. If wider angles than the vendor module provide are required, the build yourself above is the only option.
https://www.khadas.com/product-page/imx415-camera

Raspberry Pi 5:
the Pi5 has two camera inputs but no TPU. This could be a base to use as a cheaper option, perhaps with Coral TPU added.
https://www.raspberrypi.com/products/raspberry-pi-5/

General notes and/or links:
[Using yolov8 with Khadas Edge2](https://forum.khadas.com/t/convert-yolov8-model-to-rknn/20095)

Inastitch is an opengl/opencv stitcher that uses mjpeg streams via v4l.
[Here](https://github.com/opensportscam/docs/wiki/inastitch-docker-file) is a docker file I made for it. Untested since it was PoC built in WSL2.
