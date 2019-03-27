
**Prinsip kerja DNS**
**Sebelum mengetahui cara kerja DNS, perlu diketahui bahwa pengelola DNS terdiri dari 3 komponen, yaitu.**

DNS resolver adalah klien yang merupakan komputer pengguna, pihak yang membuat permintaan DNS dari suatu program aplikasi.

Recursive DNS server adalah pihak yang melakukan pencarian melalui DNS berdasarkan permintaan resolver, kemudian memberikan jawaban pada resolver tersebut.

Authoritative DNS server adalah pihak yang memberikan respon setelah recursive melakukan pencarian. Respon dapat berupa sebuah jawaban maupun delegasi ke DNS server lainnya.
DNS resolver melakukan pencarian alamat host pada file HOSTS. Jika alamat host yang dicari sudah ditemukan dan diberikan, maka proses selesai. DNS resolver melakukan pencarian pada data cache yang sudah dibuat oleh resolver untuk menyimpan hasil permintaan sebelumnya. Bila ada, kemudian disimpan dalam data cache lalu hasilnya diberikan dan selesai. DNS resolver melakukan pencarian pada alamat server DNS pertama yang telah ditentukan oleh pengguna. Server DNS ditugaskan untuk mencari nama domain pada cache-nya. Apabila nama domain yang dicari oleh server DNS tidak ditemukan, maka pencarian dilakukan dengan melihat file database (zones) yang dimiliki oleh server.Apabila masih tidak ditemukan, pencarian dilakukan dengan menghubungi server DNS lain yang masih terkait dengan server yang dimaksud. Jika sudah ditemukan kemudian disimpan dalam cache lalu hasilnya diberikan ke client (melalui web browser).

`Instalasi dan konfigurasi DNS Server`

`Instalasi dan Konfigurasi DNS Server Pada Ubuntu Server 16 `

Konfigurasi IP Address
`nano /etc/network/interfaces `
Isilah kofigurasi IP Address seperti dibawah 
`#The primary network interface`
auto enp0s3
iface enp0s3 inet static [Alamat Ip Server]

 `address 192.168.10.1`
 `netmask 255.255.255.0`
 `network 192.168.10.0`
 `dns-nameservers 192.168.10.1`
 `dns-search bem.poltektedc.org`

auto enp0s8 
iface enp0s8 inet dhcp [Alamat Ip ISP Untuk Koneksi ke Internet]

`Install DNS Server`
`apt-get install bind9`

Masuk ke Direktori Bind9 
cd/etc/bind 

Konfigurasi File
nano named.conf.local
Isilah kofigurasi IP Address seperti dibawah 

` zone "bem.poltektedc.org" {`
      `type master;`
      `file "/etc/bind/db.1";`
 `};`

Sesudah itu save konfigurasinya dengan ctrl+x kemudian ketik y dan enter. 

Copykan file db.local ke db.1 dan db.127 ke db.2
cp db.local db.1
cp db.127 db.2


Lalu Konfigurasi File db.1
nano db.1
Lalu sesuaikan konfigurasi seperti dibawah.

  `;`
  `; BIND data file for local loopback interface`
  `;`
  `$TTL 604800`
  `@ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (`
           `2         ; Serial`
      `604800         ; Refresh`
       `86400         ; Retry`
     `2419200         ; Expire`
      `604800 )       ; Negative Cache TTL`
  `;`
  `@ IN NS bem.poltektedc.org.`
  `IN A 192.168.10.1`
  `IN A 192.168.10.1`
  `www IN A 192.168.10.1`

Sesudah itu save konfigurasinya dengan ctrl+x kemudian ketik y dan enter. 

# Lalu Konfigurasi File db.2

  `;`

  `; BIND reverse data file for local loopback interface`

  `;`

  `$TTL 604800`

  `@ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (`

           `1         ; Serial`

      `604800         ; Refresh`

       `86400         ; Retry`

     `2419200         ; Expire`

      `604800 )       ; Negative Cache TTL`

  `;`

  `@ IN NS bem.poltektedc.org.`

  `5 IN PTR bem.poltektedc.org.`

# Sesudah itu save konfigurasinya dengan ctrl+x kemudian ketik y dan enter. 


# Lalu Konfigurasi Hosts Server
# Sesuaikan konfigurasinya seperti dibawah.

 `127.0.0.1 localhost`

 `192.168.10.1 bem.poltektedc.org`

 `# The following lines are desirable for IPv6 capable hosts`

 `::1 localhost ip6-localhost ip6-loopback`

 `ff02::1 ip6-allnodes`

 ff02::2 ip6-allrouters

Sesudah itu save konfigurasinya dengan ctrl+x kemudian ketik y dan enter. 

Restart Service Bind9 dan Network Interfaces

`/etc/init.d/bind9 restart`

`/etc/init.d/networking restart`

Testing DNS Server
Mencoba DNS Server yang telah dibuat dengan perintah nslookup.
nslookup bem.poltektedc.org 

Jika berhasil maka hasilnya.

 `Server : 192.168.10.1`

 `Address: 192.168.10.1#53`

 `Name   : bem.poltektedc.org`

 `Address: 192.168.10.1`

Mencoba DNS Server dengan menggunakan IP Address.
nslookup 192.168.10.1

Jika berhasil maka hasilnya.

` Server : 192.168.10.1`

 `Address: 192.168.10.1#53`

 `1.10.168.192.in-addr.arpa name = bem.poltektedc.org.`