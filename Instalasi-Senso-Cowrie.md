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

File ini berada di direktori /home/cowrie/cowrie/cowrie.cfg. Adapun bagian yang perlu diubah sebagai berikut.

```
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

### Tweaking (Opsional)
Konfigurasi berikut hanya opsional jika ingin membuat sensor honeypot lebih terlihat seperti service production.

1. Layanan SMB
Ubah konfigurasi berikut dengan melakukan uncomment menjadi seperti berikut.
sudo nano /opt/dionaea/etc/dionaea/services-enabled/smb.yaml		|
```
- name: smb 
  config: 
 
    ## Generic setting ## 
 
    # 1:"Windows XP Service Pack 0/1", 
    # 2:"Windows XP Service Pack 2", 
    # 3:"Windows XP Service Pack 3", 
    # 4:"Windows 7 Service Pack 1", 
    # 5:"Linux Samba 4.3.11" 
    os_type: 4 
 
     # Additional config 
    primary_domain: Development 
    oem_domain_name: Development 
    server_name: Development-Server 
 
     ## Windows 7 ## 
    native_os: Windows 7 Professional 7600 
    native_lan_manager: Windows 7 Professional 6.1 
    shares: 
      ADMIN$: 
        comment: Remote Admin 
        path: C:\\Windows 
        type: disktree 
      C$: 
        coment: Default Share 
        path: C:\\ 
        type: 
          - disktree 
          - special 
      IPC$: 
        comment: Remote IPC 
        type: ipc 
      Printer: 
        comment: Microsoft XPS Document Writer 
        type: printq 
 
     ## Samba ## 
#    native_os: Windows 6.1 
#    native_lan_manager: Samba 4.3.11 
#    shares: 
#      admin: 
#        comment: Remote Admin 
#        path: \\home\\admin 
#        type: disktree 
#      share: 
#        coment: Default Share 
#        path: \\share 
#        type: disktree 
#      IPC$: 
#        comment: Remote IPC 
#        path: IPC Service 
#        type: ipc 
#      Printer: 
#        comment: Printer Drivers 
#        type: printq
```
2. Layanan MS-SQL

Konfigurasi ini agar MSSQL tidak tedeteksi sebagai honeypot saat scanning melalui website. Pada bagian `r.VersionToken.TokenType` (line 147) ubah 0x00 menjadi `0x001` (atau lainnya,terserah).

`sudo nano -c /opt/dionaea/lib/dionaea/python/dionaea/mssql/mssql.py`

Lalu, untuk mengaktifkan json logging, copy atau buat symlink file log_json.yaml dari ihandler-available ke ihandler-enabled pada direktori /opt/dionaea/etc/dionaea.

`sudo ln -s ../ihandlers-available/log_json.yaml ihandlers-enabled/log_json.yaml`