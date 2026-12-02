# VoIP---SRA0071-AMA0023
# Homer a Asterisk (HEP) Scénář poruchy k zachycení a diagnostice přes Homer

### hep.conf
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
# 1. Selhání registrace
