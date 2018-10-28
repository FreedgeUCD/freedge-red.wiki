## Install `freedge.img` to SD-card

* Download `freedge.img`
* Open a new terminal (MacOS/Linux)
```shell
sudo dd bs=1m if=freedge.img of=/dev/disk2 conv=sync
```
whereas,
  * `freedge.img` : Path to image
  * `/dev/disk2`: current SD-card disk detected by system