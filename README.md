# Bartosz Kuć

🇬🇧 [English](#english) · 🇵🇱 [Polski](#polski)

<a id="english"></a>
## English

Process automation specialist from Warsaw. I run [skanfirmy.pl](https://skanfirmy.pl), [otwarteapi.pl](https://otwarteapi.pl) and [beaglio.com](https://beaglio.com). Founder and President of the Board of the KCWOP Foundation.

### Foundation

- **[KCWOP Foundation](https://kcwop.pl)** (Fundacja Krajowe Centrum Wsparcia Organizacji Pozarządowych, KRS 0001281540): helps Polish foundations and associations with technology and communication: email and accounts, websites, online visibility and free tools from nonprofit programmes. Contact: kontakt@kcwop.pl

### Products

- **[skanfirmy.pl](https://skanfirmy.pl)**: free tools to verify Polish companies by tax ID (NIP), straight from official government registers. **9 tools**: VAT White List, KRS registry, REGON registry, bank account verification, tax micro-account, PKD 2025 codes, late-payment interest, EU VIES, and [bulk NIP lookup](https://skanfirmy.pl/bulk) (up to 30 tax IDs at once, CSV/JSON export). Optional [change monitoring](https://skanfirmy.pl/en/monitoring): on the free plan, watch up to 10 tax IDs and get an e-mail when the VAT status, a bank account or, for KRS companies, the registry data change. Every tool is also callable by AI agents via the MCP server at `https://skanfirmy.pl/mcp` (14 JSON-RPC tools, monitoring included) or plain REST: `/nip/{number}`, `/nips/{list}`, `/krs/{number}`, `/regon/{number}`, `/vies/{country}/{number}`. Lookups need no key and no login.
- **[beaglio.com](https://beaglio.com)**: monitors official legal sources in Poland, the EU and other countries and emails you short alerts with a link to the original. Fact and source, not legal advice.
- **[Skan Firmy for Chrome](https://chromewebstore.google.com/detail/kelogjbjhgecfjgamlidjeogcfaiecld)**: browser extension that checks a Polish company by NIP, KRS or REGON (VAT status, KRS, PKD, White List bank account, EU VIES), straight from the official registers.
- **[otwarteapi.pl](https://otwarteapi.pl)**: directory of public government APIs, described so that AI agents and people can find and call them. 94 entries from 40 jurisdictions on 5 continents: Polish registers (VAT, KRS, GUS, NBP), the EU (VIES, ECB, Eurostat) and company registers, statistics offices and open-data portals of other countries. 71 of them need no key, and 38 have a live tester on the page. Bilingual PL/EN, following the [Agentic Resource Discovery](https://github.com/ards-project/ard-spec) spec ([ai-catalog.json](https://otwarteapi.pl/.well-known/ai-catalog.json)), with its own MCP server at `https://otwarteapi.pl/mcp`. Catalog data is public on [bartosz-kuc/otwarteapi-catalog](https://github.com/bartosz-kuc/otwarteapi-catalog); PRs welcome.
- **[polish-company-utils](https://github.com/bartosz-kuc/polish-company-utils)**: zero-dependency npm library: validate Polish NIP/REGON/PESEL/IBAN and generate the tax micro-account. The same checksum logic that powers skanfirmy.pl, extracted for developers.
- **[skanfirmy-mcp](https://github.com/bartosz-kuc/skanfirmy-mcp)**: the skanfirmy.pl MCP server documented for AI agents (no key), with its Model Context Protocol registry manifest.
- **[verify-polish-company](https://github.com/bartosz-kuc/verify-polish-company)**: Claude Code plugin that verifies Polish companies (NIP/KRS/REGON, VAT White List, EU VIES) through the skanfirmy.pl REST API and MCP server.

### honest-mcp: 14 open-source local MCP servers

A family of small, auditable MCP servers that let AI clients (Claude, Cursor, Zed) reach real services **without a cloud middleman**. Every server runs on your own machine and talks directly to the actual service API. No hosted MCP host, no data collection, no third-party token custody. MIT.

```
Your AI client ↔ MCP stdio ↔ this server (on your Mac) ↔ HTTPS ↔ real service
```

#### Polish accounting & business

| Repo | What |
|---|---|
| [honest-ksef-mcp](https://github.com/bartosz-kuc/honest-ksef-mcp) | KSeF 2.0 e-invoicing: search and issue FA(3) invoices with your own token |
| [honest-mbank-parser-mcp](https://github.com/bartosz-kuc/honest-mbank-parser-mcp) | Parses mBank CSV exports **fully offline**, with no network calls at all |
| [honest-nbp-mcp](https://github.com/bartosz-kuc/honest-nbp-mcp) | NBP FX rates and gold fixing, with accounting-grade conversion helpers |
| [honest-vies-mcp](https://github.com/bartosz-kuc/honest-vies-mcp) | EU VAT check with consultation number for audit proof |
| [honest-nip-krs-mcp](https://github.com/bartosz-kuc/honest-nip-krs-mcp) | Biała Lista MF + KRS registry lookups |
| [honest-pl-holidays-mcp](https://github.com/bartosz-kuc/honest-pl-holidays-mcp) | Business-day math that respects Polish public holidays |

#### Polish public data

| Repo | What |
|---|---|
| [honest-stat-gov-mcp](https://github.com/bartosz-kuc/honest-stat-gov-mcp) | GUS Bank Danych Lokalnych: public statistics down to the gmina |
| [honest-nfz-mcp](https://github.com/bartosz-kuc/honest-nfz-mcp) | NFZ waiting lists and medical service dictionary |
| [honest-imgw-mcp](https://github.com/bartosz-kuc/honest-imgw-mcp) | IMGW weather, hydro data, and active meteorological warnings |
| [honest-gios-air-mcp](https://github.com/bartosz-kuc/honest-gios-air-mcp) | GIOŚ air quality: station data and composite index |

#### Google (self-hosted alternatives)

| Repo | What |
|---|---|
| [honest-gmail-mcp](https://github.com/bartosz-kuc/honest-gmail-mcp) | Gmail: send, search, label, draft |
| [honest-calendar-mcp](https://github.com/bartosz-kuc/honest-calendar-mcp) | Google Calendar |
| [honest-drive-mcp](https://github.com/bartosz-kuc/honest-drive-mcp) | Drive with full permission management, the piece missing from the official connector |

#### Utility

| Repo | What |
|---|---|
| [honest-rss-mcp](https://github.com/bartosz-kuc/honest-rss-mcp) | RSS/Atom feed reader |

### Quality

Most servers are about 200–400 lines of Python, auditable in one sitting. The KSeF server is larger (about 1,200).

Every repo ships the same automation stack:

- Dependabot weekly version and security updates
- GitHub CodeQL SAST on every push and PR
- CI matrix on Python 3.10–3.13
- Secret scanning with push protection
- MIT licensed, with signed commits since December 2026

### Consulting

Available for consulting on Polish tax and business integrations (KSeF, GUS/NFZ/GIOŚ APIs, mBank data), MCP server design, and AI-assisted tooling for JDGs and small teams.

- Email: **firma@bartosza.pl**
- Site: [skanfirmy.pl](https://skanfirmy.pl)

---

<a id="polski"></a>
## Polski

Specjalista od automatyzacji procesów z Warszawy. Prowadzę [skanfirmy.pl](https://skanfirmy.pl), [otwarteapi.pl](https://otwarteapi.pl) i [beaglio.com](https://beaglio.com). Jestem fundatorem i prezesem zarządu Fundacji KCWOP.

### Fundacja

- **[KCWOP](https://kcwop.pl)** (Fundacja Krajowe Centrum Wsparcia Organizacji Pozarządowych, KRS 0001281540): wspiera fundacje i stowarzyszenia w technologii i komunikacji: poczta i konta, strony, widoczność w sieci i narzędzia z programów dla NGO. Kontakt: kontakt@kcwop.pl

### Produkty

- **[skanfirmy.pl](https://skanfirmy.pl)**: bezpłatne narzędzia do weryfikacji polskich firm po numerze NIP, prosto z oficjalnych rejestrów rządowych. **9 narzędzi**: Biała Lista VAT, KRS, REGON, weryfikacja rachunku, mikrorachunek podatkowy, kody PKD 2025, kalkulator odsetek, VIES oraz [zbiorcze sprawdzanie NIP-ów](https://skanfirmy.pl/bulk) (do 30 na jedno wywołanie, eksport CSV/JSON). Opcjonalny [monitoring zmian](https://skanfirmy.pl/monitoring): w planie bezpłatnym obserwujesz do 10 NIP-ów i dostajesz e-mail, gdy zmieni się status VAT, rachunek bankowy albo, przy firmach z KRS, dane rejestrowe. Wszystkie narzędzia są też dostępne dla agentów AI przez serwer MCP pod adresem `https://skanfirmy.pl/mcp` (14 narzędzi JSON-RPC, w tym monitoring) i zwykłe REST-y: `/nip/{numer}`, `/nips/{lista}`, `/krs/{numer}`, `/regon/{numer}`, `/vies/{kraj}/{numer}`. Sprawdzanie bez klucza i bez logowania.
- **[beaglio.com](https://beaglio.com)**: monitoruje oficjalne źródła prawa w Polsce, UE i innych krajach i wysyła zwięzłe alerty e-mail z linkiem do oryginału. Fakt i źródło, nie porada prawna.
- **[Skan Firmy dla Chrome](https://chromewebstore.google.com/detail/kelogjbjhgecfjgamlidjeogcfaiecld)**: rozszerzenie przeglądarki, które sprawdza polską firmę po NIP, KRS albo REGON (status VAT, KRS, PKD, rachunek z Białej Listy, VIES), prosto z oficjalnych rejestrów.
- **[otwarteapi.pl](https://otwarteapi.pl)**: katalog publicznych API administracji, opisanych tak, żeby agenci AI i ludzie mogli je znaleźć i wywołać. 94 pozycje z 40 jurysdykcji na 5 kontynentach: polskie rejestry (VAT, KRS, GUS, NBP), UE (VIES, EBC, Eurostat) oraz rejestry firm, urzędy statystyczne i portale otwartych danych innych krajów. 71 nie wymaga klucza, 38 ma na stronie żywy tester. Dwujęzycznie PL/EN, zgodnie ze specyfikacją [Agentic Resource Discovery](https://github.com/ards-project/ard-spec) ([ai-catalog.json](https://otwarteapi.pl/.well-known/ai-catalog.json)), z własnym serwerem MCP pod adresem `https://otwarteapi.pl/mcp`. Dane katalogu są publiczne w [bartosz-kuc/otwarteapi-catalog](https://github.com/bartosz-kuc/otwarteapi-catalog); PR-y mile widziane.
- **[polish-company-utils](https://github.com/bartosz-kuc/polish-company-utils)**: biblioteka npm bez zależności: walidacja NIP/REGON/PESEL/IBAN i generator mikrorachunku. Ten sam kod, który napędza skanfirmy.pl, wyciągnięty dla programistów.
- **[skanfirmy-mcp](https://github.com/bartosz-kuc/skanfirmy-mcp)**: serwer MCP skanfirmy.pl udokumentowany dla agentów AI (bez klucza), z manifestem do rejestru Model Context Protocol.
- **[verify-polish-company](https://github.com/bartosz-kuc/verify-polish-company)**: wtyczka do Claude Code, która sprawdza polskie firmy (NIP/KRS/REGON, Biała Lista VAT, VIES) przez REST API i serwer MCP skanfirmy.pl.

### honest-mcp: 14 otwartoźródłowych, lokalnych serwerów MCP

Rodzina małych, łatwych do zaudytowania serwerów MCP, które pozwalają klientom AI (Claude, Cursor, Zed) korzystać z prawdziwych usług **bez chmurowego pośrednika**. Każdy serwer działa na Twoim własnym komputerze i łączy się bezpośrednio z prawdziwym API danej usługi. Brak hostowanego serwera MCP, brak zbierania danych, brak przechowywania tokenów przez stronę trzecią. Licencja MIT.

```
Twój klient AI ↔ MCP stdio ↔ ten serwer (na Twoim Macu) ↔ HTTPS ↔ prawdziwa usługa
```

#### Księgowość i biznes

| Repo | Co robi |
|---|---|
| [honest-ksef-mcp](https://github.com/bartosz-kuc/honest-ksef-mcp) | KSeF 2.0: wyszukiwanie i wystawianie faktur FA(3) Twoim własnym tokenem |
| [honest-mbank-parser-mcp](https://github.com/bartosz-kuc/honest-mbank-parser-mcp) | Parsuje wyciągi CSV z mBanku **całkowicie offline**, bez żadnych połączeń sieciowych |
| [honest-nbp-mcp](https://github.com/bartosz-kuc/honest-nbp-mcp) | Kursy walut NBP i fixing złota, przeliczenia na potrzeby księgowości |
| [honest-vies-mcp](https://github.com/bartosz-kuc/honest-vies-mcp) | Weryfikacja VAT UE (VIES) z numerem konsultacji jako dowodem na potrzeby audytu |
| [honest-nip-krs-mcp](https://github.com/bartosz-kuc/honest-nip-krs-mcp) | Wyszukiwanie w Białej Liście MF oraz w rejestrze KRS |
| [honest-pl-holidays-mcp](https://github.com/bartosz-kuc/honest-pl-holidays-mcp) | Obliczenia dni roboczych uwzględniające polskie święta |

#### Polskie dane publiczne

| Repo | Co robi |
|---|---|
| [honest-stat-gov-mcp](https://github.com/bartosz-kuc/honest-stat-gov-mcp) | GUS Bank Danych Lokalnych: dane statystyczne aż do poziomu gminy |
| [honest-nfz-mcp](https://github.com/bartosz-kuc/honest-nfz-mcp) | Listy oczekujących NFZ i słownik świadczeń medycznych |
| [honest-imgw-mcp](https://github.com/bartosz-kuc/honest-imgw-mcp) | Dane pogodowe i hydrologiczne IMGW oraz aktywne ostrzeżenia meteorologiczne |
| [honest-gios-air-mcp](https://github.com/bartosz-kuc/honest-gios-air-mcp) | Jakość powietrza GIOŚ: dane ze stacji pomiarowych i indeks jakości powietrza |

#### Google (własne, samodzielnie hostowane alternatywy)

| Repo | Co robi |
|---|---|
| [honest-gmail-mcp](https://github.com/bartosz-kuc/honest-gmail-mcp) | Gmail: wysyłanie, wyszukiwanie, etykiety, szkice |
| [honest-calendar-mcp](https://github.com/bartosz-kuc/honest-calendar-mcp) | Google Calendar |
| [honest-drive-mcp](https://github.com/bartosz-kuc/honest-drive-mcp) | Drive z pełnym zarządzaniem uprawnieniami, czyli tym, czego brakuje w oficjalnym konektorze |

#### Narzędzia

| Repo | Co robi |
|---|---|
| [honest-rss-mcp](https://github.com/bartosz-kuc/honest-rss-mcp) | Czytnik kanałów RSS/Atom |

### Jakość

Większość serwerów to ok. 200–400 linii kodu w Pythonie, do zaudytowania w jednym posiedzeniu. Serwer KSeF jest większy (ok. 1200).

Każde repo ma ten sam zestaw automatyzacji:

- Cotygodniowe aktualizacje wersji i bezpieczeństwa (Dependabot)
- Statyczna analiza bezpieczeństwa GitHub CodeQL przy każdym pushu i PR
- Macierz CI na Pythonie 3.10–3.13
- Skanowanie sekretów z blokadą push
- Licencja MIT, commity podpisywane od grudnia 2026

### Consulting

Dostępny do współpracy przy integracjach podatkowo-biznesowych (KSeF, API GUS/NFZ/GIOŚ, dane mBank), projektowaniu serwerów MCP oraz narzędziach AI dla JDG i małych zespołów.

- Email: **firma@bartosza.pl**
- Strona: [skanfirmy.pl](https://skanfirmy.pl)
