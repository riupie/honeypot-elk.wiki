Setup Sensor Dionaea
```
git clone https://github.com/DinoTools/dionaea.git
cd  dionaea
sudo apt-get install \
    build-essential \
    cmake \
    check \
    cython3 \
    libcurl4-openssl-dev \
    libemu-dev \
    libev-dev \
    libglib2.0-dev \
    libloudmouth1-dev \
    libnetfilter-queue-dev \
    libnl-3-dev \
    libnl-route-3-dev\
    libpcap-dev \
    libssl-dev \
    libtool \
    libudns-dev \
    python3 \
    python3-dev \
    python3-bson \
    python3-yaml \
    ttf-liberation

$mkdir build
$cd build
$cmake -DCMAKE_INSTALL_PREFIX:PATH=/opt/dionaea ..
$make
$sudo make install
```
Membuat konfigurasi systemd untuk dionaea
`sudo nano /etc/systemd/system/dionaea.service`
Isi dengan konfigurasi berikut.
```
[Unit]
Description=dionaea

[Service]
ExecStart=/opt/dionaea/bin/dionaea

[Install]
WantedBy=multi-user.target
```
Lalu jalankan perintah berikut.
```
sudo systemctl start dionaea
sudo systemctl enable dionaea
```