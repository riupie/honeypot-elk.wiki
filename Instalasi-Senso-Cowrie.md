**Instalasi Dependency dengan environment Python 3**

`$ sudo apt-get install git python-virtualenv libssl-dev libffi-dev build-essential libpython3-dev python3-minimal authbind`

**Membuat user cowrie yang akan digunakan untuk menjalankan sensor cowrie**

```
$ sudo adduser --disabled-password cowrie
Adding user 'cowrie' ...
Adding new group 'cowrie' (1002) ...
Adding new user 'cowrie' (1002) with group 'cowrie' ...
Changing the user information for cowrie
Enter the new value, or press ENTER for the default
Full Name []:
Room Number []:
Work Phone []:
Home Phone []:
Other []:
Is the information correct? [Y/n]

$ sudo su - cowrie
```
**Mengunduh source code cowrie via git clone**
```
$ git clone http://github.com/cowrie/cowrie
Cloning into 'cowrie'...
remote: Counting objects: 2965, done.
remote: Compressing objects: 100% (1025/1025), done.
remote: Total 2965 (delta 1908), reused 2962 (delta 1905), pack-reused 0
Receiving objects: 100% (2965/2965), 3.41 MiB | 2.57 MiB/s, done.
Resolving deltas: 100% (1908/1908), done.
Checking connectivity... done.

$ cd cowrie
```
**Setup Virtual Environment untuk Instalasi Sensor Cowrie**

Virtual environment diperlukan untuk mengisolasi dependency Python 3 untuk keperluan instalasi sensor cowrie sehingga tidak terjadi konflik dengan host environment.

```
$ pwd
/home/cowrie/cowrie
$ virtualenv --python=python3 cowrie-env
New python executable in ./cowrie/cowrie-env/bin/python
Installing setuptools, pip, wheel...done.
```
Lalu, mengaktifkan virtual environment.
```
$ pwd
/home/cowrie/cowrie
$ virtualenv --python=python3 cowrie-env
New python executable in ./cowrie/cowrie-env/bin/python
Installing setuptools, pip, wheel...done.
```
**Konfigurasi File cowrie.cfg**

File ini berada di direktori /home/cowrie/cowrie/cowrie.cfg. Adapun bagian yang perlu diubah sebagai berikut untuk mengubah listening port dari sensor cowrie.

```
hostname=<<ubah>>
.
.
.
[telnet]
enabled = true
.
.
.
[ssh]
listen_endpoints = tcp:22:interface=0.0.0.0
.
.
.
[telnet]
listen_endpoints = tcp:2223:interface=0.0.0.0
```

**Konfigurasi Authbind**

Ini digunakan agar port 22 dan 23 diberi akses untuk digunakan oleh sensor cowrie.

```
$ sudo touch /etc/authbind/byport/22
$ sudo chown cowrie:cowrie /etc/authbind/byport/22
$ sudo chmod 770 /etc/authbind/byport/22
$ sudo touch /etc/authbind/byport/23
$ sudo chown cowrie:cowrie /etc/authbind/byport/23
$ sudo chmod 770 /etc/authbind/byport/23
```
Ubah konfigurasi pada AUTHBIND_ENABLED setting menjadi yes pada /home/cowrie/cowrie/bin/cowrie.

**Menajalnkan Sensor Cowrie**

```
$ bin/cowrie start
Activating virtualenv "cowrie-env"
Starting cowrie with extra arguments [] ...
```

### Tweaking
Konfigurasi user:password dari SSH dan Telnet yang diemulasi.

`nano /home/cowrie/cowrie/data/userdb.txt //ganti ke admin:x:admin123`

Mengubah default dummy user.

```
nano /home/cowrie/cowrie/share/cowrie/fs.pickle -->ganti richard dengan admin
nano /home/cowrie/cowrie/honeyfs/etc/passwd -->ganti richard dengan admin
nano /home/cowrie/cowrie/honeyfs/etc/group -->ganti richard dengan admin
nano /home/cowrie/cowrie/honeyfs/etc/shadow -->ganti richard dengan admin
```

Membuat direkotri untuk fake system.

`/home/cowrie/cowrie/bin/fsctl /home/cowrie/cowrie/share/cowrie/fs.pickle`