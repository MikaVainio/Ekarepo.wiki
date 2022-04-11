# NAT-verkko
Oletuksena uudet virtuaalikoneet käyttävät NAT-verkkoa. Koulussa kaikissa koneissa NAT-verkon osoitesarjana on 192.168.196.0/24 verkko. NAT-verkon koneet liikennöivät Internettiin käyttämällä oikean koneen IP-osoitetta.


![VMWare NAT-verkko](https://github.com/MikaVainio/Ekarepo/blob/main/docs/pictures/VMWareNatVerkko.png)

# NAT-verkko ilman VMWare DHCP-palvelua
Koulussa on valmiiksi rakennettu verkko VMNet 9, jossa on NAT-palvelu, mutta ei DHCP-palvelinta, jolloin siihen voi rakentaa oman DHCP-palvelimen. Verkko käyttää osoitesarjaa `192.168.192.0/24`.

![VMWare Net 9 verkko](https://github.com/MikaVainio/Ekarepo/blob/main/docs/pictures/VMNet9.png)

