# Apache Hardening, banner i ModSecurity

[← Indeks działu](index.md) · [Strona główna](../index.md)

Banner i nagłówki odpowiedzi mogą ujawniać wersję serwera i systemu. Apache `ServerTokens Prod` ogranicza nagłówek `Server`, `ServerSignature Off` wyłącza podpis w generowanych stronach. Nie usuwa to podatności. `curl -v http://localhost` pomaga obejrzeć nagłówki. SSH może mieć `Banner` z komunikatem logowania; wersji protokołu i niektórych identyfikatorów implementacji nie da się ukryć samą zmianą bannera.

ModSecurity to WAF (Web Application Firewall) analizujący żądania i odpowiedzi HTTP na podstawie reguł. OWASP Core Rule Set (CRS) zawiera ogólne reguły wykrywania m.in. SQLi i XSS; anomaly scoring sumuje wyniki reguł. `SecRuleEngine DetectionOnly` loguje, `On` egzekwuje, `Off` wyłącza. Fałszywe alarmy wymagają strojenia, nie bezrefleksyjnego wyłączania ochrony.

```bash
sudo apt install libapache2-mod-security2
/etc/init.d/apache2 force-reload
mv modsecurity.conf-recommended modsecurity.conf
sudo apt install git
sudo vim /etc/apache2/mods-enabled/security2.conf
```

```apache
ServerTokens Prod
ServerSignature Off
IncludeOptional /usr/share/modsecurity-crs/*.conf
IncludeOptional /usr/share/modsecurity-crs/rules/*.conf
```

Po zmianie sprawdź `apache2ctl configtest`, stan Apache i log WAF. CRS dobieraj do wersji silnika, korzystaj z kontrolowanego źródła reguł i nie modyfikuj katalogów zarządzanych przez pakiety bez kopii.

## Laboratoria

- [LNX-08-L1 — Configure a Whitelist](../labs/lnx-08-l1.md)
- [LNX-08-L2 — Summary Exercise](../labs/lnx-08-l2.md)
- [LNX-08-L3 — Configure ModSecurity](../labs/lnx-08-l3.md)
- [LNX-08-L4 — SSL Encryption](../labs/lnx-08-l4.md)
