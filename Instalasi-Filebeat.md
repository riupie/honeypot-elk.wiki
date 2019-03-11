Filebeat digunakan untuk memindahkan log dari server honeypot ke server pengumpul. Cara kerjanya dengan memindahkan setiap baris perubahan pada file log yang di monitoring ke server tujuan.

```
sudo apt-get install default-jre
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
sudo apt-get install apt-transport-https
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
sudo apt-get update
sudo apt-get install filebeat
sudo update-rc.d filebeat defaults 95 10
```
