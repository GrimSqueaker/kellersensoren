[![Language](https://img.shields.io/badge/language-C++-blue.svg)](https://isocpp.org/)
[![Standard](https://img.shields.io/badge/C%2B%2B-11-blue.svg)](https://en.wikipedia.org/wiki/C%2B%2B#Standardization)


This projects uses wiringPi to constantly read temperature and humidity data from three DHT11 sensors.
Afterwards it computes the dewpoint and saves the data in a location where a http server can provide the data.

# Building and installation

```bash
mkdir build
cd build
conan install .. --output-folder=. --build=missing
cmake .. -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build . --config Release
sudo cmake --install .
```

# Installation as systemd service

```bash
sudo mkdir -p /var/www/html/kellersensoren/keller/vorne
sudo mkdir -p /var/www/html/kellersensoren/keller/mitte
sudo mkdir -p /var/www/html/kellersensoren/keller/hinten
sudo chmod 777 /var/www/html/kellersensoren/keller/vorne
sudo chmod 777 /var/www/html/kellersensoren/keller/mitte
sudo chmod 777 /var/www/html/kellersensoren/keller/hinten
sudo cp scripts/kellersensoren.service /etc/systemd/system
sudo systemctl enable kellersensoren
sudo systemctl start kellersensoren
```
