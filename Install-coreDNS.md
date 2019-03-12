From debian
```
sudo apt install git jq dpkg-dev debhelper dh-systemd
git clone https://github.com/coredns/deployment.git
cd deployment
dpkg-buildpackage -us -uc -b
cd ..
sudo dpkg -i $(ls | grep _amd64.deb)
```