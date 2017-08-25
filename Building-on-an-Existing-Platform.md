The SAR installer scripts are built around a Raspberry Pi. However, this software stack can be used on other systems as well.

1. Build Yate
```
# Generate the configure script
~/cell-sar/bts/yate $ ./autogen.sh

# Run the configure script
~/cell-sar/bts/yate $ ./configure

# Build the source
~/cell-sar/bts/yate $ make

# Install (default path prefix is /usr/local)
~/cell-sar/bts/yate # make install-noapi

# Run ldconfig to update shared library cache
~/cell-sar/bts/yate # ldconfig
```

2. Build YateBTS
```
# Generate the configure script
~/cell-sar/bts/yatebts $ ./autogen.sh

# Run the configure script
~/cell-sar/bts/yatebts $ ./configure

# Build and install (default path prefix is /usr/local)
~/cell-sar/bts/yatebts $ make install
```

3. Build OCP (for DJI drone communications)
```
# Create a directory that is where OCP will be built to
# The path specified after 'cmake' is the path to the source code.
~/ocp $ cmake ~/cell-sar/ocp

# Build the source code
~/ocp $ make
```

4. Put Yate into SAR mode
Edit ybts.conf and change the line `;mode=nib` to `mode=searchandrescue`

5. Add kernel priority rules (optional)
Add the following to `/etc/security/limits.conf` (replacing `<username>` with the user running the Yate daemon):
```
@<username> hard nice -20
@<username> hard rtprio 99
```

6. Add bladeRF udev access rule (optional)
Create the file `/etc/udev/rules.d/90-yate.rules` with the following content (replacing `<group>` with the group running the Yate daemon):
```
ATTR{idVendor}=="1d50", ATTR{idProduct}=="6066", MODE="660", GROUP="<group>"
```