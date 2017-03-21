```bash
# Install dependencies
sudo apt-get install libconfig9 libfftw3-double3 libfftw3-single3 libjpeg62-turbo libjpeg8

# Download the required packages (armhf/Raspberry Pi)
wget https://github.com/librtlsdr/librtlsdr/releases/download/v0.7.0/librtlsdr0_0.7.0_armhf.deb
wget https://github.com/librtlsdr/librtlsdr/releases/download/v0.7.0/rtl-sdr_0.7.0_armhf.deb
wget https://github.com/kerel-fs/pkg-rtlsdr-ogn/releases/download/debian%2F0.2.6-git547e6aa-3/rtlsdr-ogn_0.2.6.git547e6aa-3_armhf.deb

# Install the required packages
sudo dpkg -i librtlsdr0_0.7.0_armhf.deb 
sudo dpkg -i rtl-sdr_0.7.0_armhf.deb 
sudo dpkg -i rtlsdr-ogn_0.2.6.git547e6aa-3_armhf.deb

# Install the kernel module blacklist (see also https://github.com/librtlsdr/librtlsdr/issues/49)
# Create the file /etc/modprobe.d/dvb-blacklist.conf and add the following lines:
 blacklist r820t
 blacklist rtl2832
 blacklist rtl2830
 blacklist dvb_usb_rtl28xxu


# Edit your receiver configuration file at /etc/rtlsdr-ogn.conf
nano /etc/rtlsdr-ogn.conf

# Start your receiver services
sudo systemctl start ogn-rf ogn-decode

# Print the current status of your receiver services
sudo systemctl status ogn-rf ogn-decode
```