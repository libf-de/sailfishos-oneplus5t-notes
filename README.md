When `rpm/dhd/helpers/build_packages.sh --droid-hal` fails with `/usr/bin/env: 'python': No such file or directory`, run:
```
PLATFORM_SDK $
sdk-assistant maintain $VENDOR-$DEVICE-$PORT_ARCH zypper -n install python
```
