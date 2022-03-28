# Windows työasema
Tietokoneeseen luotiin uusi virtuaalikone hakemistoon `/virtual/tivi20ka-mv/W10Maanantai`. Käyttöjärjestelmänä on Windows 10 2021H2 64 bit suomenkielisenä.

## Virtuaalikoneen ohjelmistot
Koneeseen asennetut ohjelmat ilmenevät seuraavasta taulukosta:

| Sovellus | Versio | Asennushakemisto |
|---|---|---|
Draw.io desktop | 16.5.1 | `C:\Program Files\draw.io`
ShareX | 13.7.0 | `C:\Program Files\ShareX`
WireShark | 3.6.2 | `C:\Program Files\Wireshark`
Github Desktop | 2.9.11 | `C:\Users\MikaV\AppData\Local\GitHubDesktop`
Office 2016 | 16.0 | `C:\Program Files\Microsoft Office`

### Microsoft Office asetukset
Koneeseen asennettiin seuraavat Office-ohjelmat.

![Officen asennusvalinnat](https://github.com/MikaVainio/Ekarepo/blob/main/docs/pictures/OfficeValinnat.png)

Asennettavissa osissa on valintana "Suorita kaikki paikallisena" (1). Valintojen jälkeen painetaan `Asenna`-painiketta (2).

### Github Desktop
Sovelluksella hallitaan paikallisia ja etärepositorion versiopäivityksiä. Sovelluksen käyttöliittymä näyttää seuraavalta:

![Github desktop ohjelman käyttöliittymä](https://github.com/MikaVainio/Ekarepo/blob/main/docs/pictures/Githubdektop.png)

Luettelo muuttuneista tiedostoista (1), painike, jolla muuttuneet tiedostot siirretään versionhallintaan (2), repositorin avaaminen resurssien hallinnassa (3), etärepositorion avaaminen (4), etäreposirorion päivitys (5) ja (6). Valikkoriviltä (7) voi avata muita repositorioita ja tehdä tyypillisimpiä muokkauksia.

## Pääkäyttötyökalut
Hakemisto-, DNS- ja DHCP-palvelimen hallinta voidaan tehdä työasemasta käsin. Tämä edellyttää RSAT-sovelluksen asentamisen (Remote Server Administration Tools). Paketti on ladattavissa [Microsoftin lataussivulta](https://www.microsoft.com/en-us/download/details.aspx?id=45520).
Työkalun käyttöönotto-ohjeet löytyvät [täältä](https://docs.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/remote-server-administration-tools#rsat-for-windows-10-version-1809-or-later-versions).
Tarvittavat hakusanat:

* Remote -> AD-työkalut
* DNS 
* DHCP

![image](https://user-images.githubusercontent.com/24242044/160388655-72b0c5b4-e3b8-4ed0-9d78-34975f8b640b.png)


