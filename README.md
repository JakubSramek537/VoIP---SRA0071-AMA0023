# Homer a Asterisk (HEP) - Scénář poruchy k zachycení a diagnostice přes Homer
SRA0071      AMA0023

## Úvod
Naším cílem bylo vytvořil poruchy selhání registrace, nesoulad kodeků a jednosměrné audio, zachytit je v HOMERu, určit jejich příčinu a následně je opravit. Každé tvrzení dokládáme skutečným záznamem: exportem z databáze HOMERu, snímkem obrazovky, záznamem PCAP z obou konců a výřezem logu Asterisku.


## Konfigurace
### Export HEP z Asterisku
```bash
; hep.conf
[general]
enabled=yes
capture_address=172.28.0.11:9060   ; pevná adresa kolektoru
capture_id=23                      ; identifikace zachytávacího bodu
uuid_type=call-id                  ; SIP i RTCP se v HOMERu spojí podle Call-ID

; modules.conf
require=res_hep.so        ; jádro HEPv3
require=res_hep_pjsip.so  ; kopie všech zpráv SIP z PJSIP
require=res_hep_rtcp.so   ; zprávy RTCP (QoS) odeslané i přijaté ústřednou
```

Také byl bokem vytvořen skript mereni.py pro zrychlení procesu.

## 1. Selhání registrace
Telefon se registruje zprávou REGISTER. Asterisk na první požadavek odpoví 401 Unauthorized s výzvou. Telefon spočítá odpověď MD5 z uživatelského jména, realmu, hesla a nonce a pošle REGISTER znovu s hlavičkou Authorization a vyšším CSeq. Teprve odpověď na tento druhý požadavek rozhoduje o úspěchu (200 OK), či neúspěchu (401 / 403).

||Porucha|Oprava|
|---|---|---|
|Účet a server|6101 -> 172.28.0.20|stejné|
|Heslo na klientovi|nesprávné|správné|
|Výsledek|401|200 OK|

## 2. Nesoulad kodeků
Volající v těle INVITE posílá nabídku SDP. Řádek ```m=audio <port> RTP/AVP <seznam PT>``` obsahuje kodeky, které umí. Volaný vybere průnik se svými kodeky a vrátí odpověď SDP. Pokud je průnik prázdný, hovor odmítne odpovědí 488 Not Acceptable Here. Statické typy zátěže definuje RFC 3551: PT 0 = PCMU (G.711 µ-law, Severní Amerika a Japonsko), PT 8 = PCMA (G.711 A-law, Evropa).

||Porucha|Oprava|
|---|---|---|
|Nabídka klienta|```m=audio 40100 RTP/AVP 0 ```(PCMU)|```m=audio 40100 RTP/AVP 8 ```(PCMA)|
|Výsledek|488 Not Acceptable here|200 OK|

## 3. Jednosměrné audio
Signalizace jednosměrné audio neodhalí. INVITE, 200 OK i ACK jsou v pořádku a hovor „běží“. Média jdou samostatně: každá strana posílá RTP na adresu a port, které druhá strana uvedla ve svém SDP (c= a m=audio). Když tam stojí hodnota, na které telefon ve skutečnosti neposlouchá, zvuk odchází do prázdna. Měříme dvě typické příčiny:

- chybný port v SDP (chyba konfigurace telefonu nebo SIP ALG na routeru, který SDP špatně přepíše),
- NAT: telefon za NAT uvede v SDP svou privátní adresu, kterou ústředna nedokáže dosáhnout. Je to nejčastější příčina jednosměrného audia v praxi.

|Pokus|Účet|SDP klienta|Kam Asterisk posílá zpětné RTP|
|---|---|---|---|
|audio-bad|6201|```c=172.28.0.30, m=audio 40102```|na 40102, kde nic nehraje|
|audio-ok|6201|```c=172.28.0.30, m=audio 40100```|na 40100, port přehrávání|
|nat-bad|6201 (```rtp_szmmetric=no```)|```c=192.0.2.50, m=audio 40100```|na 192.0.2.50, mimo dosah|
|nat-ok|6202 (```rtp_szmmetric=yes```)|```c=192.0.2.50, m=audio 40100```|	na skutečný zdroj RTP 172.28.0.30:40100|
