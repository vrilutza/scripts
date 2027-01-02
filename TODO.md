## Starea pe componente

> **Starea trimiterilor upstream** e verificată pe **2 ianuarie 2027**, prin API, dimineața; pe scurt,
> [mai jos](#stare-upstream-verificată--2-ianuarie-2027-0700-eet). **„Pe MacBook, acum”** și secțiunea USB 3 sunt la zi pe
> **1 ianuarie 2027**. Verificarea dinainte e din 23 noiembrie 2026, cu datele în
> [`revizie-scripts-23nov/stare-componente/`](revizie-scripts-23nov/stare-componente/).
> **„În release”** e stabilit după titlul commitului în diferențele dintre tag-uri; un cherry-pick cu titlu schimbat
> n-ar fi prins. Mai jos de secțiunea asta e jurnalul datat; tablourile din [0.1](#01-rapoarte-trimise-upstream--tablou)
> sunt arhivă.

### Pe MacBook, acum
- **Debian forky**, kernel `7.3.11+deb14-amd64`, cu `7.3.9+deb14-amd64` drept rezervă.
- **Audio:** DKMS `snd_hda_macbookpro/0.1-cdb49479dd`, din 30 nov, pe ambele kerneluri. Nu e `master`, ci capul PR-ului
  deschis [#238](https://github.com/davidjo/snd_hda_macbookpro/pull/238): `master` (tot `1931615d72`, din 14 nov) nu se
  compilează de la 7.3.6 în sus (încercat pe 7.3.6 și 7.3.11), pentru că în kernel s-a schimbat tabelul mufelor.
  - **Urmarea pentru setup:** etapa 2 ia `master` și se oprește dacă nu se compilează, deci pe un forky la zi nu trece de ea până
    intră #238. E dedus din cod și din compilarea separată; setup-ul întreg nu a fost rulat.
- **Camera:** DKMS `facetimehd/000340-g4159eef064` (patjak `master` din 20 nov), pe ambele kerneluri, și firmware 5.60.0.
- **PipeWire:** 1.6.12-1+b2, **WirePlumber:** 0.5.21-1 (forky).
- **USB 3 pe porturile USB-C:** `pcie_ports=native` în GRUB, până la Linux 7.5 (secțiunea următoare).
- **De testat:**
  - audio: jack-ul și microfonul headset-ului;
  - camera: înghețarea din Snapshot pe 1.6.12, nemăsurată din nou.

### USB 3 pe MacBook: dispozitivul conectat nu apare — **cauza găsită, reparat în Linux 7.5**
> Găsit pe 24 decembrie 2026, investigat pe **1 ianuarie 2027**. MacBookPro14,1, kernel `7.3.11+deb14-amd64`, un stick USB 3
> printr-o prelungire USB-A → USB-C.

- **Ce se vedea:** un dispozitiv USB 3 conectat nu apărea deloc, nici în `lsusb`, nici în jurnalul kernelului.
- **Cauza:** controlerul USB 3 din Thunderbolt (Alpine Ridge, `07:00.0`, 8086:15d4) doarme când nu e folosit. La conectare trimite
  semnalul de trezire (PME) la portul rădăcină `00:1c.4`, dar acolo nu îl preia nimeni: pe Mac-uri kernelul nu pornește
  serviciul PCIe PME (`negotiate_os_control()`, `drivers/acpi/pci_root.c`). Verificarea periodică a kernelului îl sare, pentru
  că puntea de deasupra lui doarme și ea.
- **Reparația:** commitul [`2d89ca89b01f`](https://git.kernel.org/linus/2d89ca89b01f), „ACPI: PCI: take native PME control on
  Apple machines” (Francisco Beltrán Millalén), în mainline pentru 7.5. Pe 1 ianuarie nu e în 7.3.y, 7.4.y, 6.18.y, 6.12.y și
  nici în kernelurile Debian.
- **Până atunci:** `pcie_ports=native` în `/etc/default/grub`, care pornește același serviciu. Îl pune etapa 5a din
  `macbook-debian-setup.sh`, cât timp e instalat un kernel mai vechi de 7.5.

| A apărut singur | portul dinspre touchpad | portul dinspre ecran | total |
|---|---|---|---|
| fără parametru | 0 din 5 | 0 din 3 | 0 din 8 |
| cu parametrul | 3 din 3 | 5 din 5 | 8 din 8 |
| din nou fără el, după repornire | 0 din 3 | 0 din 3 | 0 din 6 |

- În toate cele 14 conectări fără parametru semnalul a ajuns la portul rădăcină, iar stickul a apărut după trezirea controlerului.
- După ce parametrul a devenit permanent, încă o conectare, în portul dinspre ecran: a apărut singur.
- Un YubiKey (USB 2) apare singur, pe `00:14.0`, și cu parametrul, și fără el (câte o încercare).
- La conectările USB 3 kernelul scrie `PME: Spurious native interrupt!`; nu a împiedicat niciuna dintre cele nouă detectări.
- Parametrul pornește serviciul PME pe toate cele patru porturi rădăcină: SSD, Thunderbolt, Wi-Fi și cameră.
- **Încercat e parametrul, nu commitul.** În lista serviciilor PCIe din jurnal, singura diferență pe acest laptop e `PME-` → `PME+`.

**A doua problemă, separată:** în portul dinspre touchpad viteza ține de fața mufei. Fără parametru, cu scrisul de pe prelungire
în sus, stickul a mers la USB 3 în 4 conectări din 5, iar una dintre cele cinci a căzut cu erori `-71`; cu scrisul în jos a mers
numai la USB 2, în 4 din 4. În cele opt conectări care au ajuns la o viteză, ea a ținut de față, nu de starea controlerului
(adormit sau treaz). **Cu parametrul, fețele nu au fost comparate pe acest port.** În portul
dinspre ecran stickul merge la USB 3 pe ambele fețe. Suspectul e portul (murdărie, uzură sau contacte), nedovedit. Așa s-ar putea
explica și eroarea din 28 noiembrie (`usb4-port1: Cannot enable. Maybe the USB cable is bad?`), pe același port.

**De făcut:**
- [x] verificarea finală cu parametrul permanent, după oprire completă (1 ianuarie, seara): stickul a apărut singur la USB 3, un
  YubiKey (USB 2) pe `00:14.0`, fără erori USB;
- [ ] după câteva zile de folosire: mesajele PME de pe celelalte porturi (`sudo journalctl -k -g 'PME:'`);
- [ ] când toate kernelurile instalate au `2d89ca89b01f`: scos parametrul, `update-grub`, verificat că jurnalul arată `PME+` fără
  el, repetată proba. Nu trebuie uitat: pe un kernel reparat trece peste ce hotărăște kernelul despre serviciile PCIe;
- [ ] apoi, eventual, cererea către `stable@vger.kernel.org` pentru kernelurile mai vechi;
- [ ] portul dinspre touchpad: proba cu alt adaptor USB 3.

**Netestat:** dispozitive Thunderbolt (PCIe), HDD-ul de la care a pornit totul și consumul pe baterie. Suspendarea nu se testează: e
blocată intenționat pe acest laptop.

### Driverul audio: [davidjo/snd_hda_macbookpro](https://github.com/davidjo/snd_hda_macbookpro)
- **Deschis:**
  - [#189](https://github.com/davidjo/snd_hda_macbookpro/pull/189), al nostru, din 14 iun, `mergeable`, fără răspuns de la
    davidjo: scriptul folosește întâi sursa locală `linux-source-<X.Y>`, nu descărcarea de pe kernel.org;
  - [#233](https://github.com/davidjo/snd_hda_macbookpro/pull/233), al lui dmcken: `dkms.conf` alege numele și locul modulului
    după kernel. Fără el, pe trixie (6.12) build-ul DKMS pică, inclusiv cu un kernel 7.3.4 din backports alături. Cu el,
    compilează pe ambele (testat în chroot, `revizie-scripts-23nov/trixie/`). Comentariul nostru de sprijin e postat pe 24 nov
    ([#233](https://github.com/davidjo/snd_hda_macbookpro/pull/233#issuecomment-7126078342));
  - [#238](https://github.com/davidjo/snd_hda_macbookpro/pull/238), al lui giskarda: compilarea de la 7.3.6 în sus. E
    versiunea instalată acum. Întrebarea noastră din 30 nov, de ce nu e acceptat, n-are răspuns de la davidjo; mai mulți
    utilizatori au confirmat de atunci că merge.
- **Închis:** [#187](https://github.com/davidjo/snd_hda_macbookpro/issues/187), închis de Viorel pe 6 oct.
- **Corectat pe 23 nov, precizat pe 24 nov:** afirmația „kernel.org dă 404 pentru seriile EOL”, pe
  [#187](https://github.com/davidjo/snd_hda_macbookpro/issues/187#issuecomment-7105924092) și
  [#189](https://github.com/davidjo/snd_hda_macbookpro/pull/189#issuecomment-4881034632). Vezi
  [7.9](#79-️-sursele-sunetului-la-fiecare-upgrade-de-kernel).

### Camera: [patjak/facetimehd](https://github.com/patjak/facetimehd)
**Release:** niciunul după 0.7.2 (tag 54fb8f25, 25 aug). Din cele 20 de PR-uri integrate, **#328 și #330 sunt în 0.7.2**;
restul sunt doar în `master` (verificat cu compare față de tag).

**Integrate:**

| PR | Ce repară | Integrat |
|---|---|---|
| [#328](https://github.com/patjak/facetimehd/pull/328) | un `break` lipsă și numărul de buffere fixat în cod | 25 aug |
| [#329](https://github.com/patjak/facetimehd/pull/329) | controalele setate înainte de STREAMON se aplică | 4 sep |
| [#330](https://github.com/patjak/facetimehd/pull/330) | `y1` în comanda de crop | 25 aug |
| [#331](https://github.com/patjak/facetimehd/pull/331) | ENUM_FRAMESIZES raportează dimensiunile acceptate; Chromium și libwebrtc nu suportau intervalul. Anularea propusă pe 4 nov nu s-a făcut: #364 (alt autor, 20 nov) adaugă dimensiunea nativă, iar codul a rămas | 5 oct |
| [#332](https://github.com/patjak/facetimehd/pull/332) | un timeout de firmware nu mai omoară camera până la reîncărcarea modulului | 4 sep |
| [#333](https://github.com/patjak/facetimehd/pull/333) | refuzul USERPTR care pierdea offsetul; **înlocuit pe 14 oct de [#355](https://github.com/patjak/facetimehd/pull/355)** (pschatzmann), pentru că strica PipeWire 1.0.5 din Ubuntu 24.04 | 5 sep |
| [#334](https://github.com/patjak/facetimehd/pull/334) | așteptarea AE: 200 ms în loc de o secundă | 26 sep |
| [#338](https://github.com/patjak/facetimehd/pull/338) | crop centrat, cu aspectul ieșirii | 26 sep |
| [#340](https://github.com/patjak/facetimehd/pull/340) | așteptarea blocării PLL S2 și propagarea erorilor de inițializare | 25 sep |
| [#342](https://github.com/patjak/facetimehd/pull/342) | CREATE_BUFS cu limite | 5 oct |
| [#343](https://github.com/patjak/facetimehd/pull/343) | rate ISP limitate, parametri raportați corect | 5 oct |
| [#344](https://github.com/patjak/facetimehd/pull/344) | AE poate reduce rata în lumină slabă | 5 oct |
| [#345](https://github.com/patjak/facetimehd/pull/345) | plafonul de buffere de captură: 4 → 8 | 5 oct |
| [#347](https://github.com/patjak/facetimehd/pull/347) | dreptunghiul senzorului prin G_SELECTION | 5 oct |
| [#348](https://github.com/patjak/facetimehd/pull/348) | calibrarea senzorului 0x248 | 26 sep |
| [#350](https://github.com/patjak/facetimehd/pull/350) | un mesaj când lipsește fișierul de calibrare | 29 sep |
| [#351](https://github.com/patjak/facetimehd/pull/351) | calibrarea MacBook Air aleasă după numele produsului | 26 sep |
| [#352](https://github.com/patjak/facetimehd/pull/352) | refuzul ferestrelor de crop pe care interfața senzorului nu le acceptă | 26 sep |
| [#353](https://github.com/patjak/facetimehd/pull/353) | curățarea după un `start_streaming()` eșuat | 5 oct |
| [#354](https://github.com/patjak/facetimehd/pull/354) | declararea fișierelor de calibrare, pentru initramfs | 29 sep |

**PR-urile noastre deschise**, toate fără răspuns de la patjak (ultima lui integrare e din 20 nov):
- [#360](https://github.com/patjak/facetimehd/pull/360): ENUM_FRAMEINTERVALS listează ratele acceptate de S_PARM;
- [#356](https://github.com/patjak/facetimehd/pull/356), Draft: aruncă primele două cadre în loc să blocheze STREAMON;
- [#374](https://github.com/patjak/facetimehd/pull/374): verifică dacă lipsește obiectul întors de CMPE;
- [#375](https://github.com/patjak/facetimehd/pull/375): formular pentru problemele camerei și un colector de diagnostic;
- [#379](https://github.com/patjak/facetimehd/pull/379): marchează bufferele ca puse în coadă înainte de a le trimite la pornire.

**Issue-uri deschise ale noastre sau cu răspunsul nostru:** [#361](https://github.com/patjak/facetimehd/issues/361)
(versiunea din `dkms.conf`, tot 0.7.0.1 în `master`), [#298](https://github.com/patjak/facetimehd/issues/298),
[#326](https://github.com/patjak/facetimehd/issues/326), [#370](https://github.com/patjak/facetimehd/issues/370) și
[#373](https://github.com/patjak/facetimehd/issues/373) (așteptăm răspunsul raportorilor),
[#253](https://github.com/patjak/facetimehd/issues/253), [#299](https://github.com/patjak/facetimehd/issues/299).
[#369](https://github.com/patjak/facetimehd/issues/369) s-a închis pe 24 nov.

**PR-uri ale altora, unde am făcut recenzie:**
- [#371](https://github.com/patjak/facetimehd/pull/371) (jonathanmaxberman, până la 16 buffere): autorul a răspuns pe 30
  dec la cele patru întrebări și a pus un program de test; **așteaptă răspunsul nostru**;
- [#372](https://github.com/patjak/facetimehd/pull/372) (jonathanmaxberman, oprirea camerei când nu e folosită): a răspuns la
  recenzie pe 15 dec; versiunea nouă, rebazată peste #378, a fost testată de ludohirst pe 1 ianuarie;
- [#357](https://github.com/patjak/facetimehd/pull/357) (jerrinot, expunere manuală): retestat de noi pe 5 dec; patjak a cerut
  refacerea istoricului de commituri.

**Firmware ([patjak/facetimehd-firmware](https://github.com/patjak/facetimehd-firmware)):**
- integrate pe 6 nov:
  - [#14](https://github.com/patjak/facetimehd-firmware/pull/14): avertismentele shellcheck și fișierele de calibrare
    extrase și din Boot Camp;
  - [#16](https://github.com/patjak/facetimehd-firmware/pull/16): mesaj clar când cpio nu poate despacheta driverul 1.43.0;
- release: niciunul după v1.1.0;
- `make` instalează implicit 5.60.0.

### PipeWire ([pipewire/pipewire](https://gitlab.freedesktop.org/pipewire/pipewire))
**Bilanț:** 26 de MR-uri integrate, 0 deschise, 3 închise fără integrare. Ultimul release stabil e **1.6.12** (26 nov);
forky are 1.6.12. Ciclul 1.7 era anunțat de Wim pentru decembrie
([#5611](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/5611)); pe 2 ianuarie nu există încă o versiune 1.7.
Niciun commit de-al nostru nu a fost anulat în master.

**În release:**
- [!2950](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2950), din 1.6.9: v4l2 oferă dimensiunea de cadru
  pe care sursa o produce nativ;
- [!2963](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2963), din 1.6.9: v4l2 continuă cu celelalte
  controale când unul nu se poate citi;
- [!2986](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2986), din 1.6.9: v4l2 păstrează tipul media al
  filtrului când acesta nu numește un format;
- [!2964](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2964), din 1.6.11 (backport
  [!3078](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3078)): v4l2 raportează pasul unei dimensiuni
  stepwise, nu maximul;
- [!3079](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3079), din 1.6.11: tipurile argumentelor
  `SPA_POD_Long` și tipul câmpului `props.volume`.

**Din 1.6.12** (verificat după titlurile commiturilor dintre 1.6.11 și 1.6.12):
- [!2934](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2934): v4l2 nu mai citește dincolo de bufferele
  primite;
- [!2954](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2954): un singur control care nu se poate citi nu
  mai strică toată enumerarea Props;
- [!2965](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2965) (cu !2966): două defecte la conversia unei
  alegeri SPA în GstCaps;
- [!3013](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3013): v4l2 sare peste un buffer scos din coadă
  care n-a fost pus în ea;
- [!3077](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3077): conversia formatelor video și potrivirea
  la enumerare;
- [!3097](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3097): testul DMA-BUF și modificatorii pe 32 de
  biți;
- toate prin backport-ul [!3098](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3098), integrat pe 3 nov;
- plus [!3191](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3191): `stream` nu mai crapă când ieșirea
  „reliable” n-are buffer I/O. A intrat ca `79335396e`, adus de Wim: doar corectura, fără test.

**Doar în master:**
- [!2933](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2933): client-node verifică flag-ul READ la
  enumerarea parametrilor;
- [!2935](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2935),
  [!2941](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2941),
  [!2951](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2951): `pipewiresrc`, adică reparațiile pentru
  înghețarea camerei:
  - copiază ultimul buffer liber în loc să blocheze;
  - nu reciclează un buffer ținând lacătul buclei;
  - nu repornește fluxul când caps-urile încă se potrivesc;
- [!2985](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2985): pe legăturile de captură decide numărul de
  buffere al consumatorului;
- [!2998](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2998): v4l2 enumeră formatele, apoi filtrează.
  Pe 6 oct Wim a semnalat că pornirea camerei lui a urcat de la sub o secundă la 5; a rezolvat-o pe 7 oct, cu citirea din
  cache (`20e81171b`);
- [!3044](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3044) și
  [!3045](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3045): impl-port cade pe nod când cache-ul de
  parametri nu poate răspunde (repară #5517), plus comentariul de documentație. În aceeași zi Wim a scos citirea directă din
  nod (`f386ad2c8`) și a păstrat restul;
- [!3185](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3185),
  [!3189](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3189): bufferele de ieșire reciclate se întorc la
  producător, în `stream` (P02) și în `filter`;
- [!3198](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3198): referințele Busy echilibrate pentru
  fluxurile de intrare (P01);
- [!3199](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3199): `videotestsrc` distruge timerul prin bucla
  care îl deține (P07).

**Închise fără integrare:**
- [!2966](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2966): absorbit în !2965;
- [!2980](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2980): retras; !2985 repară negocierea;
- [!3046](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3046): Wim a integrat propria variantă,
  `f2ce6ab0a` + `c04bf4fd8`.

**De făcut / de testat:**
- înghețarea Snapshot pe 1.6.9, 1.6.11 și 1.6.12, nemăsurată din nou. De ce mai multe buffere doar amână blocarea:
  [3.1](#31-cauza-rădăcină-așa-cum-e-ea);
- patch-uri locale rămase: P08 (decizii deschise), P04/P10 (cu Wim), P05, P11. Rebazarea pe master e neverificată;
- [!3117](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3117) (Cryolitia) atinge `bf3951eb0` (!2935): de
  citit de Viorel.

### WirePlumber ([pipewire/wireplumber](https://gitlab.freedesktop.org/pipewire/wireplumber))
- **În release:** [!934](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/934): spa-device rulează
  teardown-ul pe contextul clientului care îl deține. Integrat în master pe 22 oct; același commit e în **0.5.19**, așa că
  backport-ul nostru [!936](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/936) a fost închis.
- **În release, din 0.5.20** (integrate pe 25 nov, aduse în 0.5 de Julian):
  - [!963](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/963): object anulează feature-urile la o
    activare eșuată sau anulată;
  - [!971](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/971): global-proxy păstrează globalul din
    registru când proxy-ul e distrus.
- **Doar în master:**
  - [!964](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/964): stream-link refă legătura după
    înlocuirea externă a portului (23 nov);
  - [!965](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/965): find-defined-target respectă țintele de
    mutare explicite (23 nov);
  - `74e49995` (2 nov, prin [!895](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/895) al lui Julian):
    activează fluxurile video fără EnumFormat.
- **Bilanț:** 5 MR-uri integrate, 0 deschise, 1 închis (!936).
- **De făcut:** B2 pe 0.5 cere o variantă separată, dacă se dorește.

### Browsere
- **Chromium/WebRTC:**
  - integrate: [8648509](https://chromium-review.googlesource.com/c/chromium/src/+/8648509),
    [511140](https://webrtc-review.googlesource.com/c/src/+/511140), [511141](https://webrtc-review.googlesource.com/c/src/+/511141),
    [511160](https://webrtc-review.googlesource.com/c/src/+/511160); în Chrome M159, stable pe 8 dec (verificat după
    pozițiile commit-urilor, 20 nov);
  - [518261](https://webrtc-review.googlesource.com/c/src/+/518261), 0001, integrat pe 23 nov (main@{#49360}), și
    [518440](https://webrtc-review.googlesource.com/c/src/+/518440), 0002, integrat pe 26 nov (`8b18c719ae`): ratele de
    cadre din intervale. Ambele sunt în ramura Chrome M160, stable programat pe 5 ianuarie 2027;
  - [517620](https://webrtc-review.googlesource.com/c/src/+/517620), al lui Jan Grulich, integrat pe 23 nov.
- **În review:** nimic.
  - De testat: proba Chromium (exact 30 pe 15–60, 90 pe 30–120) și captura cu WirePlumber 0.5/master.
- **Firefox:** [bug 2085509](https://bugzilla.mozilla.org/show_bug.cgi?id=2085509), FIXED în Firefox 163, programat
  pe 12 ianuarie 2027. Are toate cele trei corecturi (511140, 511141, 511160): prima prin D343945, toate prin actualizarea
  libwebrtc din 23 nov. 518261, 518440 și 517620 sunt în Firefox 164, programat pe 26 ianuarie.

### Kernel și Debian
- **x86/KMSAN v2** (4 patch-uri, 1 nov): Acked-by de la Hildenbrand și Rapoport pe 3/4, ambele din 1 nov. De atunci
  niciun mesaj în arhiva LKML; nu e în mainline sau linux-next.
- **Debian dkms:** [!8](https://salsa.debian.org/debian/dkms/-/merge_requests/8), adus la **3.5.3** pe 1 ianuarie, `mergeable`,
  fără răspuns de la maintaineri; raportul însoțitor e [#1156409](https://bugs.debian.org/1156409). Debian are tot 3.2.2-1.
  Fără răspuns nou: [#1076269](https://bugs.debian.org/1076269), [#1035707](https://bugs.debian.org/1035707),
  [#1136992](https://bugs.debian.org/1136992) și [#1152948](https://bugs.debian.org/1152948).
- **Debian git-buildpackage:** [!112](https://salsa.debian.org/agx/git-buildpackage/-/merge_requests/112): șterge numai
  directorul de export creat de rularea curentă ([#1156414](https://bugs.debian.org/1156414)). Deschis, fără răspuns.

### dkms ([dkms-project/dkms](https://github.com/dkms-project/dkms))
- **În release, din 3.5.3** (29 dec): [#632](https://github.com/dkms-project/dkms/pull/632): spune cum se înscrie certificatul
  când Secure Boot îl cere.
- **Doar în `main`**, pentru 3.6:
  - [#630](https://github.com/dkms-project/dkms/pull/630): avertismentul despre `CLEAN` apare și la `CLEAN="true"`;
  - [#633](https://github.com/dkms-project/dkms/pull/633): refuză numele și versiunile care nu pot fi folosite ca director.
- **Deschise**, trimise pe 1 ianuarie, testele trec, fără comentarii:
  - [#636](https://github.com/dkms-project/dkms/pull/636): ține evidența modulelor instalate și le dezinstalează numai pe acelea;
  - [#637](https://github.com/dkms-project/dkms/pull/637): pune la adăpost modulele care aparțin unui pachet .deb;
  - [#638](https://github.com/dkms-project/dkms/pull/638): merge din nou fără `/proc`;
  - [#639](https://github.com/dkms-project/dkms/pull/639): `add --force` nu mai șterge sursa primită.
- **Închise fără integrare:** [#627](https://github.com/dkms-project/dkms/pull/627), înlocuit de #630, și
  [#631](https://github.com/dkms-project/dkms/pull/631), înlocuit de
  [#635](https://github.com/dkms-project/dkms/pull/635) al lui scaronni.

---

## Stare upstream verificată — 2 ianuarie 2027, 07:00 EET

Citire live, numai GET, începută la 06:49. Detaliile sunt în secțiunile de mai sus.

**Bilanț:** 62 de contribuții integrate (PipeWire 26, WirePlumber 5, facetimehd 20, facetimehd-firmware 2, dkms 3, WebRTC 5,
Chromium 1), 12 deschise plus seria KMSAN, 7 închise fără integrare.

**Ce s-a mișcat de la 23 noiembrie:**
- [x] **WirePlumber !963 și !971** integrate pe 25 nov și incluse în 0.5.20.
- [x] **WebRTC 518440** integrat pe 26 nov, în Chrome M160.
- [x] **Firefox 163** are toate cele trei corecturi pentru camera prin PipeWire.
- [x] **dkms:** #630, #632 și #633 integrate; #636–#639 deschise.
- [x] **facetimehd #369** închis; #374, #375 și #379 trimise.

**Integrate, apoi schimbate.** Niciuna nu a fost anulată cu un „Revert” în `master`:
- facetimehd #333: refuzul bufferelor nealiniate și oprirea USERPTR, înlocuite prin #355;
- facetimehd #331: anularea s-a discutat, dar nu s-a făcut; #364 l-a completat;
- PipeWire !3044: Wim a scos citirea directă din nod și a păstrat restul.

Revertul legat de PipeWire #5611 (WirePlumber !967, anulat prin !974 pe 30 nov) e al modificării lui Julian, nu al
uneia de-a noastre.

**Deschise:**
- [ ] facetimehd #371: răspunsul către jonathanmaxberman și rularea programului lui de test.
- [ ] facetimehd #372: recitirea versiunii noi, opțional.
- [ ] Așteaptă recenzie: dkms #636–#639, facetimehd #360, #374, #375, #379 și #356 (Draft), snd_hda_macbookpro #189, Debian
  dkms !8, git-buildpackage !112, seria KMSAN v2.
- [ ] Fără răspuns: PipeWire #5481, facetimehd #361.
- [ ] PipeWire !3117 (Cryolitia): deschis, fără comentarii; de citit de Viorel.

---

## Stare upstream verificată — 23 noiembrie 2026, 12:56 EET

Citire live, doar GET, pornită la 10:56:47 UTC. „Nou” înseamnă după 20 nov 17:21 EET (15:21:44 UTC), ultima citire.
- **Ce am citit:**
  - GitHub (64 de fire și notificările), GitLab freedesktop (49), Salsa (3), GNOME (2);
  - Gerrit WebRTC și Chromium (după id-ul de cont);
  - Bugzilla 2085509 și 2069473, BTS #1076269 și #1035707;
  - lore (căutarea „kmsan” și firul seriei v2), git.kernel.org (mainline și linux-next, cu control pozitiv).
- **Date:** [`pipewire-5363/rezultate/urmarire-pr-23nov/`](/home/vik/scripts/pipewire-5363/rezultate/urmarire-pr-23nov/).

**Ce s-a mișcat de la 20 noiembrie:**
- [x] **PipeWire: cele 5 MR-uri ale seriei sunt integrate de Wim**, cu patch-uri și mesaje identice cu ce am trimis (patch-id
  verificat):
  - !3185 (P02): e0c984695, 22 nov;
  - !3189 (pw_filter): 4b2d052af, 23 nov la 08:21 UTC;
  - !3191 (P06): e49b9994e, la 08:23 UTC;
  - !3198 (P01): dfbb263e7, la 09:31 UTC. Înainte, Viorel a împins rebase-ul 0c1d524db; conflictul era în `test/meson.build`,
    cu !3191. Testat pe ambele laptopuri: martorul pică în toate 3 cazurile, rebase-ul trece 74/74;
  - !3199 (P07): 0cb09a070, la 09:34 UTC.
  - **În 1.6** Wim a adus !3191 ca 79335396e: doar corecția din `stream.c`, fără test, cu autor Wim.
  - **P02 e acum reparat upstream**, prin !3185.
- [x] **WebRTC: 517620 (Jan Grulich) integrat** pe 23 nov, la 08:12 UTC (a222406d49ec).
  - **518261 (0001):** PS2 urcat la 10:12 UTC: rebase pe main plus comentariul de test corectat. **Ilya Nikolaevskiy
    Code-Review+1** la 10:39 UTC.
  - **518440 (0002), CL nou, dependent de 518261:** urcat la 10:15 UTC, după corectarea regresiei găsite de auditor (interval
    de rate fără limită de sus; banc de filtru SPA pe PipeWire master, 1.6 și 1.4). **Ilya Code-Review+1** la 10:46 UTC.
  - **Ambele:** Code-Owners îndeplinit; Code-Review și Review-Enforcement încă neîndeplinite; niciun comentariu inline;
    Commit-Queue nepornit.
  - Date: `pipewire-5363/rezultate/upstream-23nov/rebase-0002/trimitere/v2/TRIMIS.md`.
- [x] **facetimehd #369:** raportorul (richtw370, 22 nov, 02:06 UTC) confirmă că, pe versiunea nouă, Chrome și Caprine merg.
  Issue-ul e încă deschis.
- [x] **facetimehd:** pe 20 nov, între 16:33 și 17:26 UTC, patjak a închis #199, #297, #303, #306 și #363, după comentariile
  lui Viorel că pot fi închise.
- [x] **Kernel 7.3.5-1 instalat pe MacBook.** DKMS a construit facetimehd, snd_hda_macbookpro și v4l2loopback pentru 7.3.5
  (`/var/log/apt/term.log`). Rulează încă 7.2.15: repornirea nu s-a făcut.

**Fără schimbare:**
- **WirePlumber !963, !964, !965:** deschise, CI verde, mergeable, fără comentarii. Master WP e tot c6a331d2 (21 nov).
- **PipeWire:** #5481 neschimbat. !3117 (Cryolitia, atinge `bf3951eb0`): deschis, 0 comentarii, neschimbat din 13 nov.
- **facetimehd:** #360, #356 (Draft) și #361 fără activitate externă. Master tot `4159eef0` (#364); facetimehd-firmware
  master tot `961774d`.
- **Debian:** dkms !8 fără activitate. BTS #1076269 și #1035707 identice octet cu octet.
- **KMSAN v2:**
  - niciun mesaj nou pe fir din 1 nov (12 mesaje; Acked-by Hildenbrand și Rapoport pe 3/4);
  - nu e nici în mainline, nici în linux-next. Căutare după subiect, cu control pozitiv: „KMSAN: fix memset() when using
    fortify-source, again” e găsit în ambele;
  - activitatea „kmsan” nouă de pe lore e a altora: seria v5 a lui Hao Ge, Muchun Song, Matt Fleming, backport-uri stable.
- **Mozilla:** 2085509 are doar comentariul de închidere (20 nov, 15:57 UTC); 2069473 e neschimbat.
- **Restul:** snd_hda_macbookpro #189 deschis. GNOME: nimic. Chromium 8648509 și WebRTC 511140, 511141, 511160 sunt
  integrate, fără mesaje noi.

**A doua trecere (23 nov, 13:09–13:15 EET): ce lipsea din prima.** Date în `urmarire-pr-23nov/trecerea2/`.
- **Codul lui Viorel modificat de alții:** nicio linie. Verificat cu blame pe liniile șterse sau schimbate de fiecare commit
  nou:
  - PipeWire master `ae121341..f8d4c2973`, 1.6 `24a70733..79335396e` și WirePlumber master `6354aaf4..c6a331d27`;
  - singurul commit care atinge linii de-ale lui e al lui însuși (4b2d052af, `test-stream-reuse.c`).
- **MR-uri deschise ale altora:** din 62 PipeWire, doar !3117 atinge cod de-al lui Viorel (2 linii), neschimbat. Din 19
  WirePlumber, niciunul.
- **Issue-uri noi:**
  - PipeWire are 3, dintre care unul în zona noastră: **#5603**, `'source->loop == &impl->loop' failed … remove_from_poll()`
    în `client-node`, după epuizarea descriptorilor (1.6.11). E închis ca duplicat al lui #5596, reparat de Wim (`f30af45bc`,
    `2e61919a`, 17–18 nov). E aceeași aserție ca la P07, dar alt cod; nu e al nostru.
  - WirePlumber: 0.
  - #5582, #5586 și #5593 sunt neschimbate.
- **facetimehd:**
  - în afara lui #369, nimic de la alții;
  - #253 și #299 sunt încă deschise, deși Viorel a scris pe 20 nov că pot fi închise;
  - #370 și #360 n-au răspuns la mesajele lui Viorel din 21 nov;
  - pe lore, niciun mesaj „facetimehd” după 20 nov (control: 6 mesaje în 1–10 nov).
- **Chromium 40252886:** ultima activitate pe 30 oct (comentariul nostru); parserul de timpi validat pe această dată.
- **Mozilla Phabricator:** D343942 și D343946 tot Accepted, neintegrate (control: D343945 apare Closed).
- **Versiuni:**
  - niciun tag nou (PipeWire 1.6.11, WirePlumber 0.5.19);
  - **Debian sid are acum pipewire 1.6.11-1/-2**, forky are tot 1.6.9-2;
  - dkms e tot 3.2.2-1, deci !8 rămâne neintegrat.
- **Alte depozite** (snd_hda_macbookpro, MacBookPro14.1, facetimehd-firmware): nicio activitate. snd_hda #189 e
  `mergeable`, dar `blocked`. Firul KMSAN v1: nimic nou.
- **Înainte de repornire:**
  - GRUB pornește implicit `vmlinuz-7.3.5+deb14-amd64`;
  - `dkms status`: facetimehd, snd_hda_macbookpro și v4l2loopback sunt `installed` pe 7.3.5;
  - changelog-ul Debian 7.3.5-1 conține „wifi: brcmfmac: map msgbuf RX packet IDs bidirectional (Closes: #1153595)”, adică
    `7ed5dce55fa8`, reparația regresiei WiFi din 7.3.4;
  - niciun proces de test rămas.

**Deschise:**
- [ ] **WebRTC 518261 și 518440:** așteaptă încă o aprobare și Commit-Queue.
  - Amânate: proba Chromium (exact 30 pe 15–60, 90 pe 30–120) și captura cu WirePlumber 0.5/master.
- [ ] WirePlumber !963–965: așteaptă recenzie.
- [ ] facetimehd #369: raportorul confirmă reparația; Viorel poate propune închiderea.
- [ ] facetimehd: Viorel decide continuarea pentru #364/#331.
- [ ] PipeWire !3117: de citit de Viorel (atinge `bf3951eb0`).
- [ ] WirePlumber 0.5: B2 are nevoie de o variantă separată, dacă se dorește pe 0.5.
- [ ] PipeWire 1.6.12, cu commit-urile nepublicate (acum și 79335396e).
- [ ] **Kernel 7.3.5:** repornire, care e pregătită (GRUB, DKMS, reparația brcmfmac în pachet). După ea: boot, WiFi,
  `DMAR: [DMA` în jurnal, camera și sunetul.
- [ ] facetimehd #253 și #299: încă deschise după propunerea de închidere a lui Viorel.
- [ ] **Patch-urile locale:** P01, P02, P06, P07 și pw_filter sunt acum upstream. Rămân P08 (decizii deschise), P04/P10 (cu
  Wim), P05 și P11. Rebazarea pe master-ele noi nu e verificată.

---

## Stare upstream verificată — 20 noiembrie 2026, 17:21 EET

Citire live, doar GET, pornită la 15:21:44 UTC. „Nou” înseamnă după 6 nov 13:47 EET, ultima citire.
- **Ce am citit:** GitHub (59 de fire și notificările), GitLab freedesktop (41), Salsa (3), GNOME (2), Gerrit (după id-ul
  de cont), Bugzilla 2085509 și 2069473, BTS #1076269 și #1035707, lore (subiectul „kmsan”, de la 1 nov).
- **Date:** [`pipewire-5363/rezultate/urmarire-pr-20nov/`](/home/vik/scripts/pipewire-5363/rezultate/urmarire-pr-20nov/RAPORT.md).

**Ce s-a mișcat de la 6 noiembrie:**
- [x] **Mozilla 2085509 (al nostru): backport-ul în Firefox a pornit.**
  - Viorel a cerut un răspuns pe 16 nov („ping ?”). Pe 17 nov, alt utilizator a confirmat defectul în Firefox 158, cu
    v4l2loopback la 2560×1440.
  - Pe 18 nov, Robert Mader a întrebat dacă Viorel trimite backport-urile sau le preia altcineva. Le-a preluat Jan Grulich
    (Red Hat), în 3 revizii Phabricator, r=pehrsons: D343942 (Reject unusable PipeWire frame chunks), D343945 (Handle
    PipeWire camera size choices), D343946 (Order PipeWire capture checks around callbacks). Bug-ul a trecut din
    UNCONFIRMED în ASSIGNED.
  - **D343945 e pe autoland din 20 nov, 07:19 UTC** (`36f5cb7d1f4c`, din commit-ul WebRTC `90148194b939`). Viorel a fost
    adăugat în `third_party/libwebrtc/AUTHORS`. Celelalte două nu sunt încă împinse.
  - Firefox `main` = 163.0a1.
- [x] **facetimehd #364 (alex-tw-lam): integrat de patjak pe 20 nov, 09:03 UTC** (`4159eef0`, acum master).
  - Patjak nu a revenit la #331. `ENUM_FRAMESIZES` dă acum dimensiunea nativă ca DISCRETE la index 0 și păstrează
    intervalul STEPWISE la index 1. Ultimul comentariu dinaintea integrării (dsr-265, MacBookPro12,1, Chrome 158) descrie
    o listă de 5 dimensiuni DISCRETE, nu varianta din #364.
  - **De verificat:** după `vidioc-enum-framesizes.rst`, STEPWISE răspunde doar la index 0, iar un DISCRETE la index 0
    înseamnă că urmează tot DISCRETE. Specificația nu prevede amestecul. **Corectat după a treia trecere:** amestecul l-am
    măsurat chiar noi pe 1 nov, în comentariul lui Viorel de pe #364 (MacBookPro14,1, master + #359 + #360 + #364):
    `v4l2-compliance` 48/48 → 44/48, iar GStreamer `v4l2src` raportează o dimensiune falsă 320x1296.
  - Revenirea locală la #331 (`revert-331-for-release`, `a4bd69a`) a fost depășită de alegerea upstream.
  - Încă nicio versiune nouă: ultimul tag e 0.7.2, iar master are tot `PACKAGE_VERSION=0.7.0.1` (#361).
- [x] **Kernel 7.3.4, WiFi mort pe MacBook (17 nov)**: regresie brcmfmac (`f0ba5fd51ff2`), reparată de `7ed5dce55fa8` în
  stable 7.3.5. Notă: `/home/vik/scripts/wifi-kernel-7.3.4-17nov/NOTA.md`.
  - Viorel a scris pe Salsa `kernel-team/linux!2169` la 17:33 UTC. Carnil a adăugat „Update to 7.3.5” la 18:01 și a
    integrat MR-ul la 19:20 UTC.
  - **Debian 7.3.5-1 e în unstable; forky are încă 7.3.4-1** (madison). MacBook-ul rămâne pe 7.2.15 până vine 7.3.5.
- [x] **snd_hda_macbookpro**: pe 14 nov, David a mutat master-ul pe varianta cu mutex-uri („NOTA BENE - MAJOR CHANGE”,
  vechiul master e acum `oldmaster`) și a scris că PR-urile trebuie actualizate. #189 (al nostru, doar
  `install.cirrus.driver.sh`) rămâne deschis și integrabil fără conflicte după GitHub (`mergeable`).

**Fără schimbare:**
- Gerrit: cele 4 CL-uri sunt integrate; nici mesaje noi, nici CL-uri noi.
  - Chromium 8648509 (30 oct) intră în M159: branch pe 9 nov, stable pe **8 dec**.
  - M158 (stable 17 nov) a ramificat pe 26 oct, înainte de integrare.
- PipeWire: niciun MR de-al nostru deschis. #5481 neschimbat. Ultimele versiuni: PipeWire 1.6.11 (29 oct), WirePlumber
  0.5.19 (30 oct). Debian: pipewire 1.6.9-2, wireplumber 0.5.19-1.
- Activitatea upstream de la 6 nov, niciun commit de-al nostru:
  - PipeWire master: 120 de commit-uri (62 Brad Smith, portări BSD; 38 Wim);
  - PipeWire 1.6: 19;
  - WirePlumber master: 36 (Julian: WpClientContext, WpRegistry public, „lib: remove the deprecated API”);
  - WirePlumber 0.5: 1.
- facetimehd #360 (rate FPS), #356 (Draft) și #361: nicio activitate. facetimehd-firmware: master tot `961774d`.
- Debian dkms !8: deschis, mergeable, CI reușit, fără comentarii din 12 oct. Debian are tot dkms 3.2.2-1. BTS #1076269
  și #1035707: identice octet cu octet.
- KMSAN v2: niciun mesaj nou pe serie din 1 nov și nu e în mainline. Sesiunea KMSAN e separată.
- Mozilla 2069473 (neschimbat din 14 sep), MacBookPro14.1 #3, GNOME Snapshot, v4l2loopback #659: neschimbate.

**Patch-urile locale (netrimise), aplicate pe master-ele de azi.** E doar aplicare textuală, cu `git merge-tree`, fără
compilare și fără teste
([detaliu](/home/vik/scripts/pipewire-5363/rezultate/urmarire-pr-20nov/aplicabilitate.txt)):
- **PipeWire `local/7nov-master` (13 commit-uri) pe master `ae121341`: toate se aplică curat.**
  - **P02 tot nu e reparat upstream:** `impl_port_reuse_buffer()` pune încă bufferele OUTPUT în `queued`. Am citit funcția
    pe master.
  - B5 (`3e7d8aa0a`, deja scos din ramură) intră în conflict în `impl-port.c` și `stream.c`.
- **PipeWire `local/7nov-1.6` (6) pe 1.6 `24a70733`: curat.**
- **WirePlumber `local/7nov-p09` (P09, B1, B2) pe master `6354aaf4`: curat textual.** WirePlumber master are însă o refacere
  mare de API, deci compilarea și suitele trebuie refăcute.

**A doua trecere (20 nov, ~17:45 EET): ce lipsea din prima.** Date în `urmarire-pr-20nov/trecerea2/`.
- **Chrome M159 (stable pe 8 dec) conține toate cele 4 CL-uri**, verificat după pozițiile commit-urilor:
  - Chromium `8936c3ee` = main@{#1731301}, iar M159 a ramificat la #1739869;
  - DEPS-ul M159 aduce WebRTC main@{#49201}, iar 511160 = #49131;
  - M158 nu conține niciunul: Chromium a ramificat la #1727472, WebRTC la #49055.
  Prima trecere verificase doar CL-ul Chromium.
- **Mozilla, Phabricator:** D343945 e Closed (pe autoland). D343942 și D343946 sunt **Accepted**, adică aprobate, dar încă
  neîmpinse.
- **Ce a intrat în versiuni publicate:**
  - **PipeWire 1.6:** 16 commit-uri ale lui Viorel; 3 în 1.6.9, 5 în 1.6.11, **8 nepublicate** (așteaptă 1.6.12,
    printre ele backport-urile din !3097/!3098). Debian are 1.6.9, deci doar 3 dintre ele.
  - **PipeWire master:** 25 de commit-uri ale lui Viorel, ~9 doar pe master. Nu există încă nicio versiune scoasă din
    master (niciun tag 1.7).
  - **WirePlumber:** !934 (`73744325`) e în 0.5.19, deci și în Debian 0.5.19-1. Fixul din !895 (`74e49995`) e doar pe master,
    nepublicat.
- **Cod modificat de alții după 6 nov** (blame pe liniile șterse/schimbate de fiecare commit nou; metoda e validată pe un caz
  cunoscut, `c5cf6fad`):
  - PipeWire master și 1.6: **nicio linie scrisă de Viorel modificată sau ștearsă**.
  - WirePlumber: Julian (`535a2f62`, 10 nov) a mutat helper-ele din !934 (`lib/wp/device.c`) în API-ul generic al
    client-context. Verificarea `ctx && wp_client_context_in_thread()` a rămas.
  - facetimehd #364 adaugă cod în jurul liniilor din #331, fără să le schimbe.
- **facetimehd, ce nu prinsese colectorul** (firele nu ne implică direct):
  - **#369** (richtw370, 18 nov): „Chrome doesn't detect the camera since PR #331 (STEPWISE frame sizes)”, raport despre
    regresia noastră. #364 îl rezolvă, dar #369 e încă deschis. Lipsa YVYU de care se plânge vine din `e437469`
    (Anthony Cozamanis, 10 sep), nu de la noi.
  - **#370** (20 nov): spune că descărcarea firmware-ului dă 403. **De aici nu se reproduce:** ambele URL-uri din Makefile
    (10.12.6 combo și 10.11.5) răspund 206 cu date, la 15:43 UTC.
  - **linux-media, 6–7 nov:** Carlos Alberto a trimis facetimehd în staging. Patjak a refuzat: urcă el driverul, după ce
    golește coada de PR-uri de pe GitHub („mostly AI generated fixes”). Coada de acum: 4 PR-uri și 97 de issue-uri
    deschise.
- **Fără noutăți:** bug-ul Chromium 40252886 (ultima activitate 30 oct, comentariul cu CL-ul), depozitele proprii (niciun
  issue/PR nou), firele din fișe neacoperite de colector (!3061, !876, #4842: închise de mult).

**A treia trecere (20 nov, ~18:30 EET): ramurile PipeWire 1.6 și WirePlumber 0.5, plus MR-urile deschise.** Date în
`urmarire-pr-20nov/trecerea3/`.
- **PipeWire 1.6:** 19 commit-uri după 6 nov, toate backport-uri cu echivalent pe master. Niciunul nu e de-al nostru și
  niciunul nu atinge fișierele patch-urilor locale 1.6.
  - **Pe master, dar nu pe 1.6, în zonele noastre:** seria gst a lui Wim (`8837678ba` „don't sync to clock by default in
    pipewiresrc”, `ba6ba7d67`, `a1b8c09b6`, `1c1466553`, `3bea21b57`, `2844e96e7`), `920785731` (chunk-ul V4L2 limitat la
    lungimea bufferului, #5587) și `8d9fda865` (REPORT_BUFFERED).
  - P02 nu se aplică pe 1.6, fiindcă modul refcounted nu există acolo.
- **WirePlumber 0.5:** de la 6 nov, 1 commit (!953, Mersad: o scurgere de memorie în dynamic-rules). !934 e în 0.5.19.
  Fixul din !895 (`74e49995`) e doar pe master: API-ul WpStream e de 0.6.
  - **Patch-urile locale pe 0.5:** B1 se aplică curat. P09 intră în conflict, dar pe 0.5 nu e nevoie de el (P09 nu se
    reproduce acolo).
  - **B2 nu se poate aplica,** fiindcă `lib/wp/stream-link.c` nu există pe 0.5. Pe 7 nov reprodusesem însă B2 și pe 0.5,
    așa că acolo e nevoie de o variantă separată.
- **MR-uri deschise care schimbă linii scrise de Viorel** (blame pe `base_sha` al fiecărui MR; PipeWire 60, WirePlumber 16):
  - **Doar PipeWire !3117** (Cryolitia, 13 nov, 0 comentarii, „gst: copy borrowed MemPtr chunks before returning
    buffers”): schimbă 2 linii din `dequeue_buffer()` (`gstpipewiresrc.c`, ramura `use_pool` din `bf3951eb0`). Pe 20 nov
    scrisesem 5: unealta număra și liniile de context ale diff-ului; corectat pe 21 nov, cu două metode independente. Repară un
    crash în Snapshot (`gst_buffer_copy`). **De citit de Viorel;** reviewul pe GitLab îl face el.
- **Issue-uri PipeWire noi, în zonele noastre** (fără legătură stabilită cu codul nostru):
  - #5582 (SIGSEGV, `b->busy` nemapat în `impl_node_process_input`; Wim bănuiește `ced30cf`);
  - #5586 (ceasul pipewiresrc rămâne în urmă după renegociere; testat pe 1.6.x, nu pe master cu !2951);
  - #5593 (dequeue pe o legătură anume).
- **facetimehd: #364 ar trebui să pice `v4l2-compliance`.** În `testEnumFrameSizes()` (mirror-ul GitHub gjasny/v4l-utils)
  scrie: `if (frmsize.index) return fail("index must be 0 for stepwise/continuous framesizes")`, iar #364 dă STEPWISE la
  index 1. Asta confirmă codul de test. Rezultatul pe cameră exista deja: 44/48, măsurat de noi pe 1 nov (vezi mai sus).
  #360 și #356 se aplică fără conflict pe `4159eef0`.

**Deschise:**
- [ ] **Mozilla 2085509 e RESOLVED FIXED de pe 20 nov, 15:57 UTC (Firefox 163).** Pe mozilla-central a intrat doar D343945
  (`58245b147851`). D343942 și D343946 sunt aprobate, dar neintrate. Bug-ul e închis, deci pot fi uitate.
- [ ] facetimehd: Viorel decide continuarea pentru #364/#331 (de exemplu o listă doar DISCRETE, ca în #367). Pe
  `4159eef0` exact (fără #360) nu am remăsurat, dar funcția de enumerare e identică cu cea măsurată pe 1 nov.
- [ ] PipeWire !3117: de citit de Viorel (atinge `bf3951eb0`).
- [ ] WirePlumber 0.5: B2 are nevoie de o variantă separată, dacă se dorește pe 0.5.
- [ ] PipeWire 1.6.12, cu cele 8 commit-uri nepublicate.
- [ ] Kernel 7.3.5 în forky: boot, WiFi, `DMAR: [DMA` în jurnal.
- [ ] Patch-urile locale: rebazare, compilare și suite pe master-ele noi.

---

## Seara de 6 noiembrie — firmware, P02 și V4L2 pe master e5d3471d, suite pe 1.6/master — 17:25 EET

- [x] **Firmware 5.60.0 e o îmbunătățire reală**: la același zgomot păstrează cu 24–28 % mai mult detaliu decât 1.43.0
  netezit (testul de netezire pe capturile din 25 sep, Lenovo).
- [x] **P02 rămâne pe master e5d3471d** (refcount-ul lui Wim integrat azi): producător client `pw_stream` oprit după
  8 buffere, 4/4 cazuri pe ambele laptopuri. Mecanismul (trasa din 2 nov): `stream.c:impl_port_reuse_buffer()` pune
  returul în `queued`, nu în `dequeued`. Explicația `-ENOTSUP` din nota publică din 2 nov e infirmată — de corectat
  de Viorel în mesajul către Wim.
- [x] **V4L2 UVC pe e5d3471d**: refcounted K5/K6 nu mai opresc driverul, bufferele ținute protejate; consumatorul rapid
  pierde cadre cât timp celălalt ține (25/39 la K5, 13/39 la K6). Reliable K6 se oprește încă.
- [x] Suite pe ambele: PW master 71/71 (Lenovo: un timeout unic la `logger_journal`, 2/2 la repetare), PW 1.6 70/70,
  WP master 97/97, WP 0.5 67/67.
- [x] **Corectura P02 testată pe master 46d9214a2**: o linie în `stream.c:impl_port_reuse_buffer()` (OUTPUT → `dequeued`)
  repară producătorul client pe ambele laptopuri (149–150 producții în loc de 8, fără imagini repetate, conținut ținut
  protejat, recuperare după release); fast și suitele 71/71 neschimbate.
- [ ] Viorel: mesajul pentru Wim — P02 rămâne pe codul integrat, corectarea explicației `-ENOTSUP` din nota din 2 nov,
  rezultatul V4L2 și, dacă vrea, schimbarea de o linie (textul și codul MR-ului le scrie și le susține el).
- [x] **Sincronizare cu registrul și auditorii** (`bench-6nov-seara/SINCRONIZARE-AUDITORI.md`): P01, P06, P07 reproduse pe
  master 46d9214a2 și 1.6, ambele laptopuri; retransmiterile refcounted (P04 în al doilea audit) sunt efectul P02, nu ASan.
- [x] **Reproducere minimă P02 în C**, fără WirePlumber (`bench-6nov-seara/p02-repro-c/`), ambele laptopuri.
- [x] `pactl` instalat pe MacBook (OK Viorel).
- [x] **Restul registrului pe ramurile curente** (PW master/1.6, WP master/0.5, fără 1.4), ambele laptopuri: P09 reprodus pe WP
  master (0.5 curat); P08 reprodus la rulare (SIGSEGV în `tee_process_refcount`); P05 reprodus (SIGKILL la deținător oprește tot
  fluxul refcounted); P10 doar în reliable. Tabel unic: `bench-6nov-seara/SINCRONIZARE-AUDITORI.md`.
- [x] **P03, P04, B1–B4, mecanismul P05** (7 nov), ambele laptopuri: P03 nu se reproduce (S1, 72 de rulări curate); P04 reprodus
  nativ (23 inversiuni/caz la consumator întârziat, refcounted) — nu e artefact ASan; B4 = același mecanism (26/26 după goluri
  de 80–87 ms); P05 explicat cu gdb (Busy rămas de la consumatorul omorât); B1 reprodus pe WP master; B2 reprodus pe WP master
  și 0.5; B3 confirmat (Step × Step pierde pasul, pas față de 0, SPA → GST pierde pasul). P04/P05/reținerea rerulate cu WP
  master: identice.
- [x] **Audit, a doua trecere (7 nov)**, banc C minim fără WP, master nemodificat + 1.6, ambele laptopuri
  (`pipewire-5363/rezultate/audit-7nov/REZULTAT.md`): P04 și P08 reconfirmate fără corectura P02; P05 afectează și 1.6
  (fast: degradare permanentă); P09 cauza exactă (marcaj follow-default în `target.stream.<grup>` când ținta explicită =
  implicitul); P10 și B5 și pe 1.6; P07 64/64; anomalia Pulse nereprodusă pe AC.
- [x] **A treia trecere (7 nov, după repornire, kernele noi)**: totul se reproduce la fel; P10 mecanism găsit (tee-ul reliable
  dă bufferele înapoi doar la schimb); P05 fast și diferența MacBook/Lenovo explicate cu gdb (rata = 25 × libere/total);
  P04: saltul peste slotul ocupat văzut la rulare (breakpoint), inversiuni ≤ salturi. Citări corectate: impl-port.c:449–450, :362.
- [x] **A patra trecere + arhitectura (7 nov)**: P04 — fiecare blocaj dă inversiune sau 2 cadre pierdute; camera UVC reală:
  P04, P10, B5 reproduse, V4L2 revine după kill (P05 doar la producători pw_stream); P09 confirmat pe ALSA real; P08 natural
  neatins (rămâne cu injecție). Analiza de arhitectură, confruntată cu cei doi auditori: `pipewire-5363/rezultate/audit-7nov/ARHITECTURA.md`.
- [ ] Rămas: anomalia mutării Pulse (nereprodusă pe AC, 0/60); B3 de întrebat upstream (originea pasului); B2: cine reface
  legăturile după PortConfig; banc: observatorul de graf nu citește `pw-dump --monitor` 1.6; Bluetooth cu Viorel.
- [x] **Cutia neagră repusă (7 nov)**: stătea oprită din 26 oct (script lipsă din dosarul de lucru). Capturile copiate întâi
  în arhiva Lenovo (md5 60/60), scriptul în `/usr/local/lib/cutie-neagra/`, unitatea arată acolo. Nota:
  `pipewire-5363/rezultate/cutie-neagra-7nov/NOTA.md`.

[Raport](/home/vik/scripts/pipewire-5363/rezultate/bench-6nov-seara/RAPORT.md).

---

## facetimehd: pregătire pentru versiunea nouă + curățenie — 6 noiembrie 2026, 15:45 EET

- [x] Măsurat pe master, master + revert #331, + #360 și 0.7.2 (martor): 0.7.2 dă 51/57, ~30 WARNING în kernel și nu
  încarcă set file 1571; master 57/57 curat; revertul readuce doar eșecul „Scaling” din 0.7.2 (56/57); #360 se aplică
  curat pe ambele. Chromium: reparația abia în 159 (Canary), stabil programat pe 8 dec.
- [ ] **Decizia lui Viorel:** push `revert-331-for-release` (local, `a4bd69a`) + PR, apoi comentariul pe #364 (texte
  gata în raport). Signed-off-by: îl adaugă el, dacă vrea.
- [x] Curățenie copii facetimehd/firmware pe MacBook: 19 arbori șterși, la 60 doar produsele de compilare; 551 MB
  eliberați; commiturile nepublicate salvate în `curatenie/commituri-nepublicate-*.bundle` (verificate, refăcute).
  Arhiva vechiului driver pr359-pr360 ștearsă (refăcută identic din git întâi).
- [ ] **Diseară, pe Lenovo:** (1) testul de netezire pe capturile 1.43.0/5.60.0 din 25 sep (în
  `Lenovo:/home/vik/arhiva-macbook-24oct`): netezit 1.43.0 până la zgomotul lui 5.60.0, cât detaliu rămâne?
  Răspunde dacă 5.60.0 e o îmbunătățire reală sau doar netezire; (2) aceeași verificare a copiilor facetimehd pe Lenovo.
- [ ] De hotărât de Viorel: Chromium (60 GB), Firefox (12 GB) — toate CL-urile sunt integrate; neatinse.

[Raport](/home/vik/scripts/pipewire-5363/rezultate/facetimehd-master-6nov/pregatire-release/RAPORT.md),
[curățenie](/home/vik/scripts/pipewire-5363/rezultate/facetimehd-master-6nov/curatenie/stergeri.log).

---

## Camera: driver și firmware master — 6 noiembrie 2026, 14:58 EET

- [x] **Driver zilnic = upstream master `4e588ae9`** (DKMS `0.7.2-master-4e588ae9`, kernelurile 7.2.12 și 7.2.11);
  `0.7.2` construit ca rezervă; `0.7.2-6dc8cd8-pr359-pr360` scos (sursa arhivată).
- [x] **Firmware 5.60.0** din facetimehd-firmware master `961774d` (`make` + `make install`); copii `firmware-5.60.0.bin`
  și `firmware-1.43.0.bin`; fișierele de calibrare neschimbate.
- [x] Teste A (master + 1.43.0) și B (master + 5.60.0) față de 17 oct: identice funcțional (57/57, 30 fps,
  calibrarea 1571); ENUM doar 30 fps (#360 nu e în master); `pipewiresrc` 150 de cadre în 5,5 s față de 9,1 s —
  cauza nestabilită.
- [ ] Opțional: comparația de imagine 5.60.0 / 1.43.0 în lumina de zi (scena din 25 sep), cu Viorel.

[Rezultat și dovezi](/home/vik/scripts/pipewire-5363/rezultate/facetimehd-master-6nov/REZULTAT.md).

---

## Stare upstream verificată — 6 noiembrie 2026, 13:47 EET

Citire live prin API (doar GET), toate proiectele: GitHub 58 de fire (+ notificările de la 31 oct, toate acoperite),
GitLab freedesktop 41, GNOME 2, Salsa 2, Gerrit 4 (owner/commentby/reviewer/cc), Mozilla 2, BTS 2, lore (seria v2 și
căutare după expeditor/destinatar). „Nou” = după 31 oct 20:58 (ultima actualizare a acestui fișier).
[Raport cu dovezi](/home/vik/scripts/pipewire-5363/rezultate/urmarire-pr-6nov-1345/RAPORT.md).

**Integrat de la 31 octombrie:**
- [x] **PipeWire !2951** (al nostru) — integrat **6 nov 08:55 UTC** de wtaymans (`97699d70`), după rebazarea de azi
  dimineață (vezi „Notă”).
- [x] **PipeWire !3097** (al nostru) — integrat 3 nov (`c5cf6fad`, `44d824ef`); **!3098** ([1.6]) — integrat 3 nov,
  9 commituri pe ramura 1.6.
- [x] **WirePlumber !895** (julian) — integrat 3 nov 12:50 UTC; fixul nostru preluat de julian („looks correct”, 2 nov),
  pe master ca `74e49995`.
- [x] **facetimehd-firmware #14** (al nostru) — integrat **6 nov 11:03 UTC** (`8464f0b6`); **#16** (al nostru, mesajul cpio pentru 1.43.0) — integrat 6 nov 12:11 UTC; master firmware `961774d`.
- [x] **facetimehd #359** (IIxauII) — integrat 3 nov: repară regresia din #343-ul nostru; #358 închis.
  #366 (debugfs) integrat 3 nov; master `4e588ae9`.
- [x] **WebRTC 511160** — integrat 3 nov, PS6 (main@{#49131}). **Toate cele 4 CL-uri Gerrit sunt integrate.**
- [x] PipeWire: **Wim a integrat refcount-ul** (`e5d3471d`, 6 nov: mod `refcounted`, un buffer în plus, reciclarea
  imediată a ultimului buffer când toate celelalte sunt în uz); **!3066 (Simon) închis** („I pushed my version now”).
  Tot azi, Wim a închis cu `e5d3471d` și **#4174** („now an optional feature”) și **#4863** („fixed now”) — fire unde
  am pus măsurători pe 16 aug. #4797, #2489, #4665 (comentariile noastre din aug) rămân deschise, fără noutăți.
- [x] PipeWire #5519 (moj, regresia „corked”): închis 26 oct — Wim a reparat pe master, raportorul a confirmat.

**Total:** PipeWire **21 de MR-uri** integrate, niciunul deschis; WirePlumber 1 (!934) + fixul din !895; facetimehd
20 de PR-uri; facetimehd-firmware 2 (#14, #16); Gerrit 4 CL-uri.

**Deschise / de urmărit:**
- [ ] **facetimehd #364** (regresia #331 în Chromium): patjak (4 nov) revine la #331 acum și îl readuce după ce
  Chrome/Firefox publice au reparația; vrea o versiune nouă și apoi driverul trimis upstream. Viorel (4 nov): fără
  obiecții. **Revenirea nu e făcută încă** pe master. De urmărit: revert, versiunea nouă (#361: master tot 0.7.0.1).
- [ ] facetimehd #360 (FPS) — 0 comentarii din 17 oct. #356 Draft, amânat.
- [ ] **KMSAN v2**: Acked-by pe 3/4 de la David Hildenbrand și Mike Rapoport (1 nov); fără răspuns x86/KMSAN.
  (Dubla apariție în lore = același Message-ID în B4 Relay și LKML, nu o trimitere dublă.)
- [ ] Mozilla 2085509: UNCONFIRMED, needinfo pe jib de la BugBot (2 nov), fără răspuns.
- [ ] Debian dkms !8 și BTS #1076269/#1035707: neschimbate din 12 oct. PipeWire #5481: neschimbat din 19 sep.
- [ ] MacBookPro14.1 #3 (Weirdlogic): fără răspuns din 6 oct. #5 (audio CS8409, kernel 7.0/GCC 15) și #7 (libinput
  DWT) de la jonasfh integrate de Viorel pe 5 și 6 nov (confirmat de el).
- [ ] Bancul !3066 pe master-ul nou (`e5d3471d`): V4L2 K5/N8, producători client, reliable — cu predicții, seara.

**Notă:** rebazarea !2951 de azi, 07:59:54 EET (push forțat peste `f1069be3`, patch-id/mesaj/autor neschimbate,
0 comentarii) — Viorel: „ok așa cum este” (6 nov). Integrat apoi de Wim.

---

## Lenovo disponibil și dovezi arhivate — 29 octombrie, 17:40 EET

- [x] Lenovo accesibil de la 17:17; 6 amprente principale ale runtime-urilor ps2/r26-final corespund. Checkout-ul lui nu a fost modificat; nu s-au pornit probe și nu s-a schimbat configurația.
- [x] Snapshot înghețat al dovezilor: 649 intrări, zero diferențe pe ambele mașini. Jurnalele active ale compilării sunt excluse. Prima verificare prematură (39 fișiere încă absente) este păstrată și respinsă; verificarea finală după transfer este conformă.
- [ ] Compilarea H.264 continuă pe MacBook, în h264/reluare-oom/. Estimarea prudentă de la 17:17: aproximativ 22:00–01:30, apoi testele MacBook și transferul pentru Lenovo; intervalul este orientativ.
- [ ] După build: validarea codec-urilor/Discord pe MacBook și probele pe Lenovo. Nu există încă un rezultat H.264 validat.

[Pregătirea și snapshotul](/home/vik/scripts/pipewire-5363/rezultate/discord-extins-20261029-0743/sincronizare-lenovo-1717/RAPORT.md).

---

## H.264 — oprire OOM și reluare, 29 octombrie, 16:34 EET

- [x] Cauza opririi primei rulări confirmată: systemd-oomd, 16:16:48, presiune de memorie; nu este consemnată o eroare C++ drept cauză. Zero teste H.264 pornite sau acceptate.
- [x] Clasificarea terminală din supraveghetor corectată. 4 controale de proces/OOM și 1 de PSI simulate sunt conforme; 3 controale de alegere a build-ului sunt conforme.
- [x] Reluare incrementală activă pe MacBook, același output, aceleași surse/GN, amprentă identică. Siso are opțiuni Go de memorie și limite de grup ajustate; nu s-a dezactivat protecția sistemului.
- [ ] Build și apoi probele automate. Estimarea precedentă nu mai este valabilă; nu există încă rezultat H.264 validat.
- [x] Starea activă se citește din h264/BUILD-ACTIV.json; logurile noi sunt în h264/reluare-oom/. Prima încercare și rapoartele sale sunt păstrate separat.
- [ ] Lenovo rămâne pentru după 17:30; nu a fost accesat. Nicio modificare a patch-urilor sau publicare.

[Raportul opririi și reluării](/home/vik/scripts/pipewire-5363/rezultate/discord-extins-20261029-0743/h264/OPRIRE-SI-RELUARE.md).

---

## Automatizarea confirmată cu ecranul blocat — 29 octombrie, 13:35 EET

- [x] Proba locală VP8 a trecut cu LockedHint=yes înainte și după; fluxul automat ține doar un inhibitor temporar al suspendării.
- [x] Două diagnostice Discord headless, canvas/microfon sintetic: 78 și 74 cadre VP8 codate, oprire confirmată, fără procese rămase. Viewportul desktop 1280×900 este acum implicit; prima încercare fără acesta rămâne respinsă.
- [x] Criteriul de mișcare întărit: marcajul trebuie să-și schimbe poziția; zgomotul numeric pe o imagine fixă este respins. Pilot nou: 79 cadre VP8 decodate, 15/14/13 poziții distincte pe faze.
- [ ] H.264 încă se compilează. După build sunt pregătite probele automate; raportul detaliat va fi generat la final.
- [ ] Desktopul real/portalul, al doilea cont și Lenovo rămân distincte. Nu este necesară prezența utilizatorului acum.

[Raport curent și dovezi](/home/vik/scripts/pipewire-5363/rezultate/discord-extins-20261029-0743/h264/RAPORT.md).

---

## Testare automată cu sesiunea blocată — 29 octombrie, 13:20 EET

- [x] Fluxul după build rulează sub inhibitor temporar de suspendare; blocarea ecranului și parola rămân funcționale.
- [ ] Build H.264 în curs, nemodificat. După el: 6 probe H.264 CB (3×packetization-mode 0, 3×mode 1) și 2 martori VP8, toate headless.
- [ ] Apoi 4 diagnostice Discord cu imagine/microfon sintetic, vechi/nou/nou/vechi; fără cameră sau captură de desktop.
- [x] 12 controale noi conforme: flux automat, selecție profil/mode și logger SDP/RTP. Controalele simulate nu demonstrează transmisie H.264.
- [ ] Raport detaliat generat automat la final. Probele cu ferestre/portal real, al doilea cont și Lenovo rămân distincte și neefectuate acum.
- [x] Pentru pașii automați nu este necesară prezența utilizatorului. Orice intervenție necesară va fi explicată înaintea probei dependente.

[Raport și protocol actual](/home/vik/scripts/pipewire-5363/rezultate/discord-extins-20261029-0743/h264/RAPORT.md).

---

## Discord/H.264 — reluare 29 octombrie, 11:30 EET

- [ ] Compilarea separată continuă; estimarea inițială de 1–2 ore este retrasă. Outputul original este păstrat.
- [x] Căderea reprodusă fără cameră/PipeWire: negociere Discord H.264, apoi Stop/inactive și codec_settings.
- [x] Evaluatorul codec: martor VP8 și opt controale conforme. Verificarea automată după build este pornită.
- [ ] Probe H.264 efective, Discord cu H.264, al doilea cont; Lenovo după 17:30.

[Raport actual](/home/vik/scripts/pipewire-5363/rezultate/discord-extins-20261029-0743/h264/RAPORT.md).

---

## Discord și H.264 — reluare 29 octombrie, 10:18 EET

- [x] Encoderul H.264 lipsește din browserul existent; decoderul este anunțat.
- [x] Martor VP8: transmisie/recepție, imagini și redimensionare confirmate; testul H.264 lipsește justificat și este respins.
- [ ] Build H.264 separat în curs; originalele sunt păstrate. Apoi verificare reală a codării/decodării și Discord.
- [ ] Cauza căderii Discord: investigație în curs; nicio atribuire definitivă patch-urilor sau H.264.
- [ ] Al doilea cont Discord; Lenovo și sincronizarea după 17:30.

[Starea și dovezile](/home/vik/scripts/pipewire-5363/rezultate/discord-extins-20261029-0743/ACTUALIZARE-H264.md).

---

## Discord extins — starea la plecare, 29 octombrie 2026

- [x] Mic Test: 2/2 rulări repetate, 4 cicluri cu audio decodat nenul.
- [ ] Partajare: crash codec_settings reprodus pe r26, ps2 și browser fără patchuri; cauza și influența observatorului încă în investigare. Nicio rulare completă de ecran acceptată.
- [ ] Apel cu al doilea cont: după ce utilizatorul îl configurează la muncă.
- [ ] Lenovo și sincronizarea noutăților: după 17:30.
- [x] Probele live oprite la cererea utilizatorului; procese zero, camera liberă, permisiuni/daemonii/pachetele neschimbate.

[Raport](/home/vik/scripts/pipewire-5363/rezultate/discord-extins-20261029-0743/RAPORT-LA-PAUZA.md).

---

## Discord — apel cap-coadă amânat, 29 octombrie 2026

- [ ] Al doilea cont Discord; utilizatorul îl va crea/configura când este posibil.
- [ ] Recepție video/audio și partajare măsurate între două conturi; actuala campanie rămâne locală.
- Lenovo: după 17:30.

[Restanțe](/home/vik/scripts/pipewire-5363/rezultate/discord-extins-20261029-0743/RESTANTE.md).

---

## Probe Discord și Jitsi — 2026-10-29T07:33:55+02:00

- [x] Discord Web Test Video: 12/12 probe principale (3 pentru fiecare stivă pe fiecare laptop), camerele fizice FaceTime/UVC, backend PipeWire și componente identificate în procesul capturii.
- [x] Jitsi prejoin: 4/4 (1 pentru fiecare stivă/gazdă), fără apăsarea Join. joined:null rămâne necunoscut.
- [x] 24 de controale ale bancului plus 10 ale reevaluării finale conforme; toate cele 16 probe recalculate din datele brute. Cei 5.359 de fișiere per runtime sunt identici între laptopuri și neschimbați înainte/după.
- [x] Lenovo: permisiunea host pentru cameră și AppArmor temporar restaurate; pachete/daemoni neschimbați, camera liberă. Pe MacBook permisiunile/pachetele/daemonii sunt neschimbați, camera liberă. Profilurile Discord dedicate rămân private, în afara arhivei.
- [x] Ritmul UVC ~7,7 cadre/s apare și direct V4L2 în YUYV 640×480 (~7,683). Formatul și parametrii inițiali recitiți identic după control; cauza fizică detaliată nu este atribuită fără măsurătoare.
- Domeniu: runtime-ps2 versus runtime-r26-final (cod funcțional 511160 PS3, identic PS4; nu build nou din main PS4). Fără regresie funcțională reprodusă aici; nu sunt testate apelurile/microfonul/partajarea Discord sau Electron. Patch-urile și publicările rămân neschimbate.

[Raport și date](/home/vik/scripts/pipewire-5363/rezultate/aplicatii-web-20261029-063628/RAPORT.md).

---

## Reverificare live WebRTC511160 — 2026-10-29T06:22:31.244387+02:00

- [x] PS4 este în continuare8af5a513; opt fișiere și mesaj identice cu varianta auditată. Autorul, Change-Id-ul și ramura sunt corecte.
- [x] Toate cele opt fișiere au recenzenți eligibili deja adăugați, inclusiv jleconte pentru modules/BUILD.gn. Răspunsul către Jan este unic și identic textului aprobat; zero fire nerezolvate și zero drafturi ale contului.
- [x] Schimbarea este publică și nu este WIP; mergeable=true. Fără mesaje sau voturi noi de aseară; ultima actualizare rămâne28oct22:27:41EET. Așteptăm aprobările șiCQ, fără acțiune de retrimitere necesară acum.
- [x] Manifestele finalizării și dovezilor (35+460fișiere) reconfirmate atât peMacBook, cât și peLenovo:zero diferențe. Nu am modificat codul și nu am publicat nimic.

[Raport și dovezi](pipewire-5363/rezultate/reverificare-live-511160-20261029-061501/RAPORT.md).

---

## Finalizare WebRTC 511160 PS4 — 2026-10-28T22:38:12.512593+02:00

- [x] PS4 este publicat pe 511160: `8af5a513`, exact commitul auditat; cele opt fișiere și mesajul sunt confirmate independent pe server.
- [x] Jleconte este reviewer. Răspunsul aprobat către Jan este postat pe firul corect; zero fire nerezolvate, zero drafturi; mergeable=true.
- [x] Nu mai este necesar un push sau un răspuns din partea noastră pentru această cerere. Am evitat duplicarea acțiunilor deja executate.
- În așteptare externă: aprobările pentru PS4 și acoperirea OWNERS, apoi CQ. Voturile PS3 au fost retrase; nu există un eșec de test demonstrat prin aceste cerințe de review nesatisfăcute.

[Gerrit](https://webrtc-review.googlesource.com/c/src/+/511160/4) · [Raportul final](pipewire-5363/rezultate/finalizare-511160-ps4-20261028-223145/RAPORT.md).

---

## Audit PS4 WebRTC511160 — 2026-10-28T22:24:10.289367+02:00

- [x] Candidat final 8af5a513, bază17c172fc, verificat: test mutat identic, aceleași modificări funcționale caPS3, GN corect și trei rânduri goale cerute de formatter. Patch-ul exportat și mesajul coincid exact cu commitul.
- [x] Datele brute confirmă pe fiecare laptop:30/30,15/15 selectate și10×4 screencast. Auditorul a repetat separat pe fiecare30/30+15/15+4/4, cu trasarea bibliotecii PipeWire private, fără cameră și fără monitorizare hardware.
- [x]223 de fișiere verificate peambele mașini:zero nepotriviri. Verificatorul oficial de înregistrare GN rerulat cu succes pentru Audit șiNoPw; ținta există numai cuPipeWire.6 controale de agregare conforme, inclusiv test care afișează totalul și iese23.
- [x] Accept tehnic pentru upload/review, fără constatări blocante. Jleconte este owner eligibil pentru modules/BUILD.gn. Un singur commit candidat, Change-Id corect pentru511160, origin corect.
- [x] Publicarea și adăugarea recenzentului rămân decizia utilizatorului. După upload:SHA/PS/owner,aprobări șiCQ. Main a avansat lac4b9e0fe cu un commit CodecParameterMap, fără suprapunere în fișierele PS4; baza testată rămâne17c172fc. **Închis prin PS4 publicat la 22:27 EET; vezi starea curentă de mai sus.**
- [x] Arhivă sincronizată peLenovo:464 fișiere,zero nepotriviriSHA256. Sursele/ramurile și configurația sistemelor nu au fost modificate de auditor.

[Raport și dovezi](pipewire-5363/rezultate/audit-ps4-511160-20261028-215926/RAPORT.md).

---

## A doua trecere upstream — 2026-10-28T17:48:15.016131+02:00

- [x] Starea live a celor patru CL-uri este neschimbată față de prima trecere. Comparația întregului patch, autorului și mesajului confirmă integrarea identică; nicio cale suplimentară. AUTHORS redundant dispare numai din diff-ul lui 511141.
- [x] Completare nouă pentru PS4 al lui 511160: actualii recenzenți nu acoperă modules/BUILD.gn. API-ul code-owners confirmă lipsa acoperirii, deși pe PS3 cerința era îndeplinită. Pentru înregistrarea testului în modules_unittests trebuie un owner eligibil. Nu am adăugat recenzenți. **Închis prin PS4 publicat la 22:27 EET; vezi starea curentă de mai sus.**
- [x] După mutare: verificatorul validate_test_registration, GN/metadate, 30 de cazuri efectiv executate, configurația fără PipeWire și celelalte verificări deja cerute. Mutarea/compilarea produsului nu au fost făcute de auditor. **Închis prin PS4 publicat la 22:27 EET; vezi starea curentă de mai sus.**
- [x] Prima arhivă: 67 de fișiere, zero nepotriviri. A doua arhivă sincronizată pe Lenovo: 79 de fișiere, zero nepotriviri. Nicio schimbare de produs, cameră, servicii sau publicare; execuțiile individuale LUCI rămân neauditate.

[Raport și dovezi](pipewire-5363/rezultate/reaudit-upstream-20261028-174027/RAPORT.md).

---

## Audit independent upstream — 2026-10-28T17:37:25.456289+02:00

- [x] Verificate separat API-urile live: WebRTC511140 integrat90148194b9,511141 integrata28232fd46; codul fișierelor identic versiunilor trimise și ambele commituri în main17c172fc. Kron a votat după integrare; numele utilizatorului este înAUTHORS o dată.
- [x] WebRTC511160: PS3,1 fir Jan nerezolvat,mergeable=false. Direcția corectă: mutarea celor30 de cazuri înmodules/portal, țintăGN înmodules_unittests,rebase și validarea înregistrării/rulării efective. Auditul nu a implementat mutarea sau recompilat produsul. **Închis prin PS4 publicat la 22:27 EET; vezi starea curentă de mai sus.**
- [x] Chromium8648509: PS2,+1 ilnik,0 fire nerezolvate;așteaptă al doilea committer. !3078 integrat;tag1.6.11 absent;Mozilla/#331 fără răspuns nou. !2951 rămâne la mentenanți.
- [x] Aplicarea patch-ului PS3 verificată pe7/7 fișiere dinmain într-o copie izolată,fără aplicare efectivă. Prima comandă care sărea fișierele a fost respinsă și păstrată; controlul valabil verifică numărul de fișiere. Regula exactă de copiere a voturilor pePS4 rămâne neverificată, endpoint403.
- [x] Audit și dovezi sincronizate peLenovo:67 fișiere,0 nepotriviriSHA256. Numai arhivare/verificare peLenovo, fără testehardware/cameră/servicii/publicare.

[Raport și date](pipewire-5363/rezultate/audit-independent-upstream-20261028-172856/RAPORT.md).

---

## Audit ARHITECTURA v2 — 2026-10-28T08:02:36.374473+02:00

- [x] Cele5 corecturi de fond sunt integrate în v2. V1 păstrată identic copiei auditate; helperul numeric neschimbat. Planul este rezonabil pentru cercetare și discuție cu mentenanții, nu specificație gata de implementare.
- [x]11 probe ale helperului real +5 verificări de listă GST, fără cameră. Exemplele citate dau≈+25,269879%/−20,172351%; nu sunt plafoane:1/UINT32_MAX≈+100%,UINT32_MAX/1≈−50%. Semnul nu depinde universal numai de termenul mai mare.
- [ ] Precizări în document: procentele sunt exemple, nu limite; GStreamer poate reprezenta exact grila deplasată prin listă (limita este un singur interval compact); „nativ” în helperul V4L2 înseamnă euristică crop bounds cu fallback minim.
- [x] Backportul rămâne în forma testată. Probele libcamera/vimc și verificarea separată libwebrtc pot avansa ca cercetare, cu dovada backendului și limite declarate. Nicio captură/recompilare browser cerută de acest audit.

[Raport și date](pipewire-5363/rezultate/audit-arhitectura-v2-20261028-075723/RAPORT.md). Nu am modificat documentul autorului, codul, ramurile sau configurația și nu am publicat nimic.

---

## Audit document ARHITECTURA.md — 2026-10-28T07:50:45.867818+02:00

- [x] Cele5 rezultate ale filtrului autorului recompilate independent, identice.3 cazuri ale funcției reale v4l2_set_format în montaj cu ioctl simulat confirmă exact−22/NEAREST1+dimensiuni reale/potrivire0.4 probe ale helperului real de fracții confirmă rotunjiri în ambele direcții;6 proprietăți de control conforme.
- [ ] Documentul necesită corecții înainte de implementare/comunicare: WebRTC folosește PipeWire direct, nu puntea GST; refuzul fărăNEAREST nu este singur bug, calea de propagare există; nu schimbăm global semantica SPA ca și cum ar fi contractV4L2; afirmația „libcamera minim” este iar prea largă.
- [ ] De precizat: aproximarea fracțiilor depinde de rolul limitei/valorii fixe; o submulțime finită nu garantează orice cerere exactă. Problema originii grilei, intersecțiile și reprezentarea GST sunt lucrări distincte; corectarea documentului precede decizia de contract.
- [x] Backportul1.6 rămâne în forma testată. Nu există patch nou și nu s-au activat dispozitive/module/servicii. Testele acestei runde sunt pure/simulate pe MacBook; prima montare greșită a simulării ioctl a fost respinsă, păstrată și corectată numai în bancul auditului.

[Raport și dovezi](pipewire-5363/rezultate/audit-arhitectura-20261028-074125/RAPORT.md). Nicio publicare sau modificare a implementărilor/ramurilor de auditor.

---

## Audit generalizare camere V4L2/libcamera — 2026-10-28T07:34:22.727259+02:00

- [x] F1 script analiză închis: v1 cu gcc23→0 și3 executabile vechi, v2→1 și0 executabile, control pe copii izolate.
- [x] Bibliotecă libcamera0.7.2 + SPA reale: grila321/329/337 acceptată de libcamera este respinsă de SPA Step, care acceptă328/336. Nepotrivire semantică înainte de GStreamer; nicio cameră deschisă.
- [x] Filtru SPA localizat și reprodus pe1.6/master: None641 respins, Range[641,641] acceptat cu641 în afara grilei. Lucrarea generală trebuie să acopere intrarea în SPA, filtrarea și GStreamer, nu doar ultimul convertor.
- [x] Refutată afirmația „toate camerele libcamera pornesc la minim”: calea listelor alege apropiat de640×480, inclusiv pentru range-uri din care sizes() produce moduri uzuale. UVC discret→None separat; nu orice UVC exercită bugul SPA Enum.
- [x]28 încercări Lenovo recalculate:16 rc0+EOS,6 refuzuri exacte așteptate,5 timeout,1 eroare interval cu plugin1.6.73 fișiere locale identice remoto; proveniență inițială/finală verificată;4 sesiuni restaurate, vivid scos,0 procese de test.
- [x] Precizare de bază: montajul Lenovo folosește checkoutmaster04d6a2bc, nu10c6ec627. A comparat pluginurile master/1.6, fără candidatul1.6 separat; nu izolează cauza erorii−22.
- [ ] Backportul păstrează acceptul tehnic în domeniul probat. Nepotrivirea originii grilei și pierderea Step/Range sunt demonstrate și rămân necorectate în această sarcină de audit. Următoarea lucrare necesită contract/modele pe toate granițele, fără excepții FaceTime.

[Raport și probe](pipewire-5363/rezultate/audit-generalizare-camere-20261028-072331/RAPORT.md). Auditorul nu a activat dispozitive, schimbat servicii/ramuri/cod sau publicat nimic. Pe Lenovo: numai citire.

---

## Audit răspuns conversie SPA/GST — 2026-10-28T07:10:46.623406+02:00

- [x] Recompilate independent cele3 variante55a35bf6/4b06d7a86/10c6ec627 cu programul autorului: ieșiri identice originale,3 CRITICAL pe1.6 pentru intervalul FPS sintetic,0 pe candidat/master. Surse originale neschimbate.
- [ ] F1 în NOUL script de analiză `pipewire-28oct/analiza-conversie/construieste.sh`: compilator simulat exit23→script0,3×ESEC, executabile vechi rămase. Demonstrat pe copie izolată. De reparat înainte de refolosire automată; nu invalidează datele reproduse independent.
- [x] Precizări: pod modelat după FaceTime nu este probă de eșec fizic; regula despre observații nu cere obligatoriu hardware; seria schimbă și perechile Enum/conversia inversă, nu doar preferința/FPS. Comparatorul după arie este în SPA, nu în kernelul Linux.
- [x] Verificate limitele v4l2loopback0.15.4 din sursa instalată: FPS1/UINT32_MAX..1000/1. Caz suplimentar reproduce pierderea câmpului pe1.6 și corecția pe candidat/master; fără încărcarea modulului/dispozitiv.
- [ ] Backportul rămâne pregătit tehnic în domeniul verificat. Sunt de acord cu investigarea prioritară a pasului prin probă funcțională separată, autorizată; nicio captură nouă în acest audit. Validarea numerică rămâne subiect separat demonstrat în convertor, nu condiționat universal de hardware.

[Raport și reproduceri](pipewire-5363/rezultate/audit-analiza-conversie-20261028-070548/RAPORT.md). Auditorul nu a reparat implementări, scripturi originale sau ramuri și nu a publicat nimic.

---

## Reaudit INT_MAX / politică de conversie — 2026-10-28T06:54:11.303880+02:00

- [x] Motivul protecției confirmat din !3055 și istoric. Comentariile pobrn/autorul sunt aceleași; nicio aprobare publică a reproiectării generale propuse de auditor.
- [x] Master actual 10c6ec62; gstpipewireformat.c identic celui de ieri. 1.4 d0c07860, 1.6 55a35bf6, candidat 4b06d7a86 neschimbate.
- [x] Cele 40 de observații vechi rerulate, zero diferențe. 68 observații noi / 17 cazuri × 4 implementări; 7 controale ale bancului conforme. Nu sunt „108 teste trecute”: includ contraexemple intenționate.
- [x] Demonstrată pierderea pasului pe sensul SPA→GST (641×480 acceptat pentru pas8×1), existentă în toate variantele. Documentate grilele după clamp, intervalele degenerate/minime nereprezentabile și fracțiile None/Enum neacoperite de helper.
- [x] Precizare arhitecturală: comparatorul SPA ordonează Rectangle după arie, GST după axe; politica propusă nu este o implementare deja complet proiectată. Un câmp lipsă poate lărgi oferta, deci eroarea trebuie propagată explicit.
- [ ] Backportul rămâne pregătit tehnic în domeniul verificat: păstrăm INT_MAX, fără motiv nou demonstrat de recompilare/captură. Publicare manuală după revizuirea utilizatorului. Eventuala validare numerică, păstrarea Step și fracțiile sunt lucrări separate pe master, neimplementate.

[Raport detaliat și dovezi](pipewire-5363/rezultate/reaudit-intmax-20261028-064418/RAPORT.md). Fără modificări ale implementărilor/ramurilor/serviciilor, fără cameră și fără publicare. Probele au rulat numai pe MacBook.

---

## Cercetare INT_MAX / conversia SPA→GStreamer — 2026-10-27T19:00:13.739302+02:00

- [x] Motiv confirmat din !3055 și istoric: maxim unsigned UINT32_MAX ajunge negativ în câmpurile GStreamer cu semn. Wim generalizează13–14oct la orice maxim>INT_MAX; backport1.6 integrat19oct.
- [x] Surse actuale verificate:1.4 d0c07860 fără protecție;1.6 55a35bf6 cu protecție, fără preferință; master b58c7129 și candidat4b06d7a86 cu ambele. Tag1.6.9 nu conține protecția,1.6.10 da.
- [x]40 probe native de conversie, fără cameră/daemon. Reprodus defectul vechi și cazul ratat de prima reparație.8K păstrat; candidat și master identice în toate8 cazurile. Nu se raportează drept40 teste „trecute”: unele demonstrează rezultate incorecte existente.
- [x] Documentată separat validarea incompletă pentru valori fixe/Enum/minime>INT_MAX: poate produce dimensiuni negative și în codul vechi. Propunere de arhitectură, nu patch nou: conversie verificată pe fiecare formă, fără inventarea modurilor.
- [ ] Publicarea manuală a backportului rămâne planul curent. Păstrăm INT_MAX și rezolvarea combinată; această cercetare nu demonstrează o regresie care să retragă acceptul candidatului. Eventuala uniformizare a validării este o lucrare separată, neimplementată.

[Istoric, surse și cele40 observații](pipewire-5363/rezultate/research-intmax-20261027-184246/RAPORT.md). Nicio modificare a implementărilor/ramurilor/serviciilor sau publicare de către auditor.

---

## Închidere audit cititori GST1.6 — 2026-10-27T18:32:13.784212+02:00

- [x] `stiva16.sh` v3: citirea core eșuată→73, zero probe pornite, sesiunea simulată oprită; citirea finală eșuată→72 chiar după text valid.8/8 controale independente conforme.
- [x] Închise constatările rămase despre codurile cititorilor Python. Snapshot v4 și datele celor6 probe hardware sunt neschimbate prin SHA; ramura4b06d7a86 este aceeași.
- [ ] Revizuire și publicare manuală în fork, MR către1.6; recomand păstrarea `cherry picked from` și atașarea jurnalelor originale. Nu cer alte recompilări/capturi pentru aceste reparații.
- [ ] !2951: așteptăm mentenanții; păstrăm decizia să nu îl mai rebazăm noi.

[Raport și cele8 controale](pipewire-5363/rezultate/audit-final-cititori-gst16-20261027-182933/RAPORT.md). Audit fără modificări ale implementărilor/ramurilor/configurației și fără publicare. Secțiunile mai vechi consemnează constatările înaintea reparațiilor.

---

## Backport GST1.6: reparații confirmate și verificare finală — 2026-10-27T18:19:03.637681+02:00

- [x] Cele3 reproduceri precedente sunt reparate: propagarea codurilor probelor/sesiunii, ieșirea spontană0 la final, identitatea SPA.22 controale ale autorului/auditorului rerulate independent, conforme;3 controale suplimentare trec.
- [ ] Mai rămâne aceeași clasă de eroare la2 citiri Python din `stiva16.sh`: `core` și `ref`. Text valid urmat de exit23→campanie0, demonstrat izolat pentru ambele. De propagat explicit codurile cititorilor; fără cameră/recompilare.
- [x] `backport-1.6-gst-caps`=4b06d7a86, exact commitul și tree-ul testat,3 commituri peste55a35bf6;1.6 live încă55a35bf6. Cele6 probe reale și starea sesiunii sunt neschimbate prin SHA.
- [ ] Publicare manuală în fork, MR către1.6; `origin` din clona pregătită este upstream, nu fork-ul. Recomand păstrarea `cherry picked from`. Candidatul rămâne pregătit tehnic pentru review.
- [x] Documentație: secțiunea despre lumină este restaurată, e286061df descris corect. Pentru MR se atașează logul original, nu fragmentul cu puncte de suspensie. !2951 rămâne la mentenanți, conform deciziei12oct.

[Raport și controale](pipewire-5363/rezultate/audit-inchidere-gst16-20261027-180938/RAPORT.md).27 cazuri logice:25 conforme,2 contraexemple la cititorii Python, nu eșecuri PipeWire. Auditorul nu a modificat implementări/ramuri/servicii și nu a publicat nimic.

---

## Decizie !2951 reconfirmată — 2026-10-27T17:03:56.952106+02:00

- [x] API live: MR și ramura publică încă b1c1ca53, fără activitate după4oct; allow_collaboration=true. Rebase0e559c149 peste d5e60e55 există numai local; range-diff neschimbat, fără validare nouă la rulare.
- [ ] !2951: așteptăm mentenanții. **Nu-l mai rebazăm noi și nu propunem rebase/push al nostru.** Vechea intrare „Rebase !2951 rămâne” este depășită de această decizie.
- [ ] Backport GST1.6: MR de pregătit/publicat de utilizator;0 MR-uri1.6 deschise la verificare. Restanțele locale ale bancului din auditul v3 rămân distincte și nu sunt reparate prin rebase.

[Audit și dovezi](pipewire-5363/rezultate/audit-decizie-2951-20261027-170108/RAPORT.md). Nu am modificat ramuri sau publicat nimic.

---

## Reaudit backport GST 1.6 / runner v3 — 2026-10-27T15:09:16.015058+02:00

- [x] Proba lipsă a întregii stive confirmată independent: daemon/SPA55a35bf6 cu !3078,6 rulări/72 eșantioane; C16=320x240, C16E=1296x736+12 critical/rulare, C16F=1296x736 fără critical. Identități și restaurare confirmate.
- [x] Cele6 controale ale autorului trec și la auditor. Cazul vechi exit23→0 este reparat. Candidatul și bibliotecile au SHA-256 identice auditului anterior.
- [ ] `stiva16.sh` pierde erorile: probe83 sau sesiune17→campanie0, demonstrat izolat.
- [ ] `snapshot.sh` acceptă ieșire spontană0 în ultima pauză, deși TERM eșuează: reprodus3/3.
- [ ] SPA este consemnat, dar nu impus automat: absent→0 în control cu executabilul așteptat. În toate cele71 eșantioane reale ocupate, SPA corect este dovedit independent.

[Raport și controale](pipewire-5363/rezultate/audit-backport-gst16-v3-20261027-145538/RAPORT.md). Datele reale rămân susținute; nu cer recompilare sau repetarea lor. Acceptul tehnic al candidatului rămâne. Implementarea corecțiilor uneltelor este o sarcină separată; auditorul nu a reparat sau publicat nimic.

---

## Audit backport GST 1.6 — 2026-10-27T08:26:37.930541+02:00

- [x] Candidat 69be8ea0a+d86cea59c+4b06d7a86 verificat; rezolvarea conflictului păstrează INT_MAX și corespunde master. Jurnale Meson:50/50,50/50,69/69;19 teste GST rerulate independent, toate trecute.
- [x]10 probe Snapshot/120 eșantioane recalculate: C16=320x240; C16E=1296x736+critical; C16F=1296x736 fără critical. Corecția ecranului alb confirmată din930 cadre salvate: Y≈13→77–79→20 după închiderea reală08:10.
- [ ] Runner Snapshot: demonstrat izolat exit23 al aplicației→exit0 al scriptului, cu identitate lipsă. De reparat înainte de refolosire; nu invalidează formatele observate.
- [ ] Restrângere raport: serverul probelor este sistem1.6.9; campania nu demonstrează efectul !3078 activ în daemonul1.6 actual. Pentru această afirmație, probă separată cu daemon/SPA identificate. Concluzia absolută despre întuneric trebuie restrânsă la dovezi.

[Raport și reproducător](pipewire-5363/rezultate/audit-backport-gst16-20261027-081118/RAPORT.md). Niciun defect nou demonstrat în patch-uri; nu este necesară reconstruirea de la zero. Audit fără cameră, reparații de implementare, schimbări de servicii sau publicare. Secțiunile datate de mai jos sunt istorice.

---

## Audit țintit al planului de publicări — 2026-10-27T07:32:30.676382+02:00

- [x] Confirmat: Mozilla nu cere completare acum; textul Chromium#15 este istoric, datat24oct. Acceptul tehnic al CL-urilor rămâne valabil.
- [ ] Recomandat, neblocant pentru review: PS2/FaceTime pe backend V4L2 direct, cu identitate și formate dovedite. Matricea26oct a fost PipeWire.
- [ ] Backport GST în1.6: c4309f0e+acea30af+18244c97 lipsesc; pregătire și validare pe1.6 actual înainte de MR separat.
- [ ] PW2951: feedback favorabil rmader,0 aprobări formale; pipeline din19sept.1 commit propriu/141 în urmă; ff imposibil acum, merge simulat fără conflicte. Păstrăm decizia să nu rebazăm automat; un rebase autorizat cere teste/CI noi.
- [ ] Opțional: notă facetimehd331 despre3078 integrat în1.6 după1.6.10; nu îl prezentăm drept deja lansat sau garantăm tagul viitor.

[Audit, dovezi și recomandări](pipewire-5363/rezultate/audit-plan-publications-20261027-072336/RAPORT.md). Nu au fost modificate patch-uri sau publicate mesaje. Acesta nu este un nou tur complet al tuturor proiectelor; starea lor rămâne în raportul00:14 de mai jos.

---

## Actualizare contribuții upstream — 2026-10-27T00:26:38.254361+02:00

**Niciun comentariu sau review nou de la alte persoane** față de verificarea26oct18:10; pe Gerrit, nimic nou după ultima verificare a upload-urilor.

- [x] Verificate55 fire GitHub,33 GitLab freedesktop,2 Salsa,2 GNOME,4 CL-uri Gerrit,2 bug-uri Mozilla,2 fire BTS și seria KMSAN; autentificare folosită unde este disponibilă.
- [x] PipeWire !3077,!3078,!3079 rămân integrate; WP!934 integrat,!936 închis. Total propriu:18 MR-uri PipeWire și20 PR-uri facetimehd integrate.
- [ ] Review și verificări upstream: Chromium8648509PS2; WebRTC511140PS2,511160PS3,511141PS2. Nicio cerere nouă de modificare.
- [ ] PR-uri GitHub proprii deschise: facetimehd#356(draft),#360; firmware#14,#16; audio#189(REVIEW_REQUIRED). Fără răspunsuri noi.
- [ ] PipeWire!2951 deschis; păstrăm decizia12oct să nu facem noi rebase automat. API-ul de acum dă unchecked, nu o confirmare nouă need_rebase.
- [ ] Salsa dkms!8 și firul user-setup!1: fără răspuns nou. Pregătirea separată a backportului GST1.6 rămâne o restanță cunoscută; niciun MR deschis acum către1.6.

[Starea completă și dovezile](pipewire-5363/rezultate/stare-trimiteri-20261027-001403/STARE.md). Pentru kernel, firul de mail este identic; integrarea în linux-next/mm/tip nu a putut fi reconfirmată, deoarece căutările au expirat. Nicio postare, rebase, commit sau push efectuat în această actualizare. Secțiunile datate de mai jos păstrează istoricul.

---

## Corecție texte GStreamer — 2026-10-23T21:16:53.731547+03:00

- [x] Commitul descrie structuri caps separate pentru perechi, în loc de liste separate pe axe.
- [x] MR: reproducerea în Snapshot pe1.6 cu !2965 și validarea19/19 pe master73974598 sunt consemnate distinct.
- [x] Atașamentul `snapshot-original-gdb.log` este identic originalului, fără stiva reconstruită.
- [x] Commit local `cfc36a7c5021723ab0dd0d95d969adbe46465e45`; tree identic celui testat. Numai mesajul este schimbat; vechiul commit rămâne arhivat.
- [ ] Încărcarea manuală a MR-ului și a logului original; nimic publicat în această rundă.

[Dovezi și textele curente](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/corectie-texte-gst-20261023-211439/CITESTE.md).

## Commit local GStreamer — 2026-10-23T20:55:11.664013+03:00

- [x] `6cf7f0699e23294e2d6bcbc54ef0cfa9fb76ec46`: mesajul furnizat de Viorel, nume/email corecte,3 fișiere identice candidatului testat, working tree curat.
- [x] Mesajul/descrierea canonice și atașamentele GDB actualizate. Fără semnături noi și fără schimbare a codului validat.
- [ ] Publicarea manuală PipeWire și atașarea logului original, separat de acest commit local.

[Commit și dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/pregatire-commit-gst-20261023-204643/CITESTE.md).

## Commit GStreamer pregătit — 2026-10-23T20:47:41.859149+03:00

- [x] Branch local `review-gst-caps-20261023-204643`,3 fișiere staged; baza și SHA-urile coincid candidatului validat.
- [x] Log GDB integral și backtrace exact pregătite ca atașamente, cu inventar SHA.
- [x] Mesajul în engleză furnizat de Viorel și commit local `6cf7f0699e23` creat; publicarea rămâne separată.

[Pregătire și dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/pregatire-commit-gst-20261023-204643/CITESTE.md).

## Corecție explicație GST — 2026-10-23T20:38:33.501358+03:00

- [x] Confirmat: upstream expune perechi fictive în caps, chiar dacă vechiul roundtrip trece; candidatul final trece ambele pe master/stabil (8 execuții).
- [x] Note RO/EN corectate și log GDB original păstrat; nicio modificare de patch.
- [ ] Viorel redactează mesajul public PipeWire;72/72 se citează numai cu configurația aferentă. Timeout-ul separat raportat nu este diagnosticat aici.

[Note și dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/corectie-explicatie-gst-20261023-203649/TECHNICAL-FACTS-EN.md).

## Mesaje pentru review — 2026-10-23T20:09:54.445121+03:00

- [x]4 mesaje de commit +4 descrieri EN Chromium/WebRTC, cu copii înainte și linii de maximum72 caractere.
- [x] Clarificată dependența de BUILD.gn: enumerare → chunk; sincronizare independentă, verificată prin5 aplicări izolate.
- [x] Originalele umane PipeWire și mesajul WP!934 păstrate; patch-urile și rezultatele de testare nu sunt modificate.
- [ ] Viorel: textul uman pentru GST nou, apoi traducerea; numere reale de bug și review înaintea publicării. P3/P4 rămân separate.

[Texte și jurnal](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/mesaje-review-20261023-200440/CITESTE.md). Nu s-a publicat nimic.

## Reverificarea finală — 2026-10-23T19:05:02.943030+03:00

- [x] Native:53 PW/66 WP pe ambele,264 Chromium,41 WebRTC GN,72 GST și19 ASan/UBSan; toate trec.
- [x]42 rulări/168 cereri vechi recitite independent, cu DLL/PID/inode inclusiv pentru negative.
- [x]10 probe fizice noi/40 cereri (8 negative așteptate),44 controale/gazdă; stare restaurată.
- [x] Nicio schimbare upstream relevantă, nicio modificare de patch necesară; testarea planificată încheiată.
- [ ] Review Viorel și pregătirea publicărilor autorizate. P3/P4 și observațiile separate păstrează limitele documentate.

[Raport](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/reverificare-finala-20261023-184821/RAPORT.md). Notele de mai jos sunt istorice.

## Închidere Lenovo/Firefox — 2026-10-23T18:37:12.887009+03:00

- [x] GN oficial WebRTC:41/41 (14 selecție+27 chunk); mutant21 eșecuri așteptate, surse restaurate.
- [x] Lenovo: masterele73974598/ce5d8584,53 PW/66 WP;12 probe/48 cereri prin UVC/libcamera.
- [x] Protecția chunk: componentă din sursele finale identică celei existente;8 probe/32 cereri Lenovo,240 cadre native.
- [x] Firefox final helper/checker/chunk:16 probe/64 cereri MacBook +2 controale V4L2; UVC/libcamera Lenovo4 probe/16 cereri.
- [x] GST:72 master,19 ASan/UBSan stabil și120 cadre din provider pe Lenovo; Snapshot MacBook confirmat anterior.
- [x]25 unelte canonice identice pe fiecare laptop. Jurnale/documente/ciorne actualizate; sincronizare cu chitanțe SHA.
- [ ] Review Viorel, dubluri/bug WebRTC și numere reale, checkout-uri separate/presubmit/upload autorizat. CLA/conturi deja confirmate anterior.
- [ ] PipeWire: textele publice sunt redactate de Viorel. WP!934 este deja integrat;!936 închis, nu duplicăm.
- [ ] P3/P4: review arhitectural și metadate înainte de publicare; matricea factorială48 runde este cea de dimineață, nu o nouă rulare pe739.
- [ ] Observații separate: producător chunk natural necunoscut, fps WebRTC/Chromium, facetimehd0x0, OBS/aperture, MetaBusy/retenție SPA. Jitsi numai previzualizare.

[Dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/inchidere-lenovo-20261023-171501/RAPORT.md). Înregistrările următoare sunt istorice.

## Retestare master MacBook — 2026-10-23T16:04:27.860159+03:00

- [x] PW73974598 +WPce5d8584:53/53 și66/66, inclusiv RAOP activat explicit.
- [x]4PW/WP nou:6 rulări/24 cereri Chrome,240 cadre native în campanie+controale, 12 opriri dedicate curate; stare restaurată.
- [x] Noul wpctl:5 comenzi read-only, profil/rută/sink/volum neschimbate.
- [x] Textele de dovezi actualizate; patch-urile și mesajele de commit păstrate.
- [ ] Diseară Lenovo: sincronizare și confirmări GN/chunk/UVC, GST/libcamera, Firefox.

[Dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/retestare-master-20261023-153808/RAPORT.md). Rundele anterioare de mai jos rămân istorice.

## Ultima verificare MacBook — 2026-10-23T15:24:01.250433+03:00

- [x] Patch-uri neschimbate;52 unelte instalate identice cu cele validate; aplicare în copii Git izolate și GN27 recalculate exact.
- [x]72 Meson repetate;144 configurații/56.448 verificări semantice.
- [x] Verificarea setărilor Snapshot corectată:3+3 probe repetate, stare persistentă citită real și identică înainte/după.
- [x] Descrieri scurte și ciorne/mesaje actualizate; tabelele curente nu mai amestecă stări istorice. Fără commit/push/publicare.
- [ ] Lenovo după17:30: sincronizare, GN standalone/chunk/UVC, GStreamer/libcamera, matricea pe vârfurile consemnate și Firefox.

[Raport](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/verificare-finala-macbook-20261023-150653/RAPORT.md). [Descrieri pentru review](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/upstream-ciorne/final/DESCRIERI-PATCHURI.md).

Înregistrările de mai jos sunt istorice.

## Completare verificări PipeWire — 2026-10-23T14:14:01.373022+03:00

- [x] Toate cele72 teste Meson configurate:53 existente+19 noi, fără eșecuri sau skip; surse neschimbate și sesiune verificată. [Dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/continuare-macbook-20261023-124110/full-meson/RESULT.json).
- [ ] Lenovo după17:30, GN standalone/chunk/UVC, matricea hardware și Firefox rămân distincte.

## Snapshot și defectul suplimentar GStreamer — 2026-10-23T14:06:47.509194+03:00

[Raport, patch final și pașii de reluare](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/continuare-macbook-20261023-124110/RAPORT.md).

- [x] Snapshot51.0-2 real:3+3 probe originale/candidate,320x240 versus1296x736; vizor, fără înregistrare.
- [x] GDB: cauza mesajelor GLib în PipeWire GST→SPA, nu atribuită aperture; master73974598 are același cod afectat.
- [x] Candidat final: păstrează listele cu intervale și perechile discrete. Regresia candidatului meu intermediar este reprodusă, reparată și păstrată în istoric.
- [x]19/19 teste Meson pe73974598;19+19 ASan/UBSan;9 controale finale preferință/INT_MAX;3+3 Snapshot final cu G_DEBUG=fatal-criticals,0 critice și restaurare confirmată.
- [x] Artefactul complet cu teste se aplică pe master și după !2965 pe1.6.10; codul rezultat coincide cu cel compilat/testat.
- [ ] După17:30: sincronizare Lenovo, GN WebRTC standalone, candidat chunk/UVC, noul fix GStreamer pe UVC/libcamera și matricea actuală. Lenovo nu a fost accesat în această continuare.
- [ ] Firefox cu helper/checker final rămâne separat. Nimic publicat; textele publice PipeWire le scrie Viorel.

Notele datate de mai jos păstrează starea istorică.

## Continuare MacBook — 2026-10-23T12:57:41.451312+03:00

[Raportul și pașii de reluare](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/continuare-macbook-20261023-124110/RAPORT.md).

- [x] GN Chromium:27 teste pentru cadre invalide; mutantul produce21 eșecuri; restaurarea readuce27/27. Punte locală, nu ținta oficială standalone WebRTC.
- [x] Adaptare !2965 pe1.6.10: păstrează INT_MAX; plugin separat compilat;8 controale original și9 candidat conforme.
- [x] Proba fizică3+3 GStreamer/deviceprovider:180 cadre, original320x240 versus candidat1296x736. Formatul inițial identic, identitățile și restaurarea confirmate. Nu se declară Snapshot real testat.
- [ ] Lenovo este indisponibil până după17:30: rămân ținta standalone, candidatul chunk/UVC și sincronizarea acestei runde.
- [ ] Firefox cu helper/checker final rămâne separat. Nimic publicat.

Notele datate de mai jos sunt istorice.

## Reparații bancuri încheiate — 2026-10-23T07:54:44.772452+03:00

[Raport complet pentru verificarea lui Viorel](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/reparatie-bancuri-20261023-064635/RAPORT.md).

- [x] Reanaliza constatărilor și copiile înainte: toate cele cinci lacune confirmate. Precizare: presentedFrames poate depăși numărul callback-urilor; egalitatea nu este cerută.
- [x] P3/P4: codul de ieșire real al clientului/observatorului, citirea logurilor, planul strict și identitățile componentelor pe fiecare variantă/rundă.
- [x] P3: contorul final de ieșire în agregator; eșantionul periodic putea rămâne în urmă. Încercările respinse și controalele sunt păstrate.
- [x] Garda audio: pidfd și refuz la verificare imposibilă; procesele străine nu sunt oprite și nu sunt declarate curățate.
- [x] Validatoarele ambelor bancuri: JSON strict, timpi finiți, tipuri și contoare coerente. 24 rulări/96 cereri vechi revalidate pe copii, fără rescrierea originalelor.
- [x] Verificarea Git izolată, aplicare efectivă; vechile succese prin Skipped patch nu mai sunt acceptate.
- [x] P3/P4 pe masterele actuale, U/P3/P4/ambele,3 runde fiecare, MacBook și Lenovo;53/53 teste configurate per variantă/gazdă.
- [x] Ciornele, README-urile, indexul și manifestul bancului actualizate. Uneltele instalate identic pe Lenovo; chitanța pachetului este în SYNC-VERIFIED.json al acestei runde.
- [ ] Separat: GN27 teste/chunk și candidat Lenovo; Firefox cu helper/checker final; adaptarea !2965 care păstrează INT_MAX. Acestea nu sunt defecte închise de reparația bancurilor.

Nimic publicat, comis sau împins în această rundă. Notele datate de mai jos păstrează starea istorică.

## Audit bancuri — 2026-10-23T06:37:07.892148+03:00

[Raport, dovezi și impact asupra rezultatelor](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/audit-bancuri-20261023-060922/RAPORT.md).

- [x] Recalculare pe ambele laptopuri:921 teste configurate/gazdă,24 rulări/96 cereri,720 cadre native; datele reale respectă verificările suplimentare. Pachetul anterior3613 fișiere:0 diferențe pe ambele înaintea acestor actualizări documentare.
- [x] Aplicare reală izolată a patch-urilor Chromium/WebRTC/checker/P3/P4; vechea metodă Git avea succes fals prin `Skipped patch`.
- [ ] P3/P4: propagarea ieșirii clientului, erorilor de citire și verificarea dovezilor/identităților pe fiecare variantă/rundă.
- [ ] Garda audio shell: citire imposibilă a unui proces viu nu trebuie acceptată ca oprire confirmată.
- [ ] Validatoarele browser: valori temporale finite/JSON strict și concordanța contoarelor de cadre.
- [ ] Înlocuirea metodei de verificare Git în uneltele auditate; noua dovadă izolată este deja salvată.
- [ ] P3/P4: matrice nouă upstream/P3/P4/ambele, cu baze și identități actuale, apoi împachetare finală. Matricea camerei nu activează aceste patch-uri.
- [ ] Actualizare factuală ciorne WebRTC/CITESTE/facetimehd și README v4.19; propagarea uneltelor lipsă/vechi pe Lenovo înaintea folosirii lor la căile istorice.

Auditul nu a modificat implementări sau patch-uri și nu autorizează publicarea. Restanțele GN/chunk/Firefox/backport !2965 rămân separate. Notele datate de mai jos păstrează starea istorică.

> **Retestare încheiată 2026-10-23T05:56:33.628348+03:00:** MacBook și Lenovo: **921 teste configurate/gazdă, 24 rulări browser /96 cereri, 720 cadre native**, inclusiv libcamera fizică Lenovo. 66 opriri curate și 6 aborturi originale așteptate. PW/WP sunt încă la vârfurile de azi-noapte, confirmat API+Git înainte/după probe. Chromium/WebRTC main au avansat; patch-urile se aplică și fișierele inspectate sunt neschimbate de ieri, fără a pretinde rularea noilor main-uri. **!936 este închis ca nenecesar; Julian anunță includerea fixului în0.5.19.** Ramura0.5 curentă încă nu îl conține. [Raport și dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/retestare-matrice-20261023-053324/RAPORT.md). Nicio nouă publicare, instalare sau ștergere în rundă. Notele de mai jos sunt istorice.

> **Încheiat 2026-10-22T23:57:08.187744+03:00:** curățarea A a eliberat **10,50 GiB**, fără ștergerea logurilor/proiectelor. Matrice actualizată pe ambele laptopuri: **921 teste configurate/gazdă, 24 rulări browser /96 cereri și 720 cadre native**; **66 opriri curate**, plus **6 aborturi originale așteptate** pe WP0.5/PW1.4. Master PW `110e1a42cefa`, WP `cfd76edb90c3`; PW1.6 =tag1.6.10. !936 are CI trecut, încă neintegrat. Proba GStreamer inițială Lenovo cu negociere JPEG/raw blocată este păstrată; seria nativă V4L2 folosește YUY2@30 explicit. [Raport și limite](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/curatare-si-matrice-20261022-230142/RAPORT.md). Documentele datate de mai jos păstrează starea istorică.

> **2026-10-22T22:50:16.810419+03:00:** [WirePlumber !936](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/936) publicat către0.5, 57/57 teste noi și CI trecut. Viorel a revocat amânarea; !917 este deja în0.5.18 și nu se retrimite. [Raport](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/preluare-wp05-si-spatiu-20261022-223253/RAPORT.md). [Analiză spațiu, fără ștergeri](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/preluare-wp05-si-spatiu-20261022-223253/SPATIU-MACBOOK.md): A propus 10,50 GiB. Notele datate de mai jos păstrează starea istorică.

> **2026-10-22T22:17:03.032978+03:00 — sincronizare încheiată pentru materialul de audit verificat:**22,291 fișiere de dovezi și documentele curente, manifeste SHA-256 pe ambele laptopuri. [Raport și acoperire](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/sincronizare-audit-completa-20261022-1824/RAPORT.md). PipeWire1.6.10 este publicat; cele două fixuri pentru cameră lipsesc încă din stabil. Master110e1a42cefa le păstrează, dar noile vârfuri necesită propria confirmare runtime. [Verificarea de cod](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/sincronizare-audit-completa-20261022-1824/PIPEWIRE-1.6.10-SI-MASTER.md).

> **Actualizare 2026-10-22T22:07:29.863269+03:00: WirePlumber !934 integrat pe master**, de Julian Bouzas la20:39 EEST, CI trecut. Ramura0.5/0.5.18 încă nu include fixul; preluarea rămâne amânată. [Index unic pentru auditor](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/INDEX-AUDIT-CURENT.md) · [dovada upstream](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/sincronizare-audit-completa-20261022-1824/INTEGRARE-UPSTREAM.json). Notele datate de mai jos sunt istorice.

> **Stare curentă 2026-10-22T18:27:21.777021+03:00:** [Index unic pentru auditor și reluare](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/INDEX-AUDIT-CURENT.md). WP !934 este publicat, **CI trecut**, review în așteptare;0.5 amânat. Indexul enumeră toate etapele, dovezile, bancurile și restanțele; notele datate de mai jos păstrează starea istorică.

# TODO — plan tehnic & stare reală

> **2026-10-22T17:49:15.965944+03:00 — Prioritățile1 și2 încheiate:** Lenovo/libcamera confirmate (240 cadre native,10 rulări/40 cereri browser), [WirePlumber !934](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/934) publicat către master, commit737443255a00. CI în rulare, review în așteptare.0.5 amânat, fără backport publicat. [Raport și chitanțe](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/confirmare-lenovo-wp-libcamera-20261022-172117/RAPORT.md). Celelalte patch-uri/porți rămân separate.

> **WP Lenovo/libcamera 2026-10-22T17:42:09.470359+03:00: prioritatea1 încheiată.**66/57 teste,24 opriri candidate curate vs6 aborturi vechi;240 cadre native și10 rulări browser/40 cereri. [Raport și dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/confirmare-lenovo-wp-libcamera-20261022-172117/RAPORT.md). MR master în pregătire;0.5 nu se publică acum. Restanțele WebRTC separate nu sunt închise de aceste probe.

> Clarificare WP: !917 este deja în master și0.5.18; candidatul separat WpSpaDevice rămâne local în ambele. [Situația pe ramuri](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/audit-candidat-wp-20261022-140534/SITUATIE-PE-RAMURI.md).

## Audit candidat WP — 2026-10-22T14:18:56.628959+03:00

- [x] Candidatul existent corespunde stivei reproduse; durata contextului și terminarea sincronă verificate. Nicio altă implementare creată.
- [x]16 controale suplimentare libcamera: manager activat/dezactivat/eliberat, fără camere enumerate; identități și oprire verificate.
- [x] !917 integrat este precedentul WpImplModule, nu reparația publicată a cazului nostru WpSpaDevice. Ciornă engleză pregătită, netrimisă.
- [x] Originea chunk-ului gol păstrată ca observație, fără atribuirea unui bug PipeWire.
- [ ] Lenovo/captură fizică libcamera/browser după17:30; GN pentru testele WebRTC rămâne separat.
- [Raport și ciornă](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/audit-candidat-wp-20261022-140534/RAPORT.md).

## Pregătire review și CLA — 2026-10-22T13:50:46.263705+03:00

- [x] API autentificat pe Chromium/WebRTC: Viorel Cernateanu, vrilutza@gmail.com. Chromium listează Google CLA semnat; WebRTC `src` nu cere acorduri locale Gerrit. Nu se repetă login/semnare.
- [x] Enumerarea se aplică pe main-urile curente Chromium e5220e91f1bc / WebRTC b38573bb56e5; producția atinsă este identică cu baza probată. Checkerul se aplică. Nu este afirmată compilarea întregului main nou.
- [x] Ciorne WebRTC/Mozilla/facetimehd actualizate; checkerul, chunk-ul și WP au mesaje/patch-uri distincte. Artefactele canonice de enumerare rămân neschimbate.
- [ ] Porțile restante: Lenovo/libcamera după17:30; GN pentru cele27 teste de chunk; Firefox cu ultimele schimbări; checkout-uri curate/presubmit și publicări aprobate. Originea chunk-ului natural rămâne separată.
- [Tabelul complet de maturitate](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/upstream-ciorne/final/STARE-TRIMITERE.md). [Dovezile verificării](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/pregatire-review-20261022-133726/RAPORT.md).

## Continuare MacBook, Lenovo oprit — 2026-10-22T12:53:44.693005+03:00

- [x] Candidat WirePlumber: master66/66, ramura0.5 57/57; 24 opriri corectate curate vs6 aborturi vechi așteptate pe PW1.4; GDB confirmă ambele callback-uri pe firul proprietar.
- [x] Candidat WebRTC pentru chunk gol/lipsă/corupt:27 teste ×4 antete PW sub ASan/UBSan;9 controale Chrome (2 aborturi vechi așteptate,5 capturi corectate,2 controale vechi fără fatal); componenta normală264/264 native.
- [x] Matrice normală MacBook cu noii candidați:8 rulări/32 cereri, oprire curată inclusiv PW1.4; recalculare independentă și identități verificate.
- [x] Banc libcamera separat:31 observator +14 integrare +77 regresii;40 verdicte reale păstrate. Patru pluginuri SPA construite cu libcamera0.7.2; nu este probă pozitivă în browser.
- [ ] Lenovo disponibil după17:30: verificare/sincronizare și candidații noi pe el; captură WebRTC pozitivă libcamera/UVC, cu graful și identitatea backendului verificate.
- [ ] GN pentru cele27 teste noi; Firefox cu ultimele schimbări; originea naturală a chunk-ului size0 și layout-urile brute neacoperite rămân distincte.
- [Raportul și restanțele exacte](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/extindere-libcamera-si-defecte-20261022-081019/RAPORT.md). Încercările proprii invalide sunt păstrate. Canonicul v4.18.4 și runda anterioară rămân neschimbate; nimic publicat/comis.

## Verificarea combinațiilor — 2026-10-22T07:27:58.459589+03:00

- [x] Patru PipeWire (1.4, tag1.6.9,1.6 după tag,master) × WPmaster/0.5 pe ambele laptopuri; surse fixate, suite Meson complete configurate, identități independente. Vârfurile remote sunt încă cele fixate.
- [x] Banc v4.18.4: rânduri cameră invalide, bool ca int și semnale fatale utility cu părinte rc0 respinse;264 controale relevante; istoricul validărilor păstrat.
- [x] Helper WebRTC complet compatibil cu antetele PW1.4;48.000 choice-uri SPA sub ASan/UBSan și14 unitare. Obiect Clang identic, patch final actualizat. *Precizare 24 oct: compatibil e doar helperul; modulul WebRTC nu compilează cu antetele 1.4 (`SpaValueIsType` din `pipewire_session.cc` folosește deja `spa_pod_type_size`), deci mesajul de commit nu mai pretinde compatibilitate cu 1.4.*
- [x] Candidat separat Start+StopCapture:8 rulări /32 cereri pe fiecare laptop cu bibliotecile client potrivite;264/264 native fiecare; intercalare veche reprodusă și corectată pe ambele. Nu se amestecă cu enumerarea.
- [ ] WirePlumber/PW1.4: oprire SPA pe alt fir, SIGABRT, reprodus și fără browser pe ambele; nereparat. Direcție: invocare pe firul proprietar, cu auditul ciclului de viață.
- [ ] Cadru gol către Chromium:0 octeți vs1.907.712 în controlul diagnostic MacBook, înainte de StopCapture; ProcessBuffers neschimbat nu exclude size0. Nereparat, originea producerii rămasă de izolat; rularea INVALIDĂ păstrată.
- [x] libcamera analizată: minimum Meson0.2.0 pentru PW1.4,0.6.0 pentru1.6/master; MacBook0 camere, Lenovo1 UVC. Control nativ prin SPA libcamera/PWmaster:30 cadre640×480, oprire curată. Browser libcamera netestat; bancul V4L2 nu este generalizat implicit.
- [ ] Firefox cu layout-ul helper și noua corecție de sincronizare; pașii autorului/CLA și publicări separate. Nu declarăm toate problemele închise.
- [Raport, dovezi și limite](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/validare-combinatii-20261022-053841/RAPORT.md). Secțiunile mai vechi de mai jos păstrează starea de la data lor. Nimic publicat/comis.

## Reverificare suplimentară cerută — 2026-10-21T20:41:59.032937+03:00

- [x] Repetare pe ambele laptopuri: tag1.6.9, ramura1.6, master; cicluri de redeschidere și diagnostic vechi/corectat, fără schimbarea patch-urilor înghețate. [Plan/stare](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/reverificare-cauza-20261021-203434/STATUS.md).
- [x] Vârfuri remote reverificate: încăb359cb0a1987 /34f82548a0ce /WP9ac17bbcc7da. Suitele configurate și264teste native au trecut din nou pe ambele. Build RAOP separat53/53 pe ambele; verificator exact după o eroare proprie de numărare. [Raport](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/reverificare-cauza-20261021-203434/RAPORT.md). Standalone18/18 cu fixture local RunLoop, cauza Thread::Current explicată.

## Încheiere pe ambele laptopuri — 2026-10-21T20:09:34.675229+03:00

- [x] Cauza aserțiunii demonstrată în funcțiile reale, pe ambele camere: checker activ după unlock; callback pe alt fir, aceeași adresă, contor1/fail. Corecția mută durata checkerului în lock: release0 înainte de unlock, callback0/OK. [Cauză și patch separat](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/investigatie-concurenta-webrtc-20261021-160840/CAUZA.md).
- [x] Tag PW1.6.9, vârful1.6 `34f82548a0ce`, master `55cc4f0dec1e` și noul master `b359cb0a1987`, WP `9ac17bbcc7da`, construite/testate pe ambele. Ultimul master:51/51 PW +66/66 WP pe fiecare; două teste RAOP neconfigurate din lipsa libplist, explicate separat.
- [x] Matrice:23 rulări/68 cereri pe fiecare laptop,16 capturi corectate valide și4 aborturi diagnostice așteptate pe fiecare, plus3 controale normale vechi. Perechea cu trasarea reală este separată.264/264 native pe fiecare,13 dezactivate nerulate. [Raport comun](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/retestare-ambele-20261021-172537/RAPORT.md).
- [x] Camera/portal/audio restaurate pe ambele, AppArmor/permisiuni temporare Lenovo eliminate/restaurate; sursele și507 artefacte originale neschimbate. Login CLI și numele Viorel Cernateanu confirmate pe ambele Gerrit-uri.
- [ ] Publicare: revizuirea autorului și CLA, bug/CL-uri separate; corecția nouă de sincronizare se pregătește separat de enumerare. Noul candidat netestat în Firefox; aserțiunea hardware standalone Thread::Current rămâne separată. Nimic publicat/comis.
- Sincronizarea finală a documentelor este consemnată prin REVIEW-MANIFEST.json/SYNC-FINAL.json în raportul comun; secțiunile datate de mai jos păstrează stările istorice.

## Continuare pe ambele laptopuri — 2026-10-21T17:30:40.369766+03:00

- [x] Mecanismul aserțiunii WebRTC confirmat: ordinea RAII; 3 reproduceri vechi,3 capturi corectate diagnostice,6 normale; 264/264 native cu componenta verificată. Banc FATAL:12 controale;22 verdicte arhivate neschimbate. [Raport](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/investigatie-concurenta-webrtc-20261021-160840/RAPORT.md).
- [ ] Cererea nouă: Lenovo +MacBook, tag1.6.9, ramura1.6 `34f82548a0ce`, master nou `55cc4f0dec1e`, WP `9ac17bbcc7da`. Construcții/teste și sincronizare în curs. [Plan](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/retestare-ambele-20261021-172537/PLAN.json).
- [x] Login CLI Gerrit pe ambele servere; Viorel verifică personal numele Google și CLA. Nimic publicat/comis.

## Înainte de drumul acasă — 21 octombrie

- [x] Aserțiunea WebRTC reprodusă 3/3; corecție izolată a ordinii RAII: 3/3 cu întârziere și 6/6 normale stabil/master. Banc FATAL întărit, 12 controale.
- [ ] Încheiere: recalculare independentă și proveniența componentei din suita nativă, apoi raport final. Observatorul nativ nu urmărea copiii lansatorului; încercarea nu este accept final.
- [Reluare și dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/investigatie-concurenta-webrtc-20261021-160840/RELUARE.md). Viorel pleacă; continuăm după revenire.

## Pregătirea trimiterilor — 2026-10-21T15:09:12.206989+03:00

- [x] Alternativa vivid scoasă din reproducătorul WebRTC; pachetele și sursele probate neschimbate.
- [x] Dubluri/status public verificate: Chromium 249953/40321987 Obsolete; folosim Bug: 40252886 ca raport conex activ pentru cazul STEPWISE. WebRTC: niciun duplicat direct identificat în căutările consultate.
- [x] Git OAuth pregătit doar local, identitate/global păstrate; helperul declară LOGIN_REQUIRED. Conturile browser/CLA nu sunt declarate inexistente.
- [x] Apply-check pe main-urile actuale Chromium e40d7b6a1623 /WebRTC 79bb12ff5894, fără rebase sau compilare nouă.
- [x] Dovezi pentru cererile PipeWire 1.6 pregătite: pasul se aplică; !2965 cere și adaptare care păstrează clamp-ul INT_MAX din stabil. Conflictul nu este trecut drept succes.
- [x] Ramura PW 1.6 `34f82548a0ce` testată separat de tag: 50/50 PW, 66/66 WP, seria repetată 8 VALID /32 cereri. Pasul și preferința încă defecte; backport adaptat netestat. [Raport](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/test-ramura-1.6-20261021-152542/RAPORT.md).
- [ ] Constatare nouă: aserțiune WebRTC OnStreamParamChanged `race_checker301` într-o încercare (proces principal Chrome rc0, utility abort, validator INVALID). Repetarea 8/8 nu o anulează. De izolat separat; nu se declară zero crash-uri sau atribuirea la patch.
- [x] Viorel confirmă conturile Chromium și WebRTC Gerrit create și autentificate în Chrome (21 octombrie).
- [ ] Viorel: citește codul/textele, confirmă CLA, schimbă numele Google în Viorel Cernateanu și comunică URL-ul noului bug WebRTC după publicarea textului revizuit. Login-ul CLI a reușit pe ambele Gerrit-uri (HTTP 200, email corect).
- [ ] După pașii personali: actualizarea Bug:webrtc:număr și uploadurile aprobate; Mozilla după URL-urile WebRTC; textele PW sunt ale lui Viorel; facetimehd după legăturile reale.
- [ ] Sincronizare Lenovo la revenirea accesului.
- [Instrucțiuni pas cu pas](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/PASI-PENTRU-VIOREL.md) · [Raport pregătire](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/pregatire-trimitere-20261021-144509/RAPORT.md). Nimic publicat sau comis.

## Camera în browsere — încheiere tehnică 2026-10-21T09:46:52.418627+03:00

- [x] Trei lacune în unelte reparate/instalate pe MacBook; 17/17 controale noi și 28/28 controale de manifest trecute.
- [x] Chrome complet cu helperul final: construit 08:46, confirmare incrementală cu amprenta întărită, 15/15 V4L2 și 264/264 suita activă; 13 dezactivate nerulate.
- [x] Campanie finală: 12 rulări /48 cereri /241 colectări; 36 capturi reușite și 12 NotFoundError așteptate. Încă 3/3 cereri explicite fără scalare pe master.
- [x] Jitsi Meet adăugat: 4 cazuri, previzualizare reală pe V4L2/PipeWire cu patch, NotFoundError fără patch. Întâlnire cu transmisie între participanți netestată.
- [x] PW e0ca5ed944df / WP 9ac17bbcc7da încă vârfurile remote la 09:42, probă fizică pe exact browserul final. Portal/audio restaurate, camera liberă, fără procese de test sau OOM observat.
- [ ] Propagare Lenovo la revenirea accesului; acolo este încă instalarea anterioară, nu aceste corecții.
- [ ] Publicare: revizuirea autorului, verificarea statusului/dublurilor, CLA/Gerrit, apoi aprobarea concretă pentru Chromium, WebRTC, Mozilla, cererile PW 1.6 și informarea facetimehd. Nimic comis/publicat aici.
- [Starea și dovezile](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/START-AICI-21oct.md). Notele datate de mai jos sunt istorice; restanțele tehnice închise aici nu se redeschid prin formularea lor anterioară.

## Corecții și confirmare Chrome — 21 octombrie, 09:26

- [x] Cele trei lacune din unelte sunt reparate pe MacBook: dependențe Git cu diff/fișiere noi, helper indirect fixat și manifest FIFO refuzat fără blocare. 17/17 controale noi și 28/28 controale existente de manifest trecute.
- [x] Confirmarea incrementală cu uneltele noi: rc=0, 0 pași noi. Testele native pe executabilul final: V4L2 15/15 și suita activă 264/264; 13 teste dezactivate nu au fost rulate.
- [ ] Campania fizică finală V4L2 / PipeWire 1.6.9 / mastere noi, restaurare și raport final — în curs.
- [ ] Propagarea noilor unelte/dovezi pe Lenovo, când este disponibil; nu blochează probele MacBook.
- [Raport, martori și rezultate native](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/inchidere-tehnica-20261020-194159/corectii-unelte-20261021-072252/RAPORT.md). Secțiunile de mai jos păstrează stările istorice la ora lor; nu constituie restanțe noi dacă sunt închise aici.

## Chrome construit — 2026-10-21T08:57:37.546745+03:00

- [x] Compilarea Chrome complet cu helperul final s-a terminat la 08:46, rc=0, 21.633 pași; executabilele chrome și capture_unittests prezente, amprente salvate.
- [ ] Trei corecții de unelte, confirmare incrementală cu amprenta întărită, teste native și probe fizice. Compilare reușită nu înseamnă încă validare funcțională a acestui browser.
- [Dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/inchidere-tehnica-20261020-194159/CHROME-FINAL-CONSTRUIT.json).

## Curățare A aplicată — 2026-10-21T07:18:33.449350+03:00

- [x] Numai A: 12/12 grupuri, **9,87 GiB eliberați**, spațiu disponibil **11,15 → 21,03 GiB**. Versiunile în uz și rezerva păstrate, B/C și /tmp neatinse; compilarea continuă. [Jurnal și rezultat](intretinere-sistem/analiza-spatiu-20261021-064453/aplicare-A-20261021-071704/RAPORT.md).
- [ ] Cele trei lacune ale uneltelor rămân de reparat: pregătire/testare izolată în timpul compilării, instalare după terminarea ei și confirmare incrementală. [Plan și originale fixate](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/inchidere-tehnica-20261020-194159/corectii-unelte-20261021-072252/PLAN.md). Nu se șterg obiectele compilării.

## Reauditare spațiu — 2026-10-21T07:10:26.075298+03:00

- [x] Categoria A reconfirmată: 89.406 intrări neschimbate; fără utilizări active/în medii, fără erori la verificarea cu sudo; 309 symlink-uri inspectate, fără referințe externe către selecție; indexurile npm și cele 30 arhive APT verificate. **9,87 GiB rămân propuși, nimic șters.** Versiunile curente și rezerva se păstrează.
- [Raport cu tabelele și dovezile](intretinere-sistem/analiza-spatiu-20261021-064453/a-doua-trecere-20261021-070538/RAPORT.md). Eliminarea așteaptă aprobarea selecției și o reverificare imediat înainte de operație.

## Analiză spațiu MacBook — 2026-10-21T07:00:18.363712+03:00

- [x] Inventar local și clasificare pentru aprobare: **A ~9.87 GiB** (cache-uri și vechi executabile nefolosite, cu versiunile curente/rezerva păstrate), B regenerabile cu efect asupra reinstalării/recompilării, C proiecte/date/dovezi. 89.406 intrări A inventariate; verificarea privilegiată nu a găsit referințe active sau erori. Docker conține baze de date ale proiectelor; Playwright este folosit de cinci instalări.
- [ ] Curățarea numai după aprobarea selecției. **Nu s-a șters nimic.** /tmp este tmpfs; cei 1.15 GiB de descărcări abandonate de acolo nu se adună la spațiul pe disc.
- [Raportul și tabelul complet](intretinere-sistem/analiza-spatiu-20261021-064453/RAPORT.md). Compilarea Chrome continuă și nu a fost modificată.

## Verificare KWin — 2026-10-21T05:56:43.141594+03:00

- [x] Pe MacBook nu există pachete KWin/Plasma instalate și nu rulează KWin. Testul `kwin-5523` folosește programe video care imită acel comportament. Bibliotecile KDE sunt necesare inclusiv pentru EasyEffects; simularea autoremove propune 0 eliminări. Nu s-a șters nimic și nu s-a eliberat spațiu prin această verificare. [Dovezi](intretinere-sistem/verificare-kwin-20261021-055643/RAPORT.md).

## Reauditare 2026-10-21T05:46:02.026418+03:00

- [ ] Amprenta surselor: include modificările și fișierele noi din dependențele Git, cu tratarea corectă a arborilor administrați de gclient. Reproducător izolat: hash neschimbat după editare și fișier nou.
- [ ] Faza Chrome: fixează și utilitarul indirect stare-constructie.sh, nu doar wrapperul. Reproducător izolat: helper schimbat, faza întoarce 0. Utilitarul real corespunde copiei arhivate, fără dovadă de schimbare.
- [ ] Manifest: deschidere fără blocare și refuz al FIFO-ului pe același descriptor. Reproducătorul actual rămâne în wait_for_partner. Probele reale au fișiere regulate și rămân susținute.
- Cele 170 depozite Chromium și 61 standalone au fost inspectate. Diferența clang-format din webpagereplay este un pin gclient contabilizat, nu o editare omisă. Testele/rulările existente nu sunt invalidate automat. Nu se schimbă scripturile fixate ale compilării active; după corecțiile uneltelor se face confirmarea incrementală înaintea probelor finale.
- [Raport și dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/inchidere-tehnica-20261020-194159/reaudit-21oct-0528/RAPORT.md). În această trecere s-au făcut numai verificări, nu reparații ale implementărilor.

## Camera în browsere — implementare 2026-10-21T04:54:33.756670+03:00

- [x] Banc v4.18: parser strict, pin prealabil și verificarea manifestului la colectare/ieșire; 209 controale MacBook, 3 rulări fizice /12 cereri. Lenovo: sincronizare verificată și 29 controale de manifest trecute.
- [x] WebRTC standalone oficial: GN video_capture_tests construit, presubmit complet cu 0 erori/0 avertismente, formatter fără diff; 14 teste noi +1 existent trecute. Suita hardware se oprește cu aceeași aserțiune Thread::Current() și fără patch; nu este numărată ca trecută.
- [ ] Chrome complet cu helperul final: compilare în curs, apoi capture_unittests și probele fizice ale exact acelui executabil. Nu se schimbă sursele compilării active.
- [x] Mastere PW e0ca5ed944df / WP 9ac17bbcc7da construite și testate: 53/53 PW cu suita principală activată, 66/66 WP. Proba fizică pe această pereche rămâne după compilarea browserului.
- Cache-ul de obiecte Firefox este arhivat și verificat pe Lenovo înaintea eliberării copiei locale; sursele, variantele, pachetele și logurile sunt păstrate.
- [Starea curentă și dovezile](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/START-AICI-21oct.md). Secțiunile mai vechi de mai jos consemnează starea la data lor. Nimic nou comis sau publicat.

## Precizări după audit — 2026-10-20T19:27:13.289258+03:00

- Corectură la rezumatul meu: 37/37 PipeWire = 9 pluginuri SPA + 1 SPA UMP + 26 validări JSON + 1 protocol nativ; suita principală era `tests=disabled`. Capturile reale sunt dovezi separate. Nu declarăm suita completă trecută.
- Bancul principal există: `BANC-CURENT.json` → v4.17 / `banc-v4-20oct`, intrarea `banc-curent.sh`; START-AICI îl indică acum explicit. Parserul de manifest este încă de reparat.
- Testul diferențial recompilat independent: 300.000 comparații pe fiecare dintre două versiuni SPA, 0 diferențe; mutantul este detectat. GN/presubmit standalone și execuția layout-ului final în browser nu sunt închise de acest test.
- Cele 507 de manifeste bine formate includ copii/controale, nu 507 probe fizice independente. Probele reale verificate anterior rămân susținute.
- Textele upstream trebuie scurtate/corectate conform domeniului dovedit; nu au fost editate în această trecere. Nici implementările, bancul sau arhivele originale nu au fost schimbate; nimic șters/publicat.
- [Răspuns și dovezi](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/raspuns-audit-20261020-192349/RAPORT.md).


## Ultimul master PipeWire/WirePlumber — 2026-10-20T19:04:03.468345+03:00

- Verificat pe MacBook: PipeWire `1a83c8211eae` (5 commit-uri noi), WirePlumber `b17b46e84d2c` (neschimbat); **37/37 + 66/66**, patru rulări reale Chrome/Firefox fără/cu patch, **16 cereri și 69 colectări** conforme. Portal/audio restaurate; camera închisă. Manifestele reale verificate strict independent, bancul nu este reparat tacit.
- Ultimul commit properties inițializează diagnosticul. Am demonstrat separat că wrapperul public raportează încă 0 la obiect invalid, și înainte/după commit. Refactorizarea PulseAudio schimbă Audio/Duplex source→monitor; efectele audio reale rămân neverificate. Nu sunt reparațiile enumerării sau ale bufferelor.
- **Rămân deschise:** parserul strict al manifestelor în banc; GN/presubmit WebRTC standalone; browser complet coerent pentru layout-ul final WebRTC dacă îl declarăm probat exact; pregătirea conturilor/bug-urilor și aprobările de publicare. Nu pretindem zero regresii în orice proiect.
- [Punct unic de intrare](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/START-AICI-20oct.md) · [Raportul masterelor](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/retestare-mastere-20261020-185216/RAPORT.md). Documente/dovezi: [sincronizare Lenovo](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/sincronizare-audit-mastere-20261020-190535/RAPORT.md), cu rezultat hash separat; masterele nu sunt declarate testate fizic acolo.


## Reauditare camera/banc — 20 octombrie, 18:36+

**Nu este închis totul:** validatorul acceptă greșit un manifest trunchiat sau cu o cale repetată, marcând proveniența „completa”. Cele două contraexemple sunt demonstrate pe copii; datele reale au manifeste complete și distincte și rămân susținute. **Reparația strictă a manifestului este de făcut**, apoi controale și propagare Lenovo. Mai rămân GN/presubmit WebRTC standalone și un browser complet coerent pentru execuția exact a noului layout WebRTC cu helper; probele bune actuale folosesc variantele salvate. 241 controale existente trec, 16 rulări/64 cereri/282 colectări recalculate, 5.323 intrări de manifest intacte. Niciun patch sau banc modificat în această trecere de audit. Nicio publicare nouă.

[Starea unică și navigarea](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/START-AICI-20oct.md) · [Audit](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/audit-inchidere-20261020-183854/RAPORT.md).


## Camera în browsere — actualizare 20 octombrie, seara

- **Mastere verificate din nou:** PipeWire `c2fec6c037a1`, WirePlumber `b17b46e84d2c` (câte 4 commit-uri noi față de prânz). Pe MacBook: 37/37 și 66/66 teste; 4 probe fără/cu patch în Chromium/Firefox, 16 cereri și 70 colectări conforme. Portalul și audio restaurate.
- **Pachet Chromium:** formatat, 6 fișiere, 264 teste și presubmit conforme. SHA-256 `7e2b3eaac2c3961c114102ff45ee3de177252627d1b9c575e24c504d2c0852e1`.
- **Pachet WebRTC:** 6 fișiere, helper comun și 14 teste SPA reale; 14/14 și control vechi 3/11 conform. SHA-256 `695c556d2ddbc347b22662ffa2cbfd82bdc894622ea2635b7c6c6e80558f2b49`. **Restanță: GN/presubmit complet în mediul WebRTC standalone/CI**, absent din checkout-ul Chromium. Nu este declarat gata tehnic fără această precizare.
- **Lenovo disponibil:** banc v4.17/controler/P3/P4 copiate, 29 amprente verificate; 123 controale și o probă reală UVC/V4L2 cu 4 capturi conforme. Camera închisă, formatul inițial restaurat. Masterele noi și campania fizică P3/P4 **nu** au fost rulate acolo. Wrapperul P3/P4 necesită căile build-urilor Lenovo înaintea folosirii media.
- **Încercare neacceptată:** Chrome din out/Release (construit doar parțial pentru țintele mici) iese 127 cu simbol Blink lipsă. Bancul propagă eroarea; nu afectează variantele salvate folosite în probele master valide. Nu pornește o nouă compilare completă în această pregătire.
- **Ciorne:** Chromium/WebRTC, Mozilla și informare facetimehd pregătite; dovezi PipeWire originale selectate, textele PipeWire rămân ale lui Viorel. CLA/Gerrit, revizuirea autorului, statusul bug-ului/dublurile și aprobările concrete de publicare rămân deschise. **Nimic nou comis sau publicat.**
- [Plan curent](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/PLAN-TRIMITERE-UPSTREAM-20oct.md) · [Raport și jurnal](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/pregatire-pachete-20261020-132503/RAPORT.md) · [Probe master](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/reverificare-mastere-20261020-173452/RAPORT.md).

> **STARE** · singurul document de aici care spune „acum"; secțiunea [0.1](#01-rapoarte-trimise-upstream--tablou) e tabloul upstream, actualizat pe **19 octombrie 2026** prin API și arhive publice. Restul secțiunilor sunt datate și se citesc ca istorie.

Fișier unic: **ce e rezolvat**, **ce e deschis și se poate repara**, **ce e won't-fix** și **ce s-a respins tehnic**
(cu dovada, ca să nu fie repropus). Înlocuiește și absoarbe fostele `ANALIZA_TEHNICA_UNIFICATA.md`,
`hard_issues_deep_analysis.md`, `todo_full_technical_breakdown.md`, `unresolved_todo_technical_plan.md`.

| | |
|---|---|
| **Hardware** | MacBookPro14,1 (A1708), i5-7360U 2C/4T, Iris 640, 8 GB RAM, Apple S3X NVMe, BCM4350C0 (WiFi PCIe + BT UART), FaceTime HD, CS8409/CS42L83 |
| **Software** | Debian testing/forky, kernel `7.1.13+deb14-amd64` (+ `7.1.12` păstrat ca rezervă, DKMS construit pe ambele), pipewire 1.6.8-1, wireplumber 0.5.17-1, GNOME/Wayland. Driver cameră: DKMS `facetimehd/0.7.2`. *(Verificat pe mașină pe 12 sep 2026; pachetele PipeWire/WirePlumber reverificate cu `dpkg` pe 18 sep.)* |
| **Verificat pe viu** | Cifrele de BT/WiFi: **8 august 2026**, pe **196 de boot-uri** (19 mai → 8 aug); anterior 27 iulie, 173 de boot-uri. Starea upstream și cea a mașinii: **12 septembrie 2026**, prin API și direct pe mașini. Ce nu s-a putut reverifica e marcat explicit `⏳ neconfirmat`. |
| **Stare de bază** | Problemele hardware și configurația de mai sus sunt consemnări datate. **Upstream, verificat pe 6 nov:** **20 PR-uri facetimehd, 21 de MR-uri PipeWire, firmware #14 și 4 CL-uri Chromium/WebRTC integrate**; deschise: facetimehd #356 (Draft), #360, #361, firmware #16, audio #189, Debian dkms !8, KMSAN v2 (Acked-by pe 3/4). *(Starea din 19 oct, păstrată:)* deschise atunci: PipeWire !2951, facetimehd #356 (Draft) și #360, firmware #14 și #16, audio #189, Debian dkms !8. **Nou:** autorul lui #357 a modificat codul după observațiile noastre (de reverificat); #359 a preluat comentariul propus, dar rămâne deschis; #336 este închis de raportor, cu mulțumiri. Cele două patch-uri kernel KMSAN sunt publice, fără răspuns. Tabloul complet: [secțiunea 0.1](#01-rapoarte-trimise-upstream--tablou). |

**Legendă:**

| Simbol | Sens |
|---|---|
| ✅ | Rezolvat și verificat — rămâne doar ca referință |
| 🟢 | Deschis, fixabil local, plan clar, risc mic |
| 🟡 | Deschis, are nevoie de un experiment/măsurătoare înainte de decizie |
| 🔵 | Deschis, depinde de upstream — local nu există fix curat |
| 🔴 | Won't-fix (limitare hardware/firmware reală) |
| ❌ | Propunere **respinsă** (greșită tehnic sau periculoasă) — vezi Anexa C |

---

## 0. Tabloul complet

| # | Subiect | Status | Ce mai e de făcut | Secț. |
|---|---|---|---|---|
| 1 | Bluetooth mort la ~14% din boot-uri (`-110`) | 🟡 activ | experiment de 3 linii care separă „warm vs cold"; SMC reset ca remediu | [1](#1--bluetooth-bcm4350c0--init-eșuat-la-14-din-boot-uri) |
| 2 | WiFi BCM4350 — desincronizare ring, risc de panică | 🟡 activ | raport upstream cu dovezile din pstore; monitorizare cu prag | [2](#2--wifi-bcm4350--desincronizare-ring-msgbuf) |
| 3 | Cameră — partajare de buffere fără `SPA_META_Busy` (aplicațiile îngheață) | 🔵 upstream | **Starea curentă (19 oct) și pașii rămași: [0.1](#01-rapoarte-trimise-upstream--tablou). Detaliile de mai jos consemnează etapele din 16–17 oct.** **15 MR-uri PipeWire și 20 PR-uri facetimehd integrate**; regresiile din cache-ul de negociere (#5517, #5523) reparate prin !3044 (13 oct). Rămân: P3 (ParamBegin la clienții vechi — Firefox/Chromium snap) și P4 (rata camerei), testate, netrimise, **încă necesare pe master `6c3d3be2c` (16 oct, MacBook și Lenovo: Firefox/Chromium snap W 0/3 → W34 3/3; libcamera W new rate 3/3 → 0/3); master acum `e86cffd0e`, arbori recalculați**; **facetimehd #358: regresie reală din #343 pe PipeWire < 1.4.10; #359 o repară, testat 16 oct pe modulul real (martor 6dc8cd8: 0–1 cadre, cu #359: ~290); 7 issue-uri + recenzii #357/#359 postate; **driverul zilnic din 17 oct 12:20 = master 6dc8cd8 + PR #359 + PR #360 (DKMS `0.7.2-6dc8cd8-pr359-pr360`, build-id `b50cac8a…`, pe 7.2.9 și 7.2.8; testat: G_PARM 30/1, 7 rate și în PipeWire, 30,17 fps prin pipewiresrc, v4l2-compliance 57/57; stabilitate: `pipewire-5363/scripts/verifica-fthd-zilnic.sh`)**; wiki actualizat 17 oct (Home `78e1e28`, Installation `2415136`, Get-Started `54c72e6`, auditate 3 runde), răspunsuri pe #336 și #299 (mkdeb/mkdsc), issue #361 (dkms.conf 0.7.0.1 în 0.7.0.3/0.7.2), descrierea firmware #14 corectată; **#356 (warmup, ciornă; `aa14a73` = v2, cu oprirea sigură) rămâne pe mai târziu, după ce se stabilizează upstream-ul PipeWire — decizia lui Viorel, 17 oct; combinat cu master + #359 + #360 se compilează curat, dar n-a rulat pe cameră lângă #353**; **17 oct, după acceptul auditorului (6 runde) și OK-ul lui Viorel: [PR #360](https://github.com/patjak/facetimehd/pull/360) (rate FPS, `ef167b8`) și [firmware PR #16](https://github.com/patjak/facetimehd-firmware/pull/16) (#11, calea make/1.43.0, `63eb6e0`) deschise; comentariul nostru de pe #359 editat (comentariul de cod propus, fără Debian); fork vrilutza/facetimehd: README actualizat (`0ed8a3f`), master = `6dc8cd8`; patch-ul --dmg (`cff5678`) rămâne local**; **17 oct: REGRESIE A NOASTRĂ — #331 (`fc8e372`, ENUM_FRAMESIZES ca interval, doar pe master) strică Chrome și Chromium (V4L2 și PipeWire) și Firefox pe PipeWire; cu o dimensiune fixă merg toate; Snapshot: 320x240 în loc de 1296x736 (măsurat 19 sep; nerulat 17 oct). Auditul (17 oct 16:29) localizează o parte în pluginul GStreamer al PipeWire 1.6.x (pierde preferința la conversia în caps), reparată pe master de `acea30afa` (al nostru, 22 aug), absent din 1.6. Confirmat independent pe Ubuntu 26.04.1 cu `vivid`. Cauza: Chromium (V4L2) și libwebrtc (PipeWire) nu suportă STEPWISE; V4L2 e corect. Patrik, la integrare (5 oct): „Worst case we must revert this”. Raport pentru auditor: `facetimehd-16oct/browsere-17oct/RAPORT-BROWSERE-pentru-auditor.md`; auditorul recomandă (a): revenirea DOAR a enumerării la dimensiunea nativă DISCRETE (S_FMT acceptă în continuare dimensiunile mai mici); întâi întărirea bancurilor; nimic trimis. Rezoluția pe model e corectă (citită din firmware; tabel pe 8 modele în `rezolutie-17oct/REZULTAT.md` §6); pentru iMac, MacBook Pro 2011–2013 și senzorii 8221/1222/9112 n-avem date: pe viitor, un issue cu instrucțiuni prin care utilizatorii raportează modelul, id-ul senzorului și linia „within [0, 0][W, H]”**; garda audio v4 (oprire verificată, capcana EXIT păstrează eșecurile; runda 5) pentru daemonii de test (`pipewire-5363/scripts/garda-audio.sh`) pusă în proba-358, de adoptat în suita P3/P4 înainte de următoarea rulare** — `pipewire-5363/rezultate/facetimehd-16oct/`. PipeWire !2951 deschis. Starea completă, la 19 oct: [0.1](#01-rapoarte-trimise-upstream--tablou) | [3](#3--camera-facetime-hd--partajare-de-buffere-nesigură) |
| 4 | Sacadare cu 2 browsere + saturație termică | 🟢 | curățare fizică + tab-ul Chrome; abia apoi eventual daemon de ventilator | [4](#4--termic--sacadare) |
| 5 | Suspend / s2idle | 🟡 opțional | experiment reversibil, dacă chiar vrei suspend | [5](#5--suspend--s2idle) |
| 6 | Zgomot de log (DMAR / ACPI / SGX / nvme0n2) | 🔴 | nimic — vezi de ce „fix-ul fără dezactivarea IOMMU" nu funcționează | [6](#6--zgomot-de-log) |
| 7 | Tot ce e deja închis (NVRAM, audio, RAPL, rfkill, kernel…) | ✅ | nimic | [7](#7--rezolvate-arhivă-tehnică) |
| **8** | **Opriri spontane, fără urmă în jurnal** | 🟠 **recidivă ×2 pe 24 sep; pistă hardware** | **17 oct, găsit de `verifica-fthd-zilnic.sh`: pornirea din 15 oct 17:57 s-a terminat BRUSC pe 16 oct la 03:33:11, imediat după „Suspend key pressed short” → „suspend.target is masked, refusing operation”, fără niciun mesaj de oprire; următoarea pornire 03:56:30. Cauză necunoscută: Viorel nu-și amintește dacă a oprit-o din buton (întrebat 17 oct).** **prima moarte cu punct fixat**, prin netconsole: la `Virtual VTT enabled`, în bringup-ul DDR40, încărcând modulul **stock**. 15 încărcări în ziua aia, una fatală. A doua moarte, în altă etapă (pornirea firmware ISP), **cu #340 încărcat** — deci patch-ul nu le închide. **`pstore` e gol la fiecare moarte ⇒ niciun panic**, zero MCE, zero termic: mașina nu se prăbușește, se oprește. Trei din cele cinci morți vechi au fost **noaptea, cu mașina inactivă**, deci camera nu e explicația generală. **Pistă nouă: bateria — 1446 de cicluri, 62 % din capacitatea de proiect.** Dacă ține, nu există patch, e înlocuire de piesă. **25 sep, prima zi de logger:** 115 eșantioane cu `ac=0` în 3 episoade (kernelul nu le loghează deloc), iar rezistența internă a bateriei iese **≈320 mΩ** din 129 de puncte de descărcare, față de 100–200 tipic. La un vârf de 5 A căderea ar duce tensiunea la ~10,7 V, lângă pragul de tăiere al unui 3S. **25 sep 16:17 — oprirea a fost prinsă cu logger-ul activ, și ipoteza bateriei NU se confirmă:** ultimele 14 eșantioane arată `ac=1`, baterie plină, **12,397 V stabil la 2 mV, curent 0**. Nicio cădere, niciun episod pe baterie. Punctul de moarte: `Full memory verification succeeded`, în timpul unei încărcări de modul. **Toate trei morțile cu date bune sunt în bringup-ul ISP**, `pstore` gol la toate. Rezervă: la 1 s nu se vede un tranzitoriu de milisecunde. **25 sep 17:10:42 — a PATRA oprire**, tot la experimentul de crop, `pstore` gol iar. Noutate: kernelul a tipărit `WARNING videobuf2-core.c:1797 vb2_start_streaming` de **7 ori** în boot-ul mort și de **4 ori** în cel de la 16:17, **0** în cele două dinainte — ambele boot-uri moarte de azi sunt exact cele cu avertismentul. **n=2, corelație, NU cauză**: un `WARN_ON` nu oprește o mașină. **Probabilitatea bateriei, reevaluată:** ~5 % pentru morțile legate de cameră (curent zero pe AC ⇒ bateria nu e în circuit), ~25–30 % pentru cele de noapte, cu mașina inactivă. Experimentul de paritate **oprit**: o oprire la două încercări. JURNAL §46, §55, §58, §59 | [8](#8--opriri-spontane--cauză-nedeterminată) |

**Ordinea recomandată:**

| Prioritate | Acțiune | Efort | Risc | Câștig |
|---|---|---|---|---|
| **P1** | Curățare fizică ventilator + radiator (+ eventual PTM7950) | 1-2 h | mediu (demontare) | marja termică — măsura principală anti-sacadare |
| **P2** | Identificat tab-ul Chrome de 10-13% (`Shift+Esc`) | 5 min | zero | ~10% CPU permanent |
| **P2** | Hook de shutdown care logează verbul (`reboot`/`poweroff`) | 15 min | mic | răspunde la întrebarea BT `-110` — separă warm reboot de power-cycle real |
| **P3** | Raport upstream `brcmfmac` cu dovezile din pstore | 1-2 h | zero | poate scoate riscul de panică definitiv |
| **P4** | Experiment s2idle (doar dacă vrei suspend) | 30 min | mediu, reversibil | lid-close real |
| **P5** | Daemon de ventilator pe `fan1_min` dinamic | 2 h | mic (dacă se face corect) | mic — doar cazul „rafală după liniște" |

*(Scos din listă pe 8 august: „persistența patch-ului `FTHD_BUFFERS=8`". Patch-ul nu mai există —
vezi [secțiunea 3](#3--camera-facetime-hd--partajare-de-buffere-nesigură).)*

**Nu e în tabelul de mai sus, dar e deschis:** [secțiunea 7.9](#79-️-sursele-sunetului-la-fiecare-upgrade-de-kernel) — descărcarea surselor sunetului de pe kernel.org la
fiecare upgrade de kernel. Stă în [secțiunea 7](#7--rezolvate-arhivă-tehnică) fiindcă acolo o cauți, la upgrade, nu în lista de probleme active.

---

## 0.1 Rapoarte trimise upstream — tablou

**Stare curentă verificată pe 6 noiembrie 2026, 13:47 EET:** [raport complet](pipewire-5363/rezultate/urmarire-pr-6nov-1345/RAPORT.md) și secțiunea de sus a acestui fișier. 58 de fire GitHub, 36 freedesktop, 2 GNOME, 2 Salsa, 4 CL-uri Gerrit. **21 de MR-uri PipeWire** proprii integrate (niciunul deschis), 20 de PR-uri facetimehd, facetimehd-firmware #14, toate cele 4 CL-uri Chromium/WebRTC. Tabelele de mai jos au rânduri actualizate pe 6 nov acolo unde starea s-a schimbat; restul detaliilor datate 19–20 octombrie sunt arhivă.

*(Verificarea anterioară, 27 octombrie: [raport](pipewire-5363/rezultate/stare-trimiteri-20261027-001403/STARE.md) — 55 fire GitHub, 37 GitLab, 4 CL-uri Gerrit; 20 PR-uri facetimehd și 18 MR-uri PipeWire integrate atunci.)*

**Arhiva verificării din19octombrie2026.** Verificare prin API, cu acces autentificat la GitHub,
freedesktop, GNOME și Salsa: **51 de fire GitHub și 44 de fire GitLab, în 13 proiecte/repository-uri**,
inclusiv fire de context și propuneri ale altora. Căutarea include contribuțiile publice descoperite
din cont, evenimentele de comentare și trimiterile din acest document; nu reprezintă o numărătoare
de 95 de contribuții proprii. Am citit și arhivele complete ale celor două bug-uri Debian și ale
seriei KMSAN. „Publicat”, „review favorabil” și „integrat” sunt stări distincte.

### Noutăți și următorii pași — 19 octombrie

| Unde | Ce s-a schimbat | Ce urmează |
|---|---|---|
| [facetimehd #357](https://github.com/patjak/facetimehd/pull/357) | **Deschis.** Autorul a adăugat azi `94d44e87a002` (17:46 ora României: aplicarea expunerii manuale la pornire și bias numai în modul automat) și `e99eaf7f27f6` (17:51: payload-ul ratei rămâne pe 16 biți). Mesajele răspund observațiilor noastre din [review-ul de pe 16 oct](https://github.com/patjak/facetimehd/pull/357#issuecomment-6221910309). | Recitirea și testarea noului head `e99eaf7f27f6`. **Actualizarea codului nu este încă o reparație validată de noi pe hardware.** |
| [facetimehd #359](https://github.com/patjak/facetimehd/pull/359) | **✅ Integrat 3 nov 19:19 UTC** de patjak (`41ef3588`); #358 închis. *Arhivă:* deschis; [autorul a răspuns pe 17 oct](https://github.com/patjak/facetimehd/pull/359#issuecomment-6234114178) și a adăugat comentariul propus în `633c511a673d`, cu `Suggested-by: Viorel Cernateanu`. | Cererea de restaurare a comentariului este satisfăcută; urmărim integrarea PR-ului. |
| [facetimehd #336](https://github.com/patjak/facetimehd/issues/336) | **Închis de raportor pe 19 oct, 07:58 ora României**, cu [mulțumiri](https://github.com/patjak/facetimehd/issues/336#issuecomment-6260010132), după explicația noastră despre DKMS și wiki. | Fără acțiune rămasă în acest fir. #299 rămâne deschis, fără răspuns nou la comentariul nostru. |
| [PipeWire !3060](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3060) → [!3061](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3061) | După raportarea noastră despre `dont_reconnect`, autorul a trimis !3061; **integrat pe 14 oct, 11:20 UTC**, commit `d25265653e4e`. | Reparație upstream a altui autor, fără patch local suplimentar de trimis și fără a crește numărul MR-urilor noastre integrate. |

**Lanțul camerei, lucru local netrimis:** Chromium/V4L2 și libwebrtc/PipeWire sunt comparate fără/cu patch
în construcțiile locale. **20 oct: bancul Firefox v4.16 închide pierderea codului de ieșire** (vechi 23→0,
nou 23→23); 60 de controale trec. Matricea Firefox 158 este repetată integral pe camera MacBook-ului:
**19 probe noi, 76 de cereri, toate dovezile VALID**, cu coduri -15 după TERM cerut de banc, fără KILL,
curățare confirmată și supraveghetori/observatori/lansatoare cu 0. Pe PW fără patch rămâne NotFoundError;
cu patch capturează. V4L2 este identic, inclusiv refuzul cererii 1296×736. PW 1.6.9 păstrează hardware 1296×736;
master c5d2671e944a permite 640×480 și 1296×736, dar Firefox scalează ieșirea 320×240 din 640×480.
Mesajele IPC de la oprire sunt reproduse și fără cameră; garda distinge TERM cerut de cel extern.
Portal restaurat, camera închisă și audio configurat. Nu certificăm viteza, pixelii ori absența universală
a crash-urilor interne. Datele vechi sunt intacte. Rămân revizuirea autorului, CLA/Gerrit, numărul real
al bug-ului WebRTC, raportul Mozilla și aprobările separate de publicare. Cererile PipeWire 1.6 pentru
`cefb4e926` și !2965 sunt separate, cu textele lui Viorel.
[Raportul reparației și al noilor probe](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/firefox-19oct/reparatie-iesire-20oct/RAPORT.md).

**Audit consolidat 20 octombrie și reparația ulterioară:** auditul a găsit pierderea erorilor
intermediare ale colectorilor, acceptarea greșită a identității P3/P4 la eroare awk și lipsa verificării
ieșirii browserului în bancul general. **Toate trei sunt acum corectate:** banc comun v4.17 în
`browsere-17oct/banc-v4-20oct/`, intrare `banc-curent.sh`; P3/P4 instalat v4. Ultima serie: **241 de
controale conforme**, plus pornire/oprire Chromium real pe about:blank fără cameră. Codul bancurilor
vechi și 1.601 intrări de manifest rămân intacte. Nu a fost repetată campania fizică în această
intervenție; copiile Lenovo se sincronizează/verifică înainte de folosire.
**Completare ulterioară, 20 oct:** integrarea reală a bancului v4.17 este acum terminată:
8 rulări Chromium/Firefox pe V4L2 și PW 1.6.9, 32 cereri conforme cu planul, 139 colectări cu 0,
ieșiri consemnate și curățare confirmată, codul neschimbat față de cele 241 de controale.
Lenovo rămâne pentru după 18:00; verificarea noilor vârfuri upstream este o etapă separată.
[Raportul integrării](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/validare-integrare-v4.17-20261020-122923/RAPORT.md).
**Mastere verificate ulterior:** PipeWire c5d2671e944a (neschimbat), WirePlumber 28fe47bd
(nou, construit separat); teste 37/37 și 66/66. Încă 4 probe fizice Chromium/Firefox, toate VALID,
16 cereri conforme și 73 colectări cu 0; portal/audio restaurate și verificate.
[Raport mastere](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/verificare-mastere-20261020-124136/RAPORT.md).
[Reparații, martori vechi/noi și rezultate](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/reparatie-trei-bancuri-20261020-120719/RAPORT.md).

**P3/P4:** verificatorul local a fost reparat pe 18 oct; jurnalul consemnează 61 de controale conforme.
Aceasta nu este o nouă validare hardware a patch-urilor și nu separă efectul fiecăruia în comparația
W/W34. Copiile de pe Lenovo trebuie verificate înainte de utilizare. Jurnal local:
`reparatie-banc-p3-p4-18oct/JURNAL.md`.

Pentru celelalte fire urmărite nu am găsit răspunsuri noi care să schimbe pașii de mai jos.
Acest tur actualizează urmărirea; nu publică patch-uri, comentarii sau răspunsuri noi.

### Camera în browsere — următorii pași, 20 octombrie

[Plan actualizat pentru trimiterea upstream](pipewire-5363/rezultate/facetimehd-16oct/browsere-17oct/PLAN-TRIMITERE-UPSTREAM-20oct.md).
Firefox și probele de integrare sunt terminate. **Lenovo este amânat la cererea lui Viorel;
nu blochează trimiterea.** Pachetul WebRTC actual include numai AUTHORS și pipewire_session.cc;
recomandăm integrarea testelor de regresie în proiect înainte de presubmit/upload. Urmează
finalizarea pachetelor, presubmit-uri, revizuirea autorului și verificarea CLA/Gerrit, bug/CL WebRTC,
CL Chromium, raport Mozilla, două cereri PipeWire 1.6 și informarea lui Patrik cu linkuri.
Ramura 1.6 a fost actualizată prin fetch la 5aca348d1464: cele două reparații cerute încă lipsesc.
Upload-urile trebuie urmate de solicitarea review-ului; consemnăm URL-uri, reviewer și CI.
Nu a fost făcut niciun commit sau upload prin actualizarea planului.

### Rezumatul contribuțiilor noastre

| Proiect | Integrate | Încă deschise | Închise fără integrare separată |
|---|---|---|---|
| `patjak/facetimehd` | **20 PR-uri** | **#356, Draft; #360** (verificat 20 nov; #364 al altui autor, integrat 20 nov, înlocuiește revenirea la #331) | niciuna |
| PipeWire | **21 de MR-uri** (6 nov: + !3077, !3078, !3079, !3097, !3098, !2951) | **niciunul** (6 nov) | !2966 absorbit în !2965; !2980 retras; **!3046 închis 13 oct — Wim a integrat propria variantă (`c04bf4fd8`, „See !3046”)** |
| WirePlumber | **!934** + fixul din !895 (`74e49995`, 3 nov) | niciunul | !936 (0.5) închis |
| `patjak/facetimehd-firmware` | **#14, #16** (6 nov) | niciunul | #15 absorbit în #14 |
| Chromium / WebRTC (Gerrit) | **4 CL-uri**: 8648509, 511140, 511141, 511160 (3 nov); Chromium stable cu reparația: M159, 8 dec | niciunul | — |
| Firefox (Mozilla 2085509) | backport preluat de Jan Grulich: D343945 pe autoland (20 nov) | D343942, D343946 (20 nov) | — |
| `davidjo/snd_hda_macbookpro` | niciuna | **#189** (încă `mergeable` după schimbarea master-ului din 14 nov) | — |
| Linux x86/KMSAN | 0 integrate | **v2 (4 patch-uri, 1 nov)**: Acked-by pe 3/4 de la Hildenbrand și Rapoport; fără răspuns x86/KMSAN (verificat 20 nov) | v1 (6 oct) înlocuit de v2 |
| Debian `dkms` (Salsa) | — | **!8** (3.4.4), CI 11/11 verde; fără răspuns (verificat 20 nov) | — |

Numerele de PR/MR sunt numere de contribuții, nu de commit-uri. #346 și #355 din facetimehd,
precum și v4l2loopback #659 și Snapshot !464, sunt ale altor autori și sunt urmărite separat.

### Ce a rămas deschis și ce s-a spus în review

| Unde | Stare verificată | Ultimul semnal relevant / pas rămas |
|---|---|---|
| [PipeWire !2951](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2951) | **✅ Integrat 6 nov 08:55 UTC** de wtaymans (`97699d70`), după rebazarea din 6 nov dimineață. *Arhivă:* head `b1c1ca538c4c`; API-ul raportează `unchecked` la 19 oct; `allow_collaboration` activ. Ultimul [pipeline reușit](https://gitlab.freedesktop.org/vrilutza/pipewire/-/pipelines/1749658) este din **19 septembrie**, fără a valida master-ul actual. | **4 oct, 10:28 UTC:** [rmader spune că schimbarea îi pare corectă](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2951#note_3693994). Niciun răspuns nou. **12 oct, decizia lui Viorel:** nu-l rebazăm noi; dezvoltatorii îl pot rebaza singuri. |
| [Debian dkms !8](https://salsa.debian.org/debian/dkms/-/merge_requests/8) | **Deschis**, `mergeable`, head `03eded2e6673`; [CI 11/11 reușit](https://salsa.debian.org/vrilutza/dkms/-/pipelines/1187919), din **11 oct** | **12 oct:** comentariul nostru despre avertismentul lintian NMU (trailer-ul nostru nu e în Uploaders; intrarea rămâne UNRELEASED pentru cel care încarcă). Niciun răspuns al mentenantului (anbe) la **19 oct**. Tot pe 12 oct: mail la [#1076269](https://bugs.debian.org/1076269) și [#1035707](https://bugs.debian.org/1035707) — eticheta `fixed-upstream` e înșelătoare (issue-urile GitHub închise ca inactive); arhivele recitite pe 19 oct nu au răspunsuri ulterioare. |
| [facetimehd #361](https://github.com/patjak/facetimehd/issues/361) (al nostru, 17 oct) | **Deschis**, 0 comentarii (6 nov: master tot 0.7.0.1; patjak a anunțat pe #364 o versiune nouă curând) | Tag-ul 0.7.0.2 e pe `846f1c4`, care n-a intrat în master; 0.7.0.3, 0.7.2 și master au `PACKAGE_VERSION=0.7.0.1`. Sugestie: versiunea ridicată pe master înainte de tag. |
| facetimehd wiki (17 oct) | **Publicat** de Viorel în browser, verificat identic cu ciornele auditate | Home `78e1e28`, Installation `2415136` (o singură secțiune DKMS; mkdeb/mkdsc scoase), Get-Started `54c72e6`; răspunsuri pe [#336](https://github.com/patjak/facetimehd/issues/336#issuecomment-6232092711) și [#299](https://github.com/patjak/facetimehd/issues/299#issuecomment-6232169553). |
| [facetimehd #360](https://github.com/patjak/facetimehd/pull/360) (al nostru, 17 oct) | **Deschis**, 0 comentarii | ENUM_FRAMEINTERVALS listează 30/25/24/20/15/10/5 fps (S_PARM le acceptă din #343; completează #323); discret, din cauza Chromium V4L2 și libwebrtc; pe PipeWire fără reparațiile din 1.4.10 cere #359. |
| [facetimehd-firmware #16](https://github.com/patjak/facetimehd-firmware/pull/16) (al nostru, 17 oct) | **Deschis**, 0 comentarii | #11: `make FW_VER=1.43.0` și `--osx-10.11.5` spun când cpio (BusyBox) nu poate scoate driverul; `make` implicit (5.60.0) nu mai folosește cpio din 6411d90. |
| [facetimehd #358](https://github.com/patjak/facetimehd/issues/358) (IIxauII, 14 oct) | **Închis 3 nov** prin integrarea #359 (`41ef3588`). *Arhivă:* deschis, 0 comentarii | **Regresie atribuită lui #343 al nostru:** `818702f` face G_PARM să raporteze 256/7680 în loc de 1/30 (`25bbe7b`, #327); ceasul pluginului GStreamer din PipeWire < 1.4.10 calculează `GST_SECOND × 256` în `gint` → negativ → „num >= 0” → Snapshot îngheață după primul cadru (Debian 13 are 1.4.2). Verificat în cod (16 oct); reparația PipeWire e `68a57c58b` (Robert Mader, în 1.4.10). **[#359](https://github.com/patjak/facetimehd/pull/359)** (același autor) reduce fracția în G_PARM (`gcd`), 1/30 la aceeași rată. **16 oct, reprodus pe MacBook** (fără reîncărcarea modulului): clientul GStreamer 1.4.2 îngheață la primul cadru cu aserțiunea din raport, 6/6; aceeași stivă 1.4.2 cu fracția redusă la 1/30 (emularea #359 printr-un shim în daemon) merge 12/12; PipeWire 1.4.10 nu e afectat; pe 1.4.2 sunt două defecte declanșate de 256/7680 — ceasul (`68a57c58b`) și latența (`be1677f56`, găsit prin bisect; PipeWire #4957, aceeași fracție la camera Apple Silicon); #359 emulat nu schimbă nimic pe 1.6.9/master (12/12); #359 se compilează curat pe 7.2.9. **`818702f` (#343) a șters comentariul din `25bbe7b` care explica de ce G_PARM raporta 1/30.** Raport pentru auditor: [`pipewire-5363/rezultate/proba-358/RAPORT-358-359-pentru-auditor.md`](pipewire-5363/rezultate/proba-358/RAPORT-358-359-pentru-auditor.md). **Actualizare 19 oct:** răspunsul nostru este public pe #359 din 16 oct, iar autorul a răspuns pe 17 oct și a restaurat comentariul în `633c511a673d`; PR-ul rămâne deschis. |
| [facetimehd #356](https://github.com/patjak/facetimehd/pull/356) | **Deschis, Draft**, head `aa14a73` | Trimis **3 oct**; aruncă primele două cadre. Întrebarea despre aplicarea generică sau numai senzorului verificat rămâne în descriere. **0 comentarii, 0 review-uri**. Nu este inclus în `all-patches`. |
| [facetimehd-firmware #14](https://github.com/patjak/facetimehd-firmware/pull/14) | **✅ Integrat 6 nov 11:03 UTC** de patjak (`8464f0b6`). *Arhivă:* head `adebe6e`, **4 commit-uri** | Include corecțiile din fostul #15, sursa Boot Camp și curățarea extracției parțiale. **0 comentarii, 0 review-uri** la 19 oct. Descrierea a fost corectată pe 17 oct; codul este neschimbat. |
| [snd_hda_macbookpro #189](https://github.com/davidjo/snd_hda_macbookpro/pull/189) | **Deschis**, ultimă actualizare 4 iul | Preferă sursa kernelului instalată local. Un comentariu al nostru, **niciun review extern**. Închiderea issue-ului #187 nu înseamnă integrarea acestui PR. |

### Propuneri închise fără integrare separată

| Unde | Stare | Ce urmărim în locul lor |
|---|---|---|
| [PipeWire !2966](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2966) | **Închis** | Schimbarea este inclusă în !2965, integrat. Nu îl numărăm ca al paisprezecelea MR integrat. |
| [PipeWire !2980](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2980) | **Retras**, neintegrat | !2985 repară negocierea centrală; propunerea originală nu a fost acceptată separat. |
| [PipeWire !3046](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3046) | **Închis 13 oct de wtaymans**: „I think master should have a similar and more simple commit now that achieves the same thing.” | Dubla configurare a camerei (regresia din `52b23384e`) e reparată în master de **`f2ce6ab0a` + `c04bf4fd8`** (Wim, 13 oct; mesajul trimite la !3046): `ensure_state` merge în IDLE și când `pending_state >= IDLE`. Aceeași idee, o singură condiție. |
| [facetimehd-firmware #15](https://github.com/patjak/facetimehd-firmware/pull/15) | **Închis pe 26 sep**, neintegrat | Schimbările sunt în #14, **integrat 6 nov** (`8464f0b6`). |

### facetimehd — toate cele 20 de PR-uri ale noastre integrate

Integrarea de la **5 octombrie** a adăugat șapte PR-uri ale noastre: **#331, #342, #343, #344,
#345, #347 și #353**. #346, integrat în aceeași zi, este al lui `kurobeats`.

| PR | Schimbare | Integrat (UTC) | Commit de integrare |
|---|---|---|---|
| [#328](https://github.com/patjak/facetimehd/pull/328) | `break` lipsă și plafonul central de buffere | 2026-08-25 | `fad52fa07b4f` |
| [#329](https://github.com/patjak/facetimehd/pull/329) | aplicarea controalelor înainte de STREAMON | 2026-09-04 | `70d06fbbbdfb` |
| [#330](https://github.com/patjak/facetimehd/pull/330) | `y1` în comanda de crop | 2026-08-25 | `b7bddfe9bec9` |
| [#331](https://github.com/patjak/facetimehd/pull/331) | dimensiunile reale prin ENUM_FRAMESIZES | 2026-10-05 | `4678ceb71f3d` |
| [#332](https://github.com/patjak/facetimehd/pull/332) | recuperarea contextelor după eroarea firmware | 2026-09-04 | `5c342065848a` |
| [#333](https://github.com/patjak/facetimehd/pull/333) | refuzul USERPTR care pierdea offsetul; regresia este tratată în #355 | 2026-09-05 | `c5c7fac4e6da` |
| [#334](https://github.com/patjak/facetimehd/pull/334) | așteptarea AE de 200 ms | 2026-09-26 | `6ce9fb098917` |
| [#338](https://github.com/patjak/facetimehd/pull/338) | crop centrat cu aspectul ieșirii | 2026-09-26 | `92a9fd94b3dc` |
| [#340](https://github.com/patjak/facetimehd/pull/340) | PLL și propagarea erorilor de inițializare | 2026-09-25 | `be1a39645596` |
| [#342](https://github.com/patjak/facetimehd/pull/342) | dispozitivul și limitele alocărilor CREATE_BUFS | 2026-10-05 | `92a98a02ddd0` |
| [#343](https://github.com/patjak/facetimehd/pull/343) | rate ISP limitate și parametri raportați corect | 2026-10-05 | `39cf2371a190` |
| [#344](https://github.com/patjak/facetimehd/pull/344) | AE poate reduce rata în lumină slabă | 2026-10-05 | `6ace088cb13b` |
| [#345](https://github.com/patjak/facetimehd/pull/345) | plafonul de captură 4 → 8 | 2026-10-05 | `69e5b6049f5d` |
| [#347](https://github.com/patjak/facetimehd/pull/347) | dreptunghiul senzorului prin G_SELECTION | 2026-10-05 | `92aeae7a1883` |
| [#348](https://github.com/patjak/facetimehd/pull/348) | calibrarea senzorului 0x248 | 2026-09-26 | `9a98db0bf341` |
| [#350](https://github.com/patjak/facetimehd/pull/350) | mesaje despre calibrarea lipsă sau încărcată | 2026-09-29 | `1f52306c6c95` |
| [#351](https://github.com/patjak/facetimehd/pull/351) | alegerea calibrării Air prin numele produsului | 2026-09-26 | `0648e06d004d` |
| [#352](https://github.com/patjak/facetimehd/pull/352) | refuzul ferestrelor crop neacceptate | 2026-09-26 | `72a3f4befd66` |
| [#353](https://github.com/patjak/facetimehd/pull/353) | curățarea după start_streaming eșuat | 2026-10-05 | `c9b063a3c04e` |
| [#354](https://github.com/patjak/facetimehd/pull/354) | declararea fișierelor de calibrare pentru initramfs | 2026-09-29 | `e370ec3f734b` |

**Comentarii noi care merită păstrate:**

- **#331, 5 oct:** [patjak integrează, dar avertizează despre posibile probleme cu Skype](https://github.com/patjak/facetimehd/pull/331#issuecomment-5994202481). Spune că, în cel mai rău caz, ar trebui revenit asupra schimbării. Este o rezervă explicită de compatibilitate; investigația din 17–19 oct a demonstrat ulterior incompatibilitatea consumatorilor cu intervalele, fără să identifice o încălcare a API-ului V4L2.
- **#347, 5 oct:** [patjak confirmă integrarea lui #347 și #331](https://github.com/patjak/facetimehd/pull/347#issuecomment-5994384048) și cere ca schimbările dependente să fie grupate în același PR la contribuțiile viitoare.
- Întrebarea veche despre alinierea crop-ului din #338 rămâne în istoric; **PR-ul este integrat** din 26 sep. Integrarea nu dovedește singură restricția hardware discutată.

### PipeWire — toate cele 15 MR-uri integrate

| MR | Schimbare | Integrat (UTC) | Commit |
|---|---|---|---|
| [!2933](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2933) | module-client-node: check the READ flag when enumerating params | 2026-07-30 | `c81badc1bc9d` |
| [!2934](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2934) | spa: v4l2: do not walk past the buffers the caller provided | 2026-08-14 | `7a8e493844cd` |
| [!2935](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2935) | gstpipewiresrc: copy the last free buffer instead of stalling the stream | 2026-09-07 | `bf3951eb0daa` |
| [!2941](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2941) | gstpipewiresrc: do not recycle a pool buffer with the loop lock held | 2026-08-06 | `30ff8da17412` |
| [!2950](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2950) | spa: v4l2: offer the frame size a source natively produces | 2026-09-09 | `3b1857f34c16` |
| [!2954](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2954) | spa: v4l2: do not fail the whole Props enumeration on one control | 2026-08-24 | `6734d69c887d` |
| [!2963](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2963) | spa: v4l2: keep reading the other controls when one cannot be read | 2026-09-07 | `919de4c52e83` |
| [!2964](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2964) | spa: v4l2: report the step of a stepwise frame size, not the maximum | 2026-08-24 | `cefb4e926e2e` |
| [!2965](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2965) | gst: two defects in the conversion from a SPA choice to GstCaps | 2026-08-24 | `acea30afaaa0` |
| [!2985](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2985) | link: let the consumer's buffer count decide on capture links | 2026-09-07 | `cebbb24d63a9` |
| [!2986](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2986) | spa: v4l2: keep the media type of the filter when it does not name a format | 2026-09-09 | `ae7cb67308a7` |
| [!2998](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2998) | spa: v4l2: enumerate the formats and filter the result | 2026-09-16 | `a7eb57adbb60` |
| [!3013](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3013) | spa: v4l2: skip a dequeued buffer that was never queued | 2026-09-22 | `682932a6fbd7` |
| [!3044](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3044) | impl-port: fall back to node when param cache cannot satisfy query (+ impl-link: invalidate EnumFormat cache once per negotiation); Fixes #5517 | 2026-10-13 | `a08117400`, `628e9fc31` |
| [!3045](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3045) | impl-port: fix pw_impl_port_for_each_param doc comment | 2026-10-13 | `292adb980` |

**!3044 după integrare (13 oct, Wim):** `db6b33ebb` (callback NULL în locul lui `ignore_param`) și `f386ad2c8` „impl-port:
remove the direct path” — `Format` nu se mai citește direct de la nod, ci e invalidat la începutul fiecărei negocieri, ca
`EnumFormat`; dacă reumplerea cache-ului nu reușește, funcția întoarce `-EIO` în loc să întrebe nodul. Retestarea pe master
`6c3d3be2c` (regresiile 1a/1b/2/3a/3b, #5517) e în [`pipewire-5363/rezultate/p3-p4-12oct/`](pipewire-5363/rezultate/p3-p4-12oct/)
(§3e MacBook, §3f Lenovo, 16 oct: nicio regresie revenită, 0 `-EIO`, 0 1b în 11 rulări — indiciu puternic, nu dovadă).
**#5517 închis de Wim** odată cu integrarea; **#5523 (captura KWin) închis de raportor pe 13 oct**: „Thanks Wim that's
working OK now”, după ce Wim i-a cerut să încerce master-ul cu !3044.

!2965 cuprinde două commit-uri, inclusiv schimbarea din !2966; rămâne un singur MR integrat.
!2980 este închis după discuția despre numărul conservator de buffere, nu integrat separat.

**Ramura stabilă, reverificată pe 8 oct:** dintre aceste contribuții, numai **!2950, !2963 și
!2986** apar în `1.6`, ca `bcf371452`, `458b8b183` și `e78eb993c`, incluse în 1.6.9.
Verificare pe vârfurile `master=b37700cb2` și `1.6=682b97101`. Celelalte MR-uri integrate sunt în
master; această verificare nu stabilește ce cod livrează acum pachetele instalate local.

### Linux x86/KMSAN — trimiterea și vizibilitatea publică sunt confirmate

Seria **[PATCH 0/2] x86/kmsan: Fix two bugs in the metadata lookup** a fost trimisă de Viorel
pe **6 octombrie 2026, aproximativ 18:10 UTC / 21:10 ora României**, prin `b4 send` și relay-ul
kernel.org. Cele trei mesaje sunt vizibile independent în **arhiva LKML** și în **kasan-dev**:

| Mesaj | Dovadă publică | Stare la 8 oct |
|---|---|---|
| 0/2 — scrisoarea seriei | [LKML](https://lkml.iu.edu/2610.0/11058.html), [kasan-dev](https://groups.google.com/g/kasan-dev/c/EXY5jVxg0ZY), [lore](https://lore.kernel.org/all/20261006-kmsan-serie-v1-0-07fa860ef3de@gmail.com/T/) | Publică; firul kasan-dev are cele trei mesaje ale seriei, fără răspuns extern. |
| 1/2 — `Fix CPU entry area metadata lookup` | [LKML, patch-ul complet](https://lkml.iu.edu/2610.0/11057.html), [lore](https://lore.kernel.org/all/20261006-kmsan-serie-v1-1-07fa860ef3de@gmail.com/) | Trimis și public; fără `Reviewed-by`, `Acked-by` sau anunț de integrare în firele verificate. |
| 2/2 — `Don't call instrumented code from kmsan_virt_addr_valid()` | [LKML, patch-ul complet](https://lkml.iu.edu/2610.0/11059.html), [lore](https://lore.kernel.org/all/20261006-kmsan-serie-v1-2-07fa860ef3de@gmail.com/) | Trimis și public; aceeași stare. Include `Link:` către raportul din 2024. |

**„Viorel Cernateanu via B4 Relay” este expeditorul prin relay, nu un alt autor.** Serviciul poate
rescrie antetul `From:` pentru livrare/DMARC; în corpul patch-urilor rămân `From: Viorel Cernateanu`
și semnătura umană existentă. [Documentația b4](https://b4.docs.kernel.org/en/latest/contributor/send.html)
explică rescrierea. O probă `--reflect` ajunge numai la autor și nu este publicată; pentru această
serie, mesajele complete de pe **două arhive publice** confirmă că a fost o trimitere reală.

**19 oct:** arhiva completă de pe lore are tot doar cele trei mesaje ale seriei (fiecare listat de două ori,
cu expeditorul original și cu cel rescris de relay — aceleași Message-ID), **niciun răspuns** după 13 zile.

**Mainline, reverificat pe 19 oct:** istoricul fișierului `arch/x86/include/asm/kmsan.h` nu are
integrarea seriei; ultima schimbare a fișierului rămâne `f6564fce` din 26 ianuarie 2024.
Pentru `tip/master`, `tip/x86/mm`, `mm-new` și `linux-next`, ultima verificare rămâne cea din **16 oct**:
calculul vechi al CPU-ului și apelul vechi la `pfn_valid()` erau încă prezente. Publicarea nu este
accept upstream. Așteptăm review; ramura locală trecută automat de b4 la v2 nu înseamnă că o
versiune v2 a fost trimisă.

Vârfurile verificate **pe 16 oct**, păstrate ca istoric: `mainline=47324d3a5b3a`, `tip/master=48437a9ff10d`,
`tip/x86/mm=d92b5ac5aeba`, `mm-new=a92f009ac1c2`, `linux-next=aac26bee2287`.
Arhiva locală a trimiterii: `pipewire-5363/fthd-masuratori/rezultate/kernel-729-lenovo-4oct/defect2/TRIMIS.md`.
Defectul kmemleak/sheaves și candidații nouveau/i915/KHO **nu au patch trimis de noi**; nu intră
în numărătoarea contribuțiilor upstream.

### Fire conexe și contribuții ale altor autori

| Unde | Stare verificată la 19 oct | Ce s-a întâmplat |
|---|---|---|
| [facetimehd #355](https://github.com/patjak/facetimehd/pull/355), pschatzmann | **Integrat 14 oct de patjak** (+63 −36) | „Support buffers that start inside a page (fixes PipeWire), don't hang on stop”. Tratează regresia din #333 al nostru (vezi tabelul de mai sus). |
| facetimehd [#357](https://github.com/patjak/facetimehd/pull/357) (jerrinot), [#359](https://github.com/patjak/facetimehd/pull/359) (IIxauII) | **6 nov:** #357 deschis (retestul nostru 1 nov „looks good”; patjak cere autorului istoric curat, 3 nov); **#359 integrat 3 nov**. *Arhivă (19 oct):* deschise, heads `e99eaf7f27f6` / `633c511a673d` | #357: două commit-uri noi pe 19 oct după review-ul nostru; de reverificat. #359: autorul a preluat pe 17 oct comentariul propus. Detalii și pași rămași la începutul secțiunii 0.1. Nu sunt PR-urile noastre. |
| PipeWire [#5522](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/5522) (Radwolf83) | **Închis 13 oct de wtaymans** | EIO la `VIDIOC_G_CTRL` pe un control simplu blocha enumerarea `Props`. Era deja reparat de !2963 al nostru (`919de4c52`, master) și de backport-ul `458b8b183` din **1.6.9**; Viorel a răspuns pe 13 oct. Probat cu interceptare EIO pe Lenovo: ramura 1.4 reproduce, 1.6/master nu (`pipewire-5363/rezultate/p3-p4-12oct/proba-5522/CONCLUZIE.md`). |
| PipeWire [#5519](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/5519) (moj) | **Închis 26 oct**: Wim a reparat pe master, moj a confirmat. *Arhivă:* deschis, fără comentarii | Regresie confirmată de noi (ramurile 1.4/1.6 trec, master pică), de la `823dcd884` după raportor. Nu e a noastră; un comentariu cu datele ar fi opțional. |
| [Debian user-setup !1](https://salsa.debian.org/installer-team/user-setup/-/merge_requests/1) (fsateler) | **Deschis** | 11 oct: comentariul nostru cu cazul „Dummy Output” (grupul `audio` + linger). Fără răspuns. |
| [MacBookPro14.1 #3](https://github.com/vrilutza/MacBookPro14.1/pull/3) (Weirdlogic) | **Deschis** | 6 oct: comentariul nostru (problema reală e în `install.cirrus.driver.sh` pe kernelurile OEM); autorul n-a răspuns. |
| [facetimehd #346](https://github.com/patjak/facetimehd/pull/346), kurobeats | **Integrat 5 oct** | Nu este numărat printre cele 20 de PR-uri ale noastre. |
| [v4l2loopback #659](https://github.com/v4l2loopback/v4l2loopback/pull/659) | **Deschis, Draft** | Ultimul răspuns extern rămâne cel din **20 sep**: autorul lucrează la concurență și cazuri-limită, are timp puțin; nu ne cere o schimbare. |
| [Snapshot !464](https://gitlab.gnome.org/GNOME/snapshot/-/merge_requests/464) | **Închis 4 oct**, neintegrat | `rmader` îl închide deoarece ocolea o problemă reparată prin **PipeWire !2985**. Nu este MR-ul nostru. |
| [snd_hda_macbookpro #187](https://github.com/davidjo/snd_hda_macbookpro/issues/187) | **Închis de noi pe 6 oct** | PR-ul #189 rămâne deschis; nu consemnăm fixul lui ca acceptat. |
| [facetimehd #349](https://github.com/patjak/facetimehd/issues/349) | **Închis 4 oct** | Raportorul confirmă încărcarea `1771_01XX.dat` pe kernelurile ZEN și LTS și cere închiderea. |
| [PipeWire #5481](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/5481) | **Deschis**, fără comentarii | Întrebarea Range×Range rămâne o discuție de politică, fără patch trimis. |
| [PipeWire #5363](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/5363), [#5431](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/5431), [#4842](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/4842) | **Închise** | Stările rămân cele obținute prin reparațiile deja integrate. |
| [WirePlumber #972](https://gitlab.freedesktop.org/pipewire/wireplumber/-/work_items/972), [#986](https://gitlab.freedesktop.org/pipewire/wireplumber/-/work_items/986) și [Snapshot #367](https://gitlab.gnome.org/GNOME/snapshot/-/work_items/367) | **Închise** | #986 a fost mutat în PipeWire #5431. Nu sunt PR-uri suplimentare ale noastre. |
| PipeWire [#4797](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/4797), [#2489](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/2489), [#4174](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/4174), [#4863](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/4863) | **6 nov:** #4174 și #4863 **închise de wtaymans** cu `e5d3471d` (refcount în tee, mod opțional); #4797 și #2489 deschise, fără noutăți din aug | Sunt rapoarte ale altora, la care am adăugat probe sau context; nu le declarăm rezolvate doar pentru că un patch înrudit a fost integrat. |

**Forkurile, citite prin API pe 19 oct:** `vrilutza/facetimehd` are `master=6dc8cd85e879`
(identic cu upstream) și `all-patches=0ed8a3fd1f65`; ramurile #356 și #360 sunt la
`aa14a73eff0a` și `ef167b8fb439`. `vrilutza/facetimehd-firmware` are
`master=60ee21228d9c` (identic cu upstream), `all-patches=087a67746919`, #14 la
`adebe6ee1cb0` și #16 la `63eb6e052699`. **PipeWire master este `c5d2671e944a`** la această citire;
nu am rebazat ramurile locale și nu am retestat patch-urile pe acest vârf în acest tur.
Starea GitHub a forkului și starea driverului instalat sunt lucruri separate; această actualizare
nu schimbă modulele instalate.

<details>
<summary>Istoric — tabloul anterior, cu consemnări din august–29 septembrie 2026</summary>

> Copie păstrată pentru probele și discuțiile consemnate atunci. Conține stări intermediare și
> afirmații ulterior corectate; nu este tabloul curent. Stările din 19 octombrie de mai sus au
> precedență asupra acestui text, inclusiv pentru #355, #356, !2951 și numărul PR-urilor integrate.

Toate raportate de aici. Ține-le într-un singur loc: patru s-au și rezolvat, iar despre restul e ușor
să uiți că există. Stare verificată prin API pe **18 septembrie 2026**.

> ### ⚠️ Stare reală la **29 septembrie 2026** (verificată prin API) — are precedență asupra rândurilor de mai jos
>
> **facetimehd: 13 integrate, 7 deschise ale noastre.** Master e `1f52306`.
>
> Integrate între timp, deci rândurile lor de mai jos sunt depășite: **#334, #338, #340, #348,
> #350, #351, #352, #354**.
>
> Deschise: **#331, #342, #343, #344, #345, #347, #353**. (#346 e al lui `kurobeats`, nu al
> nostru.)
>
> Noi, trimise după 18 sep:
> - **#352** — refuză ferestrele de crop pe care interfața senzorului nu le acceptă. Integrat 26 sep.
> - **#353** — curăță după un `start_streaming()` eșuat. Deschis. **Nu repară blocajul camerei**:
>   vb2 recuperează singur tampoanele; blocajul real e ISP-ul care se oprește tăcut la o fereastră
>   invalidă acceptată de firmware, și se reface cu unbind/bind pe PCI.
> - **#354** — declară cele 11 set file-uri cu `MODULE_FIRMWARE()`, ca generatoarele de initramfs
>   să le copieze. Din issue-ul #349. Trimis 03:55, **integrat 05:00** în aceeași zi.
>
> Descrieri corectate pe GitHub pe 29 sep, prin **editare**, nu prin comentarii noi:
> - **#334** — conținea două afirmații false despre luminozitatea primului cadru, amândouă din
>   aceeași metrică viciată. Vezi punctul 1 din secțiunea 3 de mai jos.
> - **#350** — completată cu ce a costat #349, și `@patjak` tăguit la 06:53.
>   **Integrat la 07:14**, adică 21 de minute mai târziu, după ce stătuse deschis din 24 sep.
>   Nu e dovadă că GitHub notifică pentru un `@mention` adăugat prin editare, dar e singura
>   intervenție dintre deschidere și integrare.
>
> Pe #349 prima mea explicație a fost greșită (am spus că-i lipsește pachetul `facetimehd-data`);
> corectată public cu cauza reală — modulul se încarcă din initramfs, înainte de montarea rootfs-ului.

⚠️ **Trei dintre patch-urile acceptate au ajuns în ramura stabilă, restul sunt doar în master.**
Verificat cu `git merge-base --is-ancestor` pe ramura `1.6`: !2950 (`bcf371452`), !2963
(`458b8b183`) și !2986 (`e78eb993c`) sunt acolo și vin cu **1.6.9**; celelalte nouă rămân în
master (reverificat pe 18 sep după titlurile comiturilor, pe capul `1.6` `8fa27cab` din 17 sep; !2998 e doar în master). Debian forky livrează încă `1.6.8-1`, deci pe mașina asta niciuna nu e încă activă prin
pachete. De reținut înainte de a-i spune cuiva că „are deja" vreuna dintre reparații.

| Unde | Ce | Stare |
|---|---|---|
| [wireplumber #972](https://gitlab.freedesktop.org/pipewire/wireplumber/-/work_items/972) | hook-urile de linking crăpau pentru stream-uri fără `media.type` | ✅ **rezolvat upstream** (MR 861, în master) — [secțiunea 7.4](#74-wireplumber-972--rezolvat-upstream-confirmat-19-iul) |
| [pipewire !2933](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2933) | `module-client-node` ignora flag-ul `READ` la enumerarea parametrilor | ✅ **acceptat** `c81badc1b` (30 iul), în ziua trimiterii |
| [pipewire !2941](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2941) | reciclare de buffer sub încuietoarea buclei + scurgere `buf_to_release` | ✅ **acceptat** `30ff8da17`, fast-forward |
| [pipewire !2934](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2934) | gardă de depășire în `spa_v4l2_use_buffers()` | ✅ **acceptat** `7a8e49384` (14 aug), recenzat de `pobrn` |
| [pipewire !2954](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2954) | enumerarea `SPA_PARAM_Props` cădea din cauza unui singur control | ✅ **acceptat** `6734d69c8` (24 aug), 👍 `rmader`, aprobat de `pobrn` |
| [pipewire !2964](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2964) | pasul unui interval de dimensiuni raportat ca maxim | ✅ **acceptat** `cefb4e926` (24 aug), fast-forward |
| [pipewire !2965](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2965) | două defecte la conversia `SPA_CHOICE` → `GstCaps` | ✅ **acceptat** `acea30afa` + `c4309f0eb` (24 aug). A înghițit !2966, închis ca dublură |
| [pipewire !2935](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2935) | copiere când pool-ul se golește | ✅ **acceptat** `bf3951eb0` (7 sep, `wtaymans`), după 38 de zile în review. **A închis issue-ul #5363** |
| [pipewire !2963](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2963) | un control necitibil oprea actualizarea celorlalte | ✅ **acceptat** `919de4c52` (7 sep) și **cules în ramura 1.6** ca `458b8b183` |
| [pipewire !2950](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2950) | o sursă cu interval era deschisă la cea mai mică dimensiune | ✅ **acceptat** `3b1857f34` (9 sep) și **cules în 1.6** ca `bcf371452`. `wtaymans` a cerut o corecție reală (rezerva la eșecul `G_SELECTION` devenise maximul); corectată și măsurată în ambele sensuri |
| [pipewire !2985](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2985) | `PW_BUFFERS_FLAG_IN_PRIORITY` făcea de un an inversul a ce spune propriul lui mesaj de commit | ✅ **acceptat** `cebbb24d6` (7 sep), la 2h28m după trimitere. A ieșit din sugestia lui `pobrn` de pe !2980 |
| [pipewire !2986](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2986) | filtrul cerea `raw`, pluginul v4l2 răspundea `mjpg` | ✅ **acceptat** `ae7cb6730` (9 sep) și **cules în 1.6** ca `e78eb993c` |
| [pipewire !2980](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2980) | numărul de tampoane oferit de sursa v4l2 | ⛔ **închis de noi** (7 sep): !2985 a rezolvat central partea care conta, iar `wtaymans` și `pobrn` au spus amândoi că un client fără preferință trebuie să primească ceva conservator. Cifrele de memorie din descriere susțineau poziția lor |
| [pipewire !2951](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2951) | `pipewiresrc` repornea fluxul la renegocieri care nu cereau nimic | 🔵 deschis din 15 aug, **zero comentarii din afară**, neatins din 12 sep. Remăsurat pe 12 sep pe GStreamer 1.28.4: 240 de cadre cu 4 pauze de ~1,25 s, față de 387 fără nicio pauză. Pe 16 sep, în Snapshot pe master cu !2998, pauzele de ~0,55 s au venit exact din renegocierile pe care le repară !2951. **19 sep: A/B în Snapshot făcut**: cu o cameră cu formate discrete, nicio diferență; cu una care anunță un interval, 7 reporniri → 0, +95 de cadre, fără saltul de luminozitate din înregistrări. Apoi rebase pe `decc0d2ef` (commit neschimbat, CI 62/62) și **comentariu cu măsurătoarea** (primul de pe MR); „degetul în sus” al lui `rmader` e din 17 sep. **20 sep, verificat prin API:** niciun răspuns nou — o singură notă (a noastră), `mergeable`, CI verde |
| [pipewire !2998](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2998) | enumerarea v4l2 rescrisă: `enumerate all + spa_pod_filter()`, **+23/−287** | ✅ **acceptat** `a7eb57adb` (16 sep, 08:34 UTC), doar în master. **A închis issue-ul #4842**, cerut de `pobrn` în 2025 și de `wtaymans` pe 8 sep |
| [pipewire !3013](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/3013) | `mmap_read()` folosea fără verificare indexul de la `VIDIOC_DQBUF`; un driver neconform (v4l2loopback) dărâma daemonul | ✅ **acceptat** `682932a6f` (22 sep, 08:21 UTC), în master, **nu** și în `1.6`. `wtaymans` l-a rebazat el însuși peste șase commit-uri de master și l-a integrat. Înainte, **două review-uri de la `pobrn`**, amândouă cu răspuns în firul lor: (1) comentariul din cod să spună că e un ocol pentru un driver neconform; (2) „de ce repunem tamponul în coadă?” — A/B măsurat pe v4l2loopback 0.15.4, diferență **0,7%** (1,612 s față de 1,624 s pentru 30 de cadre), deci logica a rămas, iar comentariul și mesajul explică acum și de ce. Motivul, din surse: 0.15.4 nu consultă coada cititorului, PR-ul lor #659 o consultă (și atunci ramura nu se mai execută), iar `videobuf2` impune regula pentru orice driver din kernel — `v4l2loopback` nu folosește `vb2` deloc |
| [v4l2loopback #659](https://github.com/v4l2loopback/v4l2loopback/pull/659) | PR-ul lor: DQBUF conform V4L2 | 💬 comentariul nostru din 19 sep: head-ul lor testat; căderea PipeWire dispare cu el. **20 sep:** fără răspuns — 3 comentarii, ultimul al nostru |
| [pipewire #5481](https://gitlab.freedesktop.org/pipewire/pipewire/-/work_items/5481) | Range×Range: consumatorul cere 16, dispozitivul dă 8, rezultatul cade la 4 în loc de 8 | 🔵 **deschis 19 sep**, întrebare de politică, cu reproducere în C; fără patch. **20 sep:** zero comentarii, fără etichetă, fără responsabil |
| [facetimehd #348](https://github.com/patjak/facetimehd/pull/348) | senzorul `0x248` n-avea caz în `fthd_isp_cmd_set_loadfile()`, deci camera mergea fără calibrare | 🔵 **deschis 20 sep**, `MERGEABLE`, un commit, +10 rânduri. Commit-ul exact a fost încărcat pe hardware în aceeași zi (firmware-ul acceptă fișierul, `size 18652`); efectul pe imagine e măsurat pe 19 sep (tentă −46%, dungaj −10%). Calea 1575 rămâne netestată. Pe wiki, secțiunea cu pachetul Boot Camp 041-89042 (11 fișiere) a fost publicată tot atunci, commit `050e214` |
| [facetimehd #350](https://github.com/patjak/facetimehd/pull/350) | driverul tăcea complet când lipsea fișierul de calibrare: camera merge, culorile sunt greșite, utilizatorul nu află nici că lipsește ceva, nici cum se cheamă | 🔵 **deschis 24 sep**, `MERGEABLE`, un commit `b316e7d`, +8/−2. Cele două căi care renunță devin `dev_info`, iar succesul numește fișierul **după** ce ISP-ul l-a acceptat. Probat pe hardware în trei build-uri separate; `checkpatch --strict` curat |
| [facetimehd #351](https://github.com/patjak/facetimehd/pull/351) | alegerea set file-ului pentru Air compară `DMI_BOARD_NAME`, care pe firmware Apple ține identificatorul de placă — deci nu se potrivește niciodată | 🔵 **deschis 24 sep**, `MERGEABLE`, un commit `4506ac6`, +5/−5. **Calea corectată e NETESTATĂ** (n-avem Air), scris explicit în descriere. Raportorul din #349 are MacBookAir6,2 și a fost rugat să testeze |
| [facetimehd-firmware #14](https://github.com/patjak/facetimehd-firmware/pull/14) | uneltea extrăgea set file-urile doar din `AppleCameraAssistant`; driverul Boot Camp 041-89042 le are pe toate unsprezece | 🔵 **deschis 24 sep**, `MERGEABLE`, două commit-uri `7edfb6d`+`530858f`. Cele 11 sha256 din a doua sursă ies identice cu tabelul lor, deci sursele se validează reciproc. Al doilea commit șterge fișierele pe jumătate extrase la un hash greșit |
| [facetimehd-firmware #15](https://github.com/patjak/facetimehd-firmware/pull/15) | mesajul de nepotrivire tipărea `${firm_hash}` în loc de `fw_hash`, deci **fără hash**; plus un „then" rămas ca argument | 🔵 **deschis 24 sep**, `MERGEABLE`, două commit-uri `026ac9b`+`1814328`. Ieșirile comparate octet cu octet cu versiunea dinainte. Se ciocnește cu #14 în două locuri mici |
| [facetimehd](https://github.com/patjak/facetimehd/pulls) — **acceptate** | #328 (două curățenii), #329 (controalele la STREAMON), #330 (`y1` în comanda de crop), #332 (contextele de tampoane la timeout de firmware), #333 (scrierea în fața tamponului nealiniat) | ✅ **cinci în master**, ultimele două pe 4-5 sep. `patjak` le ia în valuri și nu lasă comentarii |
| [facetimehd #340](https://github.com/patjak/facetimehd/pull/340) | bucla de așteptare a PLL-ului S2 și propagarea erorii de inițializare | ✅ **INTEGRAT 25 sep, 04:59:16** (`be1a39645`, „Merge pull request #340 from vrilutza/pll-lock-check") — **al șaselea patch al nostru intrat**; verificat prin API pe 25 sep. Istoricul: 🟠 **`patjak` a răspuns pe 24 sep, 08:34** — primul semn de la el din 4 sep. Cere o verificare pe hardware: *„Can you verify that S2_PLL_CMU_STATUS_LOCKED bit goes from 0 to 1 and not 1 to 0 on real hardware?"* Numele registrului sunt presupunerile lui inițiale. **Întrebarea lovește exact primul commit** (`1e99880`), cel care inversează condiția. **MĂSURAT în aceeași zi, 16:20–16:40: bitul face 0 → 1 la 21–32 µs după resetul PLL, de 5 ori din 5, niciodată invers.** A/B alternat, 10 încărcări: master 4/5 „Failed to lock" (bitul era deja pus, bucla lui așteaptă să cadă), #340 **5/5 „locked after 10 us"**. Camera pornește în ambele cazuri. Control: alte două registre citite înainte de reset dau valori distincte și plauzibile, deci `0xc902c902` nu e gunoi de magistrală. **Bancul auditat și refăcut** (rezoluția era 25 µs, nu 10; `t0` era luat după un printk): v2 măsoară din chiar scrierea care pornește PLL-ul, cu 1 µs pe citire. **Runda 2, 15 încărcări: bit 14 urcă la 6–7 µs, bit 15 urcă 0 → 1 la 16–18 µs, zero tranziții inverse.** A/B repetat, total 13 perechi: master 11 eșecuri, #340 13 din 13; camera a pornit în toate 26. ✅ **RĂSPUNS TRIMIS** în firul lui de review, `pull/340#discussion_r4094456463`. Dovezi: `rezultate/pll-polaritate-24sep/`, JURNAL §41–43 |
| **facetimehd — `fthd_start_streaming`** (necreat) | driverul nu returnează tampoanele la un `start_streaming()` eșuat; plus acolade lipsă care suprascriu starea unui tampon deja returnat cu eroare | 🟢 **candidat de PR nou, 25 sep** — găsit de kernel, nu de mine: `WARNING videobuf2-core.c:1797 at vb2_start_streaming`, `RAX = -110`. Comentariul kernelului de la acea linie spune direct că driverul nu curăță după eșec. vb2 predă **toate** tampoanele prin `__enqueue_in_driver()` înainte de apel; contractul cere întoarcerea lor cu `vb2_buffer_done(vb, VB2_BUF_STATE_QUEUED)`. **Efect măsurat:** după un eșec, coada rămâne ruptă — 5 controale la rând, 0 octeți, inclusiv după reconfigurare pe altă rezoluție; se reface doar la reîncărcarea modulului. Al doilea bug, aceeași funcție: `ctx->state = BUF_HW_QUEUED;` e **în afara** lui `if`, deși indentat să pară înăuntru. **Ambele în upstream `be1a39645`**, verificat prin API, neatinse de seria noastră. Dovezi: `rezultate/crop-parit-v2/`. **TRIMIS 25 sep ca [#352](https://github.com/patjak/facetimehd/pull/352)** (limitele de crop, două verificări) **și [#353](https://github.com/patjak/facetimehd/pull/353)** (contractul vb2). |
| [facetimehd #338](https://github.com/patjak/facetimehd/pull/338) | decupare centrată; `patjak` întreabă de ce e aliniat crop-ul la 2 | 🟠 **întrebare fără răspuns, din 25 sep 05:00**, la `fthd_isp.c:1171`: *„Is `(& ~1u)` a hardware restriction? I don't think I've seen anywhere that the crop needs to be aligned by 2."* Mesajul nostru de commit afirmă „keep the window and offsets even" **fără justificare** — asta e ce trebuie reparat. **Răspunsul iese din aritmetică, fără hardware** (JURNAL §59): upstream trimitea formatul negociat, mereu par, deci valori impare erau **imposibile**; #338 introduce împărțiri și produce `x` impar **și** `cw` impar la **1025 din 7749** (13,2 %) dintre dimensiunile de ieșire legale — printre care **640x480, 320x240, 800x600, 1024x768**, toate dând exact `x=157, cw=981`, fix valorile care au picat cu `SIF errors`; cu mască: 0 din 7749. Deci masca **nu e decorativă**. **Nedovedit** rămâne că restricția e paritatea ca atare: regula „`x` impar ȘI `cw` impar" are n=3 și a fost găsită după ce am văzut datele. **Patch-ul NU e infirmat** — rulează zilnic aici, conformitate 57/57. *(Corectură: prima mea analiză spunea că experimentul e neconcludent fiindcă ISP-ul rămâne blocat între încărcări și matricea se contrazice — **ambele false**; scriptul reîncărca modulul între brațe, 31 de ori, iar o singură regulă explică 18 din 18 rânduri. Reală era doar depășirea de întreg pe brațul `ch`.)* Experimentul pe hardware e **oprit**: a patra oprire spontană, a doua din două încercări la acest test (§59). **De decis: ce îi răspundem.** |
| [facetimehd](https://github.com/patjak/facetimehd/pulls) — **deschise** | #331 (enumerare reală), #334 (AE în 200 ms), #338 (decupare centrată, **cu o întrebare fără răspuns** — rând separat mai sus), #342 (`CREATE_BUFS`), #343 (unitățile ratei + implicitul și `G_PARM`), #344 (AE coboară rata), #345 (plafonul de tampoane), #347 (`VIDIOC_G_SELECTION`) | 🔵 **opt deschise** (plus #348, #350 și #351 — rânduri separate mai sus, deci **unsprezece** în total; #340 a ieșit din listă, integrat pe 25 sep), **testate fiecare separat pe hardware pe 19 sep**: toate conform descrierilor, față de master; toate **revizuite și republicate pe 17 sep** (14 commit-uri în 9 teme, `mergeable`/`clean`); pe seria completă `v4l2-compliance` **57/57** fără avertismente (16 sep). **Cinci cu corecții noi de cod:** #340 (eroarea DDR propagată până la inițializarea principală), #342 (limitele de locuri și de memorie la `CREATE_BUFS`), #343 (fără pierdere de precizie prin ms, conversii protejate, schimbarea refuzată în timpul capturii), #344 (starea se schimbă doar după ce firmware-ul acceptă comanda; ramura conține întregul #343), #345 (indexul de debug reparat înainte de plafonul 8). **Patru cu cod neschimbat**, doar explicații și istoric mai clare: #347, #331, #334, #338. Niciun răspuns de la `patjak` până pe 18 sep (ultima lui activitate: 4 sep). Vezi [3.3p](#33p--1618-septembrie--seria-revizuită-și-republicată-bancurile-auditate-ciornele-pipewire-ținute-local) |
| [facetimehd #346](https://github.com/patjak/facetimehd/pull/346) (kurobeats) | scoate YVYU, a cărui ieșire e coruptă | 🟡 al altcuiva, deschis 10 sep. Am confirmat simptomul și am **măsurat cauza**: datele sunt bune, dar deplasate cu exact un octet — verificat la trei rezoluții |
| [linux-media, seria lui Jack Flusche](https://patchwork.linuxtv.org/project/linux-media/list/?series=29296) | driverul trimis în kernelul upstream, import textual din `patjak/facetimehd` | 🟡 trimisă 13 aug, retrimisă 20 aug, stare `new`, **zero comentarii** de atunci. Codul importat e de dinainte de 20 aug, deci **fără** cele cinci reparații ale noastre acceptate ulterior |
| [GNOME Snapshot #367](https://gitlab.gnome.org/GNOME/snapshot/-/work_items/367) | vizorul îngheață pe primul cadru: pipeline-ul ține tot bazinul de 4 tampoane | ⛔ **închis de noi** pe 8 sep, cu nota *„Closing this issue as the bug was fixed"* — a doua zi după ce !2935 a intrat în PipeWire (7 sep, 11:19). Analiza noastră de pe 10 aug, tot aici, arătase că **reparația nu e în Snapshot**: simptomul apare acolo, dar cauza e că `pipewiresrc` dă aval memorie partajată cu un tampon pe care îl reciclează producătorul (`pipewire#5363`). Depus 11 iul |
| [GNOME Snapshot !464](https://gitlab.gnome.org/GNOME/snapshot/-/merge_requests/464) | `aperture: Set min-buffers to 8 on the pipewiresrc` | 🔵 **deschis**, al lui `msandova`, neatins din 8 aug. **Reparația nu e corectă, și am arătat-o pe [#367](https://gitlab.gnome.org/GNOME/snapshot/-/work_items/367) pe 10 aug** (pe `!464` există doar nota de sistem care îl leagă de #367): `min-buffers=8` rupe negocierea cu libcamera — exact motivul pentru care upstream a coborât `DEFAULT_MIN_BUFFERS` de la 8 la 1 în `e81fb7732` — iar pe o cameră plafonată la 4 tampoane (facetimehd) dă **zero cadre**. Măsurat pe Lenovo: nesetat → 4, `=8` → 16. Reparațiile corecte sunt în **PipeWire** (!2935) și în **driver** (#345, plafonul 4 → 8). Vezi [3.2c](#32c--al-doilea-laptop--ce-a-schimbat) |
| [pipewire #5431](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/5431) (fostul `wireplumber#986`) | un nod `vivid` nu primea niciodată session item | ✅ **închis** (24 aug), 4 note. Mutat din WirePlumber în PipeWire, de aceea `wireplumber#986` apare închis |
| [pipewire #4842](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/4842) | scurtătura neverificată din enumerarea v4l2 | ✅ **închis** pe 16 sep, de !2998 |
| [snd_hda_macbookpro #187](https://github.com/davidjo/snd_hda_macbookpro/issues/187) | `install.cirrus.driver.sh` pică pe Debian (`.tar.xz`) și pe kerneluri `-rc` (404 la kernel.org) | 🔵 deschis, 7 comentarii |
| [snd_hda_macbookpro #189](https://github.com/davidjo/snd_hda_macbookpro/pull/189) | fix: folosește sursa de kernel instalată local | 🔵 deschis, 1 comentariu |

</details>

### Istoric — configurația din 25 septembrie: fork propriu + seria completă ca driver zilnic

> Secțiunea de mai jos păstrează situația și măsurătorile din **25 septembrie**. Numerele de PR-uri,
> vârfurile și afirmațiile despre ce era deschis atunci nu descriu starea din 8 octombrie; tabloul
> actual este cel de mai sus.

`patjak` întârzie cu review-urile, deci munca noastră nu mai stă doar în PR-uri deschise — o folosim.

| | |
|---|---|
| `vrilutza/facetimehd` | ramura **`all-patches`**, acum **ramură implicită**: cele 12 PR-uri ale noastre **plus #346**, 18 commit-uri; `master` rămâne oglindă a upstream-ului. README care spune ce conține |
| `vrilutza/facetimehd-firmware` | ramura **`all-patches`**, **ramură implicită**: a doua sursă + curățenia shellcheck, cu README |
| remote-uri locale | **`origin` = fork-ul lui Vik**, `upstream` = `patjak` |
| driver instalat | DKMS **`facetimehd/0.7.2+patched`**, ambele kerneluri, **instalat de la zero urmând README-ul public** (25 sep, 07:50) — nu pe scurtături |
| firmware | **5.60.0** implicit (`S2ISP-01.57.00`); ambele versiuni pe disc cu nume explicite. **Binarul NU e în depozit** (e al Apple) — unealta îl extrage, iar README-urile spun ce ia implicit, cum se ia cealaltă versiune și care e compromisul măsurat |
| verificat | `S2 PLL is locked after 10 us` · `loaded set file 1571_01XX.dat` · **`v4l2-compliance -s`: 57/57** |
| **întoarcere** | **`sudo facetimehd-revino`** — o comandă, pune la loc 0.7.2 și firmware 1.43.0 |
| folosibil de străini | **da, probat cu clonă proaspătă**: vine pe `all-patches`, compilează cu zero avertismente; README-urile au acum și **instrucțiuni de instalare** (pachete, firmware întâi, driver simplu sau DKMS, cum verifici) |
| **stres pe cameră** | **25 sep: 10 teste automate, toate trecute, zero erori** — 57/57 conformitate, 6 rezoluții, REQBUFS 1–8, 28,89 c/s, 50/50 cicluri, 180 s continuu, GStreamer direct și prin PipeWire, **doi consumatori simultani**, și **GNOME Snapshot nu mai îngheață**. Banc: `banc/stres/stres-camera.sh` |
| conținut față de upstream | **0 commit-uri lipsă, 0 fișiere șterse** în ambele depozite — strict upstream + patch-urile noastre |

**#346 verificat înainte de a fi inclus.** E bun — dar descrierea lui greșește cauza. Măsurat aici:
YVYU **nu** livrează date invalide, ci **cadrul corect decalat cu exact un octet** (citit cu decalaj 1
e identic cu YUYV; cu decalaj 3 are U/V inversate, adică YVYU corect). Îl includem fiindcă driverul
n-are nicio manetă de offset — tratează cele două formate identic, diferă doar valoarea trimisă
ISP-ului — deci formatul nu poate fi livrat corect azi. **Măsurătoarea NU se trimite pe #346** — decizia lui Vik pe 25 sep: nu are
importanță. Rămâne doar în jurnalul nostru, ca dovadă a ce am verificat înainte de a include PR-ul.

**Consecință:** regula „driverul de zi cu zi = upstream curat, ca bază de măsurare" **nu mai e
valabilă**. Orice comparație cu upstream se construiește explicit (`pr-separat/master` e la `c5c7fac`,
sursa DKMS veche rămâne în `/usr/src/facetimehd-0.7.2`). Și **5.60.0 nu e „mai bun"** — e alt
compromis, zgomot −58 % / detaliu −33 %; dacă imaginea pare prea moale, se revine.

**Verificat prin API pe 25 sep — trei corecții la ce aveam notat:**

1. **v4l2loopback #659 ne-a răspuns pe 20 sep** — `stephematician` spune că nu a uitat PR-ul, că
   refactorizează pentru concurență și cazuri-limită și că e aproape de a-l împinge, dar are timp
   puțin. **Nu cere nimic de la noi.** Notasem „fără răspuns".
2. **`patjak` nu e tăcut din 4 septembrie** — apare la ~10 zile: 5 sep (a integrat #337), 14 sep
   (răspuns pe issue-ul nostru #341), 24 sep (review pe #340).
3. **Wiki-ul:** el a scris pe 14 sep că e deschis oricui, dar `git push` e refuzat pe SSH **și** pe
   HTTPS (403), reprobat azi. Setarea se aplică editării **din browser**; accesul git cere drept de
   scriere. Ambele sunt adevărate — lipitul din browser rămâne singura cale.

Toate cele 12 PR-uri ale noastre: **deschise și `mergeable`**. Cele trei pagini de wiki ale noastre
sunt ultimele modificări din wiki; nimeni nu le-a atins.

**Patru bug-uri deschise ale altora**, la care am contribuit fără să le revendicăm.

| Unde | Ce | Ce am adus |
|---|---|---|
| [pipewire #4797](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/4797) | `buffer was not recycled` cu `x264enc`, două webcam-uri USB, pool ~16 | `@arun` descrie exact mecanismul și numește fix-ul ca nescris încă. **Reprodus pe 16 aug** cu un encoder adevărat, pe a doua mașină. **Raportorul a răspuns pe 18 aug**: încearcă !2935 și revine cu rezultatul, deci nu cere nimic de la noi; ratat până pe 25 aug ([3.3i](#33i--25-august--trecere-peste-tot-unde-am-scris-nu-doar-peste-ce-am-trimis)) |
| [pipewire #2489](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/2489) | deschis din 2022, același tip de pipeline | workaround-ul confirmat acolo e `always-copy=true` — adică fix ce automatizează !2935 |
| [pipewire #4174](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/4174) | producătorul suprascrie un buffer pe care consumatorul încă îl ține | deschis din **august 2024**, un singur răspuns, argumentat exclusiv din citit cod. **Comentat pe 16 aug** (nota `3617445`) cu primul reproducător: bugetul din „*consumers are supposed to use them before they are reused*" e `pool / rată de cadre`, adică ~0,7 s la pool 4 |
| [pipewire #4863](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/4863) | același defect, ridicat de `pobrn` în august 2025 pentru noduri async | **Comentat pe 16 aug** (nota `3617448`): mai multe buffere nu elimină cursa, doar lungesc fereastra — ceea ce susține punctul lui `pobrn` rămas fără răspuns |

**Doar #5363 e revendicat** (`Closes`). Restul sunt doar menționate sau comentate: a închide automat
bugul altcuiva pe baza unei deduceri, fără să-l fi testat pe hardware-ul lui, e exact felul de
afirmație care strică încrederea într-un patch bun.

⚠️ **Ultimele două nu erau consemnate nicăieri în acest repo** până pe 8 august, deși
`#187` descrie descărcarea surselor de pe kernel.org la **fiecare** upgrade de kernel: pică pentru `-rc` și cât
timp kernel.org nu răspunde. Vezi [secțiunea 7.9](#79-️-sursele-sunetului-la-fiecare-upgrade-de-kernel).

---

## 1. 🟡 Bluetooth BCM4350C0 — init eșuat la 14% din boot-uri

Cip combo WiFi+BT Broadcom **BCM4350C0**; partea BT e atașată pe **UART** (serial, nu USB — verificat:
`/sys/class/bluetooth/hci0` → `…/dw-apb-uart.2/…`), driver `hci_uart` + `btbcm`.

### 1.1 Cele două rezultate posibile la boot

La init, `btbcm` trimite o comandă HCI vendor Broadcom (`0xfc18`) ca să urce viteza UART de la 115200,
apoi reconfigurează UART-ul gazdă. Pe Apple, ACPI nu descrie complet device-ul
(`hci_uart_bcm: Unexpected ACPI gpio_int_idx: -1`, `No reset resource, using default baud rate`),
deci reconfigurarea nu se poate aplica. Eroarea apare **la fiecare boot**, dar cu două coduri diferite:

```
BENIGN (149 boot-uri)                        FATAL (24 boot-uri)
  BCM: failed to write update baudrate (-16)   hci0: command 0xfc18 tx timeout
  Failed to set baudrate                       BCM: failed to write update baudrate (-110)
  BCM: chip id 92                              Failed to set baudrate
  BCM4350C0 UART 37.4 MHz Gamay USI UHE        hci0: command 0xfc18 tx timeout   ← reîncercare
  BCM: firmware Patch file not found           BCM: Reset failed (-110)
  → hci0 UP RUNNING, BT funcțional             → hci0 DOWN, BD Address 00:00:00:00:00:00
                                               → „No default controller available"
```

Pe boot-urile fatale controllerul rămâne mut și la **a doua** trimitere a lui `0xfc18` — nu e un
timeout izolat, ci lipsă totală de răspuns pe UART.

- `-16` = **`-EBUSY`**: comanda e refuzată, dar controllerul răspunde. Rămâne pe 115200 și **merge** —
  suficient pentru mouse/tastatură/căști (A2DP ok). Doar throughput-ul maxim teoretic e limitat.
- `-110` = **`-ETIMEDOUT`**: controllerul **nu răspunde deloc** (`tx timeout`), reset-ul eșuează,
  BT e mort tot boot-ul.

### 1.2 Statistica — reverificată pe 196 de boot-uri (19 mai → 8 aug)

> **Refăcută pe 13 sep, pe toate cele 264 de boot-uri cu init BT** (19 mai → 13 sep), cu
> `bt-ab/statistica/numara-boot-uri.py` (rezultatul brut în `boot-uri-13sep.tsv`, analiza în
> `analiza-13sep.txt`). Instrumentul a fost validat întâi pe valori cunoscute: dă exact
> **195 / 168 / 27** până pe 8 aug, ca tabelul de mai jos, și recunoaște corect cele trei arme din
> 21 aug. *(Prima lui versiune citea doar boot-ul curent — `journalctl -k` implică `-b`.)*
>
> | perioadă | boot-uri cu init | BT mort (primul `0xfc18` = `-110`) |
> |---|---|---|
> | până pe 19 aug, **fără** `.hcd` | 209 | **28 (13,4%)** |
> | 21 aug 06:14 → 13 sep, **cu** `brcm/BCM.hcd` (`f968320b`, instalat în urma PR-ului din `vrilutza/MacBookPro14.1`) | 49 | **9 (18,4%)** |
>
> Diferența nu e semnificativă (Fisher, două cozi, **p = 0,37**). Și nici n-ar putea fi a patch-ului:
> toate cele 9 sunt **mute de la prima comandă**, înainte ca firmware-ul să fie citit. **Rata e
> aceeași de la început: ~1 boot din 7.**

| Observație | 27 iulie | **8 august** | Interpretare |
|---|---|---|---|
| `failed to write update baudrate` | 173 | **195** | apare la *fiecare* boot cu init BT |
| … cu `-16` (`-EBUSY`) | 149 | **168** | benign: BT urcă, rămâne la 115200 |
| … cu `-110` (`-ETIMEDOUT`) | 24 | **27** | fatal: `BCM: Reset failed (-110)` → BT mort tot boot-ul |

**Rata de eșec: 27/195 = 13,8%** — față de 13,9% în urmă cu 12 zile și 23 de boot-uri.
Practic neschimbată; e o proprietate stabilă a hardware-ului, nu o derivă.

*(Boot-ul curent, 8 aug 08:09: `-16`, `chip id 92`, `hci0 UP RUNNING`
— deci BT funcțional azi.)*

Corelația cu `.hcd` e decisivă: pe boot-urile cu `-110` **nu apare nici `chip id 92`, nici căutarea
`.hcd`** — secvența moare la reset, înainte de orice încărcare de firmware. Asta închide definitiv
ideea „extragem `.hcd`-ul din macOS și se repară" (vezi **E11**, Anexa C).

### 1.3 Teoria „warm reboot" — măsurată, nu presupusă (27 iul)

> ⚠️ **INFIRMATĂ pe date noi, 13 sep.** Tabelul de mai jos (27 iul) era sugestiv la `p = 0,055`,
> găsit pe aceleași date pe care s-a formulat teoria. Pe boot-urile de **după** 27 iul, pe care
> analiza veche nu le-a văzut, efectul **nu se repetă — e chiar invers**:
>
> ```
>                         repornire rapidă (<45 s)   pauză ≥45 s
> până la 27 iul (control)     12/57  = 21%           12/115 = 10%    p = 0,05 (reprodus)
> după 27 iul (date noi)        2/22  =  9%           12/70  = 17%    p = 0,90
> toate                        14/79  = 18%           24/185 = 13%    p = 0,21
> ```
>
> Cu verbul real al opririi (logger funcțional din 4 sep): după `reboot` 1 din 3, după `poweroff`
> 2 din 10 — prea puține ca să spună ceva. **Concluzia de lucru: repornirea caldă nu e cauza.**
> Rămâne mutismul cipului la prima comandă, la ~1 boot din 7, fără corelat cunoscut.

`README`-ul și versiunile vechi ale acestui fișier spuneau: *„`reboot` nu power-cycle-ază cipul → poate
rămâne mut"*. Verbul de shutdown **nu e persistat în jurnal** (`journald` se oprește înainte ca
`systemd-shutdown` să scrie `Rebooting.`/`Powering off.` — zero astfel de linii în tot jurnalul), deci
teoria nu se poate testa direct. **Proxy folosit:** timpul mort dintre ultima intrare a unui boot și
prima intrare a următorului. O repornire rapidă (<45 s) e aproape sigur `reboot`; o pauză lungă
înseamnă alimentare întreruptă.

```
                        repornire rapidă (<45 s)   pauză ≥45 s
BT mort (-110)                    12                   12
BT ok   (-16)                     45                  103

P(BT mort | repornire rapidă) = 12/57  = 21%
P(BT mort | pauză lungă)      = 12/115 = 10%     → risc relativ 2,0×
Fisher exact, o coadă:  p = 0,055
```

**Concluzie nuanțată — teoria e parțial adevărată și insuficientă:**

- repornirea rapidă **dublează** riscul (21% vs 10%), ceea ce susține mecanismul „cipul nu e
  power-cycle-at"… dar la `p = 0,055` e **sugestiv, nu dovedit** (sub pragul de semnificație);
- **jumătate din eșecuri (12/24) apar după pauze lungi** — 11 dintre ele după ≥10 minute de oprire,
  unul după **23,9 h**. O oprire de 24 h power-cycle-ază cipul cu certitudine, deci warm reboot-ul
  **nu poate fi singura cauză**. Rămâne o componentă de cursă (race) în secvența de init UART.
- Exemplu concret din ultimele zile: boot-ul de **27 iul 00:00** a avut BT mort după o pauză de
  **25 min**; boot-ul curent (27 iul 17:08, după 9 h de oprire) are BT **funcțional** (`-16`, `chip id 92`).
- Ipoteza alternativă „shutdown murdar" a fost **infirmată**: pe boot-urile cu BT mort, boot-ul
  precedent s-a încheiat curat în 22 din 24 de cazuri; în grupul de control — 23 din 25. Nicio diferență.

### 1.4 🟢 De făcut

- [x] **P2 — instrumentat, 30 august.** `/usr/lib/systemd/system-shutdown/00-log-verb` scrie
      „<dată> <verb>" în `/var/log/shutdown-verb.log` la fiecare shutdown.
      ⚠️ **Testul de pe 30 august n-a dovedit nimic**: invocat manual, cu `/` montat read-write, a scris
      corect — dar la o oprire reală systemd rulează hook-ul după ce `/` e deja read-only, și n-a
      scris **niciun rând** la opririle ordonate din 31 aug, 1 și 2 sep. Reparat pe **4 sep, 19:26**
      (remontează rw cât scrie); de atunci 13 opriri = 13 rânduri. **Datele încep deci pe 4 sep.**
      **Măsoară, nu răspunde încă**: abia peste 2-3 săptămâni de la 4 sep, când corelezi fișierul cu boot-urile care au avut `Reset failed (-110)`, afli dacă
      warm reboot-ul e cauza dominantă. Revino atunci — dacă e, varianta activă e testabilă
      (`btmgmt power off` sau `hciconfig hci0 down` înainte de reboot; ambele binare există).
      ⚠️ **11 oct: verbul e gol în toate cele 14 rânduri din 1–11 oct.** systemd 262 dă hook-urilor un `$1`
      gol (systemd#44087, reparat upstream în `e6b62f2b3a`, încă nu în Debian 262-1). Hook-ul v3 ia verbul
      din `/proc/1/cmdline` când `$1` lipsește; `numara-boot-uri.py` v2 îl ia din jurnal (`Reached target …`),
      verificat pe 31 de porniri cu ambele surse, 0 nepotriviri — și acoperă astfel tot istoricul, nu doar de
      la 4 sep. Detalii: `bt-ab/verb-oprire-11oct/README.md`.
- [x] **Automatizat pe 13 sep:** `bt-la-boot.timer` rulează la 2 minute după fiecare boot
      `bt-ab/bt-la-boot.sh`. Pe un boot sănătos scrie un rând în `bt-ab/la-110/jurnal.txt` și atât.
      Pe un boot mort captează starea, încearcă **A** (unbind/bind pe `serial0-0`), apoi **B**
      (reîncărcarea `hci_uart`), scrie raportul în `bt-ab/la-110/` și trimite o notificare.
      Validat: detecția pe 7 boot-uri cu rezultat cunoscut (sănătoase, mute la prima comandă, moarte
      după patch), iar ramura A pe controllerul sănătos — revine `UP RUNNING` după rebind, iar
      verificarea de viață dă fals cât timp `hci0` lipsește. **Nevalidat:** ce face A sau B pe un cip
      chiar mut, și notificarea din ramura moartă — asta se află abia la primul `-110`.
- [ ] **Experiment ieftin de încercat la următorul `-110`** (5 secunde, complet reversibil):
      `sudo modprobe -r hci_uart && sudo modprobe hci_uart` — reîncarcă transportul și re-rulează init-ul
      fără shutdown. **Poate să nu ajute** (nu face power-cycle cipului). Dar rezultatul e informativ în
      ambele sensuri: dacă *funcționează*, starea proastă e în driver/UART, nu în cip — ceea ce schimbă
      complet diagnosticul și face fix-ul mult mai ieftin.
- **Remediu când se întâmplă (documentat în `README.md`, „SMC Reset"):** `sudo systemctl poweroff -i`,
  apoi **Shift stânga + Control stânga + Option stânga + Power** ~10 s, apoi pornire normală.
  SMC Reset-ul face power-cycle cipului. *(Notă: uneori e suficient un simplu poweroff lung —
  vezi boot-ul de azi.)*

### 1.5 🔴 Cele două mesaje de log — verdict neschimbat

| Mesaj | Cauză | Verdict |
|---|---|---|
| `failed to write update baudrate (-16)` (149 boot-uri) | ACPI Apple nu descrie GPIO-ul de reset → UART-ul nu poate fi reconfigurat → rămâne 115200 | 🔴 Won't-fix. 115200 e suficient pentru mouse/tastatură/căști A2DP |
| `firmware: failed to load brcm/BCM.hcd (-2)` → `Patch file not found` (149 boot-uri; **din 21 aug nu mai apare**, fiindcă `brcm/BCM.hcd` e instalat — amprenta controllerului e identică cu și fără el, vezi `bt-ab/`) | `.hcd` = patch RAM **opțional** peste ROM-ul controllerului; Debian (`firmware-brcm80211`) nu livrează blob-ul Apple (ne-redistribuibil legal, ca nvram/clm_blob de pe WiFi). `-2` = `-ENOENT`; `btbcm` continuă pe ROM-ul built-in | 🔴 Won't-fix. Vezi **E11** — nu rezolvă `-110` |

Ambele au aceeași rădăcină ca `brcmfmac: failed to load ...MacBookPro14,1.*`: Apple ține
firmware/calibrare custom în macOS, Linux cade pe generic/ROM și merge.

---

## 2. 🟡 WiFi BCM4350 — desincronizare ring msgbuf

### 2.1 Incidentul de referință (7 iul 2026, 06:08)

Kernel panic `Fatal exception in interrupt`, capturat complet în **pstore EFI**. Lanțul cauzal:

1. `DMAR: [DMA Write] … PTE Write access is not set` — chipul WiFi a încercat o scriere DMA interzisă;
   IOMMU (VT-d) a blocat-o;
2. `brcmf_msgbuf_get_pktid: Invalid packet id` — ring-ul firmware↔driver desincronizat;
3. skb corupt scăpat în stiva de rețea (**125 fragmente / max 17**, 2× UBSAN `skbuff.h:2543`);
4. GPF în `memcpy` în softirq → panic. Colateral: `applespi` mort imediat (`-110`).

**Cauza-rădăcină:** firmware-ul generic Broadcom (nov 2015), fără NVRAM/CLM Apple, se desincronizează
cronic de driver. Nu e regresie de kernel — apărea pe toate kernelele testate.

**Mecanismul corupției (important pentru orice fix):** `skb_shared_info` stă **imediat după** zona de
date a bufferului. O scriere DMA care depășește bufferul suprascrie `nr_frags` — de-aici valoarea
absurdă de 125.

### 2.2 Datele reale — mitigarea din 8 iulie **nu** a oprit desincronizarea

```
brcmf_msgbuf_get_pktid: Invalid packet id   — 93 evenimente, 19 mai → 8 aug   (erau 62 la 27 iul)
  • până la 8 iul 08:00 (pre-mitigare):     23 evenimente / ~50 zile = 0,46/zi
  • după 8 iul 08:00 (post-mitigare):       70 evenimente / ~31 zile = 2,26/zi   ← ×4,9
  • vârfuri:  12 iul = 14 · 27 iul = 15 · 18 iul = 8 · 19 iul = 7
  • din 27 iul incoace: 27 iul=15 · 28 iul=5 · 1 aug=5 · 2 aug=2 · 3 aug=2 · 4 aug=1 · 5 aug=1
  • ultimul:  5 august
Panici / oops / UBSAN după 8 iul:           0    (reverificat 8 aug)
```

**Reverificat 8 august:** rata post-mitigare a rămas ~2/zi, exact cum arăta acum 12 zile. Nimic nu
s-a înrăutățit, nimic nu s-a reparat. De notat, fără să se tragă concluzii: **niciun eveniment din
5 august încoace** — trei zile. Prea puțin ca să însemne ceva la o rată de 2/zi, dar merită urmărit.

⚠️ **Corecție față de nota veche din acest fișier.** Scria: *„ultimul eveniment 8 iul 06:50; 0 evenimente
în cele 4 zile de după → mitigarea pare eficace"*. Afirmația era corectă **pe 12 iulie dimineața** — în
aceeași zi au apărut 14. Concluzia se inversează: **`wifi.powersave=2` nu a oprit desincronizarea.**

*(Capcană metodologică care a produs nota greșită: `journalctl -k` implică `-b`, adică **doar boot-ul
curent**. Orice statistică istorică trebuie făcută cu `_TRANSPORT=kernel --since …` — vezi Anexa B.)*

### 2.3 Ce înseamnă și ce nu înseamnă

- Desincronizarea e **cronică și în creștere** ca frecvență.
- Totuși, în cele 39 de evenimente post-mitigare **niciunul n-a mai ajuns la panică**. Asta confirmă
  analiza originală: de obicei driverul se recuperează silențios; pe 7 iulie corupția a scăpat în stiva
  de rețea, ceea ce e evenimentul rar.
- `kernel.panic=10` **nu previne** panica — doar transformă freeze-ul permanent în reboot la 10 s. Util.
- **IOMMU e singura barieră reală** și rămâne pornit: el a blocat scrierea DMA ilegală din 7 iulie.

**Recalibrare de risc:** ~2 desincronizări/zi × probabilitate mică de scăpare în stivă = un eveniment de
tip 7 iulie la fiecare câteva luni. Nu e urgent, dar nici „rezolvat".

### 2.4 Mitigări deja aplicate (8 iul, live + ETAPA 5g în script)

- [x] WiFi **power-save off** (persistent, `wifi.powersave = 2` în NetworkManager). Cost zero (laptop
      mereu pe AC). **Efect real: nul** — vezi [secțiunea 2.2](#22-datele-reale--mitigarea-din-8-iulie-nu-a-oprit-desincronizarea). Se păstrează, nu strică nimic.
- [x] **`kernel.panic = 10`** — reboot automat la 10 s după panic în loc de freeze permanent.
- [x] **IOMMU rămâne pornit.** `intel_iommu=off` ar transforma scrierile DMA blocate în corupere
      silențioasă de memorie. ❌ Interzis, definitiv.
- [x] ~~Fix definitiv = firmware Apple BCM4350 („faza 2")~~ — **investigat 8 iul, verdict: fișierele NU
      există nicăieri.** Nici în macOS: pe Mac-urile non-T2 calibrarea stă în OTP-ul cipului (pe care
      `brcmfmac` îl citește deja), iar datele regulatorii sunt în firmware-ul Apple „bmac" (split-MAC,
      incompatibil `brcmfmac`). Impact real ~zero: toate canalele 5 GHz sunt active (36–165); limitarea
      la 2,4 GHz vine de la router (SSID „vik" emite doar pe canalul 1). → won't-fix.

### 2.5 Opțiuni deschise

| Opțiune | Efort | Risc | Verdict |
|---|---|---|---|
| **A. Status quo** (IOMMU + `panic=10`) + monitorizare | zero | acceptat | **Baza.** Rămâne valabilă indiferent ce se alege mai jos |
| **B. Raport upstream** (linux-wireless/netdev) cu dump-ul pstore din 7 iul | 1-2 h | zero | **Recomandat (P3), `⏳ nefăcut`.** Ai ceva ce raportorii obișnuiți n-au: panică completă capturată în pstore + **93** de evenimente datate. Aceeași strategie a funcționat deja de patru ori: wireplumber #972 (rezolvat) și pipewire !2933, !2941, !2934 (toate în master) — vezi [secțiunea 0.1](#01-rapoarte-trimise-upstream--tablou) |
| **C. Hardening local prin DKMS** ([secțiunea 2.6](#26-patch-defensiv--versiunea-corectă-dacă-se-merge-pe-b-sau-c)) | mare | mediu | **Doar ca ultimă soluție.** `brcmfmac` e in-tree; un fork DKMS cere blacklist pe modulul din kernel, rebuild la fiecare update, taint suplimentar |
| **D. Adaptor USB WiFi (~15 €)** | 15 € | zero | Ocolire completă a cipului Broadcom. Plan B dacă redevine frecvent + panici |
| ❌ **`intel_iommu=off`** | — | — | **Interzis** ([secțiunea 2.4](#24-mitigări-deja-aplicate-8-iul-live--etapa-5g-în-script)) |

### 2.6 Patch defensiv — versiunea corectă (dacă se merge pe B sau C)

Punct de inserție verificat în sursa kernel 7.1 (`msgbuf.c`, `brcmf_msgbuf_process_rx_complete()` —
definită la linia **1147**, **nu** `brcmf_msgbuf_rx_process()`, care nu există; vezi **E4**).

⚠️ **Poziția contează:** verificarea trebuie să stea între `if (!skb) return;` și primul `skb_pull()`
care urmează imediat. `skb_pull()` pe un skb cu `skb_shared_info` corupt e la fel de nesigur ca
eliberarea lui — orice inserție mai jos ratează scopul.

```c
/* drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.c
 * în brcmf_msgbuf_process_rx_complete(), imediat după: */
	skb = brcmf_msgbuf_get_pktid(msgbuf->drvr->bus_if->dev,
				     msgbuf->rx_pktids, idx);
	if (!skb)
		return;
+
+	/* Un buffer RX proaspăt postat e mereu liniar: nr_frags == 0.
+	 * skb_shared_info stă imediat după zona de date, deci o scriere DMA
+	 * care depășește bufferul o corupe (incident 7 iul 2026: nr_frags=125,
+	 * max 17 -> GPF in memcpy in softirq).
+	 */
+	if (unlikely(skb_shinfo(skb)->nr_frags || skb_shinfo(skb)->frag_list)) {
+		bphy_err(drvr, "corrupted rx skb (nr_frags=%u), dropping\n",
+			 skb_shinfo(skb)->nr_frags);
+		/* ESENȚIAL: se sanitizează ÎNAINTE de free — altfel
+		 * skb_release_data() parcurge chiar array-ul corupt.
+		 */
+		skb_shinfo(skb)->nr_frags = 0;
+		skb_shinfo(skb)->frag_list = NULL;
+		brcmu_pkt_buf_free_skb(skb);
+		return;
+	}
```

**Ce face și ce nu face:** transformă o panică într-un pachet aruncat + o linie de log. **Nu** repară
desincronizarea firmware-ului — aia rămâne.

### 2.7 🟢 Monitorizare automată — activă din 30 august

*(Reverificat 13 sep: `wifi-desync-check.timer` activ, următoarea rulare la miezul nopții.)*

- [x] **Timer systemd zilnic, activ** (`wifi-desync-check.timer`, enabled, rulează la miezul nopții
      + `Persistent=true`). Script `/usr/local/bin/wifi-desync-check.sh`:
      `journalctl _TRANSPORT=kernel --since "24 hours ago" -g "Invalid packet id" | grep -c "Invalid
      packet id"`, prag **> 5/zi** (media ~2/zi, vârful istoric 14), notificare prin
      `systemd-run --machine=vik@ --user --collect -- notify-send …`. Mecanismul de notificare
      **testat direct și confirmat** (a apărut pe ecran), separat de numărătoare — nu doar sintaxă
      verificată. Contorul de azi: 1. **Nu spune încă nimic despre trend** — abia peste o lună de
      date se vede dacă desincronizarea rămâne stabilă sau crește.

---

### 2.8 🟡 NVRAM și date de reglementare lipsă — pistă din `Dunedan/mbp-2016-linux#213`

Raport din 18 august 2026 pentru **MacBookPro14,2** ([#213](https://github.com/Dunedan/mbp-2016-linux/issues/213)):
`brcmfmac` nu încarcă **niciun NVRAM** pentru BCM43602. Diagnosticul propus e adresa MAC —
`00:90:4c:*` e OUI-ul generic Broadcom, deci nicio configurație de placă n-a fost citită. După ce a
pus `/lib/firmware/brcm/brcmfmac43602-pcie.txt` cu MAC-ul real și a repornit:

| | fără NVRAM | cu NVRAM |
|---|---|---|
| MAC | `00:90:4c:*` | MAC-ul Apple real |
| benzi | doar Band 1 | Band 1 + Band 2 |
| semnal, aceeași poziție | **−74 dBm** | **−42 dBm** |

Câștigul de **26 dB** e partea importantă: fișierul poartă tabelele de putere și calibrarea RF, nu
doar activarea benzilor. Un adaptor fără el e limitat în bandă **și surd**.

**Verificat pe mașina noastră (5 sep), ce se potrivește și ce nu:**

| | la noi |
|---|---|
| MAC generic Broadcom | **NU** — `8c:85:90:…`, OUI Apple, deci vine din OTP-ul cipului |
| NVRAM încărcat | **NU** — nu există niciun `.txt` pentru 4350 în `linux-firmware`, doar `.bin` |
| avertisment în log | **DA** — `brcmf_c_process_clm_blob: no clm_blob available (err=-2), device may have limited channels available` |
| domeniu de reglementare | **`country 00`** (nedefinit). `iw reg set RO` schimbă globalul, dar placa raportează `country 99` propriu, care are ultimul cuvânt |
| Band 2 anunțată | **DA**, canalele 36–48 la 20 dBm; 10 canale dezactivate, DFS-urile `no IR` |
| rețele de 5 GHz văzute | **zero**, din 9 vizibile pe 2,4 GHz |

**Ce NU e dovedit:** că adaptorul e surd pe 5 GHz. Controlul cu Lenovo e neconcludent — vede și el
zero pe 5 GHz, dar vede doar **1** rețea pe 2,4 față de 9, deci are altă poziție sau altă antenă.

**Întrebarea s-a închis (5 sep, captură din interfața routerului):** routerul e **numai 2,4 GHz** —
`Network Mode: 802.11 b/g/n`, fără `a`/`ac`/`ax` și fără secțiune separată de 5 GHz. Deci cele zero
rețele de 5 GHz **nu spun nimic** despre adaptor: nu era nimic de văzut de la routerul propriu.

**Și nu există simptom pe 2,4 GHz:** semnalul măsurat e **−37 dBm** (`iw dev wlp2s0 link`), aproape
de maximul practic. Cazul „surd" din #213 era **−74 dBm**. Placa raportează bloc `VHT`, deci `ac`
e suportat de hardware.

**Verdict: pistă parcată, nu infirmată.** Nu se poate testa de aici. Ca s-o testăm ne-ar trebui un
AP de 5 GHz confirmat — un telefon cu hotspot pe 5 GHz ar fi cel mai ieftin test.

**Legătura cu secțiunea 2:** dacă adaptorul lucrează fără calibrare RF, semnalul slab și
retransmisiile ar putea contribui la desincronizarea `msgbuf` urmărită aici. **Ipoteză, nemăsurată.**

**Partea de audio din același raport** — verificată, nu ne privește: microfonul intern la noi
**nu** e mut (`wpctl` dă `vol: 1.00`, fără `MUTED`). Tabelul de quirk-uri arată exact cum descrie
raportul — `//SND_PCI_QUIRK(0x106b, 0x3600, "MacBookPro 14,2", …)` comentat, `0x3900` (14,3)
activ — iar `MacBookPro14,1` nu apare deloc în el și audio merge oricum, prin ramurile de rulare.

**De făcut, când apare ocazia:**
- [ ] măsurătoare lângă un AP de 5 GHz confirmat (hotspot de telefon pe 5 GHz e destul) — **parcat**:
      acasă nu există 5 GHz (ONT-ul/routerul e doar `b/g/n`, captura din 5 sep); se face doar dacă apare
      un AP de 5 GHz la îndemână
- [ ] dacă adaptorul chiar nu-l vede: căutat un NVRAM pentru `brcmfmac4350c2-pcie` (extras din
      macOS, ca la #213)
- [ ] `iw reg set` nu persistă peste repornire; oricum n-a avut efect, placa raportează `country 99`
      propriu

## 3. 🔵 Camera FaceTime HD — partajare de buffere nesigură

> **Rescrisă integral 8 august 2026.** Versiunea de dinainte descria un diagnostic (limita de 4
> buffere din driver) și un fix (patch local `FTHD_BUFFERS` 4→8) care **nu mai sunt starea reală**.
> Ce s-a schimbat, pe scurt: patch-ul 4→8 a fost **abandonat deliberat** pe 30 iulie, iar cauza
> rădăcină s-a dovedit a fi alta. Textul vechi rămâne în istoricul git (commit `ed5e846`).

### 3.1 Cauza rădăcină, așa cum e ea

`pipewiresrc` predă în aval `GstMemory` **partajat** cu un buffer pe care producătorul îl reia în
același ciclu de graf. Pentru o sursă SPA cum e v4l2 asta e nesigur din două motive: cadrele încă în
zbor sunt suprascrise, iar când clientul ține tot pool-ul fluxul se blochează. Mecanismul care ar
face partajarea legală e **`SPA_META_Busy`** — și **niciun plugin SPA nu-l implementează**.

Cu cele patru buffere pe care le negociază o sursă v4l2, un client care ține patru e suficient ca să
oprească fluxul. Snapshot (lanț de afișare GL) ține exact atâtea.

**De ce nu mai e „driverul limitează la 4":** limita e reală, dar nu e cauza. Un driver cu 8 buffere
mută pragul, nu îl elimină — clientul care ține 8 blochează la fel. De-asta patch-ul 4→8 a fost
retras: trata simptomul, iar ca patch upstream ar fi fost respins pe bună dreptate.

`FTHD_BUFFERS` e azi **4**, valoarea upstream *(verificat 8 aug: `fthd_drv.h:30`)*.

### 3.2 🔵 PipeWire — treisprezece patch-uri acceptate, unul în review

Vezi tabloul complet din [secțiunea 0.1](#01-rapoarte-trimise-upstream--tablou). Rezumat actualizat pe **8 octombrie 2026**:

| MR | ce | stare |
|---|---|---|
| **!2933** | flag-ul `READ` la enumerarea parametrilor | ✅ în master `c81badc1b` |
| **!2941** | ordinea încuietorilor în `buffer_recycle()` | ✅ în master `30ff8da17` |
| **!2934** | gardă de depășire în `spa_v4l2_use_buffers()` | ✅ în master `7a8e49384` |
| **!2954** | enumerarea `Props` cădea din cauza unui control | ✅ în master `6734d69c8` |
| **!2964** | pasul unui interval raportat ca maxim | ✅ în master `cefb4e926` |
| **!2965** | valoarea preferată pierdută la `SPA_CHOICE` → `GstCaps` | ✅ în master `acea30afa` + `c4309f0eb` |
| **!2963** | un control necitibil oprea actualizarea celorlalte | ✅ în master `919de4c52`, **și în 1.6** ca `458b8b183` |
| **!2950** | dimensiunea implicită a unei surse cu interval | ✅ în master `3b1857f34`, **și în 1.6** ca `bcf371452` |
| **!2986** | subtipul filtrului pierdut în enumerarea v4l2 | ✅ în master `ae7cb6730`, **și în 1.6** ca `e78eb993c` |
| **!2935** | copierea când pool-ul se golește | ✅ în master `bf3951eb0` (**7 sep**); a închis #5363 |
| **!2985** | prioritatea consumatorului la negocierea tampoanelor | ✅ în master `cebbb24d6`, acceptat în 2h28m |
| !2951 | repornirea fluxului la renegocieri inutile | 🔵 deschis; comentariu favorabil de la `rmader` pe **4 oct**, fără integrare |
| **!2998** | enumerarea v4l2 rescrisă cu `spa_pod_filter()` | ✅ în master `a7eb57adb` (16 sep); a închis #4842 |
| **!3013** | ignoră un buffer dequeued care nu fusese pus în coadă | ✅ în master `682932a6f` (22 sep), nu și în `1.6` |
| ~~!2966~~ | fracție care nu încape într-un `GstFraction` | ⛔ închis, topit în !2965 |
| ~~!2980~~ | numărul de tampoane oferit de sursa v4l2 | ⛔ închis de noi pe 7 sep, după !2985 |

!2933 a fost acceptat în aceeași zi, !2941 la ~2 ore după ce a fost pus. Asta răspunde la întrebarea
veche „de ce nu ne răspunde nimeni": **răspund**, dacă patch-ul e mic, izolat și măsurat. !2934 a
avut singurul review propriu-zis — `pobrn`, două runde de întrebări tehnice, apoi o singură cerere
de formulare (`got` → `provided` în mesajul de log); aplicată, și a intrat trei zile mai târziu.

**!2935 a ieșit din Draft pe 15 august.** Draft-ul era auto-impus, cu un motiv scris în MR: decizia
de politică — *când* anume ar trebui `pipewiresrc` să înceteze să partajeze — nu părea a fi a
noastră. Se hrănea singur: pe GitLab, un MR în Draft e filtrat din cozile de review, deci așteptai o
părere de la exact cine nu-l vedea. Descrierea propune acum un răspuns (`PRODUCER_HEADROOM 3`, cu
raționamentul și măsurătorile), în loc să lase întrebarea deschisă. Zero postări noi în fir: nota
veche a fost editată, iar restul sunt note de sistem.

⚠️ **Atenție dacă reiei proba lui !2934: „daemonul moare 3/3" nu se mai reproduce.** Descrierea
MR-ului, din 31 iulie, spune că daemonul nepatchat cade la fiecare rulare. Pe master-ul din 15
august, cu același build injectat și aceeași negociere, **supraviețuiește 3 din 3**. Nu e o
contrazicere: e o *citire* în afara tabloului, iar dacă pagina de după e mapată nu pică nimic —
depinde de aranjarea heap-ului, nu de patch. Defectul e real și reparația e în master; ce nu mai e
valabil e criteriul. Proba din banc folosește acum unul determinist, verificat pe ambele variante la
`spa.v4l2:5`: amândouă scriu `got 4 buffers` pentru o negociere de 2 buffere, dar numai build-ul cu
patch scrie `provided 4 buffers, using 2`.

Evidența completă — bancul de test, măsurătorile, ce s-a retras și de ce — stă în
`pipewire-5363/`, **numai local pe laptop** (nu e publicată: e material de lucru, nu documentație
de proiect), mai puțin `camera-fix/`, care aparține proiectului ăstuia. Ce contează pentru cineva
din afară e deja în MR-urile și PR-urile linkate mai sus.

> ⚠️ **Consolidat pe 12 septembrie 2026 — căile vechi din acest fișier nu mai există pe disc.**
> Cele 203 documente de acolo au fost reduse la trei vii: `pipewire-5363/STARE.md` (starea de azi),
> `pipewire-5363/JURNAL.md` (măsurători, cauze, infirmări, capcane) și `README.md` (harta).
> Motivul: jurnalele vechi ajunseseră să se contrazică între ele și **trimiteau pe piste greșite**.
>
> **Nimic nu s-a pierdut** — `pipewire-5363/` are propriul `.git` (local, fără remote), iar tot ce
> s-a șters e în istoricul lui: `git -C pipewire-5363 log --all --diff-filter=D --name-only`.
> Deci o cale ca `pipewire-5363/results/VIVID-CAUZA-17aug.md`, citată mai jos, se recuperează de
> acolo. Ce a rămas pe disc: datele brute (CSV, log, JSON), uneltele, patch-urile netrimise și
> bancul adus de pe Lenovo.
>
> Singurele **șterse definitiv** sunt cele șapte generații de ciorne de descrieri
> (`descrieri/final/`, `descrieri/scurte/`, `descrieri/dupa-22aug-b/` și restul): textele lor sunt
> publice pe forje, iar copiile locale se contraziceau între ele.

### 3.2b 🔵 Pornirea lentă a camerei — și de ce era vina noastră

**Simptom:** dai click pe cameră și stă câteva secunde până apare imaginea. Investigat pe 15 august,
după ce a fost descris ca senzație, nu ca bug.

Descompunerea pornirii lui GNOME Snapshot, din jurnalul `pipewiresrc`:

| t | ce se întâmplă |
|---|---|
| 0,00–0,35 s | pornirea aplicației + portalul xdg |
| 0,35 s | conectare #1, format fixat `320x240` |
| **1,55 s** | primul cadru — 1,19 s de la conectare |
| 1,54 s | `reconfigure` din aval → deconectare → conectare #2 |
| 2,84 s | al doilea cadru, alt `reconfigure` → conectare #3 |
| ~4,1 s | abia acum fluxul devine continuu |

Trei cauze, măsurate separat, **niciuna cauza celeilalte** (plan factorial complet, 2×2):

1. **Driverul doarme o secundă la fiecare `STREAMON`** — `fthd_isp.c`, `msleep(1000)` „Needed to
   settle AE", din commit-ul de bring-up din 2015. Trimis ca
   [#334](https://github.com/patjak/facetimehd/pull/334) cu 200 ms, **integrat pe 26 sep**.
   ⚠️ **Afirmația de aici, „la 100 ms primul cadru e deja corect", era GREȘITĂ** și a fost scoasă
   pe 29 sep. Metrica de atunci compara primul cadru cu ultimul din aceeași captură scurtă, iar
   expunerea încă urca acolo. Remăsurat corect, cu referința luată înainte de schimbare: la 200 ms
   primul cadru e cu **13 % sub**, la 150 ms cu **22 % sub**, iar **imaginea corectă vine la ~1,3 s
   indiferent de așteptare**. Așteptarea nu câștigă timp, doar ține partea greșită a curbei departe
   de aplicație. 200 ms rămâne o alegere bună; descrierea lui #334 a fost corectată pe GitHub.
   Detalii: `pipewire-5363/fthd-masuratori/rezultate/ae-lumina-29sep/sesiune2-birou/REZULTAT.md`.
2. **`pipewiresrc` repornea fluxul degeaba.** Scurtătura care exista deja upstream compara caps-uri
   fixate cu caps-uri care încă au intervale, deci nu se declanșa niciodată. Trimis ca
   [!2951](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2951).
3. **Vizorul rula la 320x240** — implicitul unei surse cu interval era minimul, iar preferința se
   pierdea la conversia în caps GStreamer. Trimis ca
   [!2950](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2950).

⚠️ **Simptomul l-a adus PR-ul nostru [#331](https://github.com/patjak/facetimehd/pull/331).** Izolat
prin revocarea acelei singure comiteri peste restul seriei, cu Snapshot pe stiva din `/usr`:

| | cu #331 | fără #331 |
|---|---|---|
| format | 320x240 | **1296x736** |
| conectări la pornire | 3 | **1** |
| continuu de la | ~4100 ms | **~1500 ms** |
| `Skipping renegotiation` în jurnal | 0 | **2** |

Ultimul rând e dovada: scurtătura upstream **funcționează** când caps-urile sunt fixate. #331 e
corect — driverul chiar acceptă intervalul — dar a expus două defecte vechi din PipeWire
(`853a46120` din 2024 și zona atinsă de `b8d533446` din 2025, plus scurtătura scrisă de `e2e8cf794`
în 2024). Niciunul nu e al nostru.

De-asta reparația nu a fost retragerea lui #331: aia ar fi ascuns simptomul și ar fi lăsat două
bug-uri care lovesc orice cameră care raportează un interval. #331 are acum o notă care spune exact
asta, cu cifrele de mai sus.

### 3.2c 🔵 Al doilea laptop — ce a schimbat

Pe 15 august am pus bancul și pe Lenovo IdeaPad Z580 (Ubuntu 24.04, webcam **UVC**, driver
`uvcvideo`, dimensiuni **discrete**, `REQBUFS` dă până la **32** de buffere). Detalii de mediu în
memoria proiectului; ce a produs, pe scurt:

**#5363 nu e al camerei noastre și nu e recent.** Se reproduce acolo pe **PipeWire 1.0.5** din
distribuție: pool de 16, merge până la 14 ținute, moare la 16. `always-copy=true` îl repară — adică
exact confirmarea cerută raportorului din [#4797](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/4797),
obținută acum pe hardware propriu.

**!2935 verificat pe pool de 16**, cazul pe care descrierea MR-ului îl declara netestabil: se
declanșează la 13 ținute, cum e proiectat, și **nu costă nimic** acolo (64 de cadre în ambele
variante); la 16 și 20 salvează fluxul (38 și 37 de cadre față de 16-și-apoi-tăcere).

**De ce a devenit ușor de atins.** `DEFAULT_MIN_BUFFERS` din `pipewiresrc` era 8 și o cameră v4l2
negocia **16** buffere. `e81fb7732` (mai 2025) l-a coborât la 1 — corect, fiindcă 8 rupea negocierea
cu libcamera. Aceeași cameră negociază acum **4**. Măsurat pe Lenovo, aceeași cameră, același build:
`min-buffers` nesetat → 4, `=8` → 16.

⚠️ **Corectat pe 16 august, era greșit și aici și în descrierea MR-ului:** formularea „până în 1.4"
lasă impresia că seria 1.4 e nevinovată. Valorile reale, citite din arbore: 8 până la **1.4.3**
inclusiv (13 mai 2025), 1 din **1.4.4** (29 mai 2025, retroportare `eda42ef2f`, la patru zile după
commit-ul din master) și din **1.6.0** (27 ian 2026). Deci **1.4.4–1.4.11 sunt și ele afectate**.

Deci blocajul se atinge acum când consumatorul ține **patru** cadre, nu șaisprezece. Nu s-a stricat
nimic — s-a micșorat marja. Și întoarcerea nu e disponibilă: 8 rupe libcamera, iar pe o cameră
plafonată la 4 dă zero cadre, exact cum am arătat pe snapshot#367, măsurând setarea propusă de !464.

**Neregresie pentru !2950 și !2951** pe cameră cu dimensiuni discrete: tot identic, în afară de un
rând care s-a **îmbunătățit** — proba cu `reconfigure`, 30 → 54 de cadre. Ceea ce a infirmat propria
mea explicație din !2951: defectul nu cere o sursă care anunță un interval, intervalele pot veni din
aval (`videoconvert` e de ajuns). Descrierea MR-ului a fost corectată.

### 3.2d 🔵 16 august — campania de validare, și un patch de-al nostru infirmat

Nouă puncte plănuite, opt făcute. Ce contează:

**`vivid` a infirmat politica din !2950.** Driverul virtual de test din kernel (`modprobe vivid`) dă
o a doua sursă cu interval, independentă de `facetimehd`. A confirmat ambele defecte — și a arătat
că alegerea noastră de default era greșită. `ENUM_FRAMESIZES` pe un dispozitiv cu scaler raportează
ce poate **întinde scaler-ul**, nu ce livrează sursa: `vivid` oferă 16x16 – 16384x8640 dintr-o sursă
de 720x576. A cere maximul acolo nu e „rezoluție mai mare", e 720x576 mărit până la 283 MB pe cadru,
măsurat: 20,5 fps față de 25,6.

V4L2 răspunde separat la întrebarea corectă — `VIDIOC_G_SELECTION` cu `CROP_BOUNDS` dă dreptunghiul
sursei, și distinge cele trei intrări `vivid` (720x576, 720x576, 1280x720) acolo unde
`ENUM_FRAMESIZES` raportează același interval pentru toate. Commit rescris: default = nativ, cu
revenire la maxim pentru dispozitivele fără API-ul de selecție. `facetimehd` nu-l implementează, deci
dă tot 1296x736 — **toate măsurătorile de pe MacBook rămân valabile**.

Două rute eliminate prin măsurătoare, ca să nu se mai reia: intervalele de cadru nu pot mărgini nimic
(`vivid` pretinde 25 fps la orice dimensiune, inclusiv la maxim), iar `VIDIOC_G_FMT` e definitiv mort
— formatul e stare globală pe dispozitiv care supraviețuiește lui close/open, deci orice proces
anterior o otrăvește.

**#4797 reprodus cu un encoder adevărat**, după două modele greșite pe care le-am măsurat și
aruncat — amândouă merită știute de oricine încearcă să reproducă:

* un element care **convertește** între sursă și consumator face defectul **imposibil**
  (`videoconvert` eliberează bufferul din pool imediat, nici măcar partajarea forțată nu blochează);
* un consumator **doar lent** nu ajunge — sursa se auto-reglează la ritmul lui.

Mecanismul e „are nevoie de N cadre înainte să elibereze primul, cu N > pool", adică `rc-lookahead`.
Pe camera reală cu pool de 16: stock se oprește **fix la 16 cadre**, patch-ul duce pipeline-ul de la
**0 la 38 de cadre codate**.

**!2935 curat sub sanitizer.** ASAN + UBSAN, zero rapoarte, cu control pozitiv verificat. Fără
scurgeri (528 de octeți diferență față de nepatchat, toate în contexte eliberate la ieșire). Soak de
10 minute: 2617 cadre copiate, RSS plat la 49 kB.

**Blocajul lovește 1.6.8**, seria lansată curentă, **cu configurația implicită** — pool 4, consumator
care ține 4, mort în 0,79 s; 50 de cadre cu patch-ul. `!2941` și `!2935` se aplică prin cherry-pick
curat pe 1.6, în ordinea aia. Până acum descrierea spunea doar că patch-ul *se aplică* pe 1.6.8.

**Totul rula deja pe DMA-BUF** — `uvcvideo` suportă `EXPBUF` și alocatorul văzut de client e
`dmabufallocator0`. Ramura „DMA-BUF necopiabil" nu se poate obține de la o cameră v4l2 (plugin-ul
pune întotdeauna `MAPPABLE`), deci a fost verificată prin injecție de defect: patch-ul refuză să
copieze și cade înapoi pe comportamentul de bază, fără crăpătură.

**#4174/#4863 au acum un reproducător.** Ții **un** buffer și îi recalculezi amprenta: conținutul se
schimbă sub tine, cu control pozitiv (copiere → niciodată) și cu aritmetica `pool / rată de cadre`
care se potrivește. Ambele fire erau argumentate exclusiv din citit cod, de doi ani respectiv unul.

**Publicat prin editare, nu prin postări noi** — la cererea explicită: descrierile celor trei MR-uri
rescrise în loc (!2935 s-a și **scurtat**, 9681 → 7688 caractere), titlul lui !2950 aliniat la
commit, și răspunsul meu către `pobrn` **editat** ca să spună că măsurătoarea i-a dat lui dreptate.
Verificat după: numărul de comentarii neschimbat peste tot.

### 3.2e 🔵 17 august — cele trei defecte „ale altora", triate

Din cele trei observate pe 16 august, **unul s-a dovedit al meu**:

* **`pipewiresrc` cu caps ANY nu negociază** — **RETRAS**, nu e defect. Caps ANY merge pe master pe
  ambele camere reale (UVC pe Lenovo, `facetimehd` pe MacBook). Eșua doar împotriva unui nod
  `vivid` declarat de mine prin `context.objects`, care n-are proprietățile unuia creat de monitor.
  O notă veche din `repro.py` susținea că pe master e stricat; era nesusținută și am corectat-o la
  sursă.
* **WirePlumber nu leagă `vivid`** — **al lor**, izolat prin schimbarea fiecărei variabile separat
  și raportat ca [wireplumber #986](https://gitlab.freedesktop.org/pipewire/wireplumber/-/work_items/986).
* **`update_controls` → `-EINVAL` pe `vivid`** — ~~rămâne neraportat, e zgomot în log, cu efect
  practic aproape nul~~. **Greșit, corectat pe 17 aug seara:** este exact cauza lui #986. Vezi
  [3.2h](#32h--17-august-seara--986-cauza-găsită-și-în-alt-loc-decât-credeau-toți). Lecția:
  „zgomot în log" a fost o presupunere, nu o măsurătoare — n-am urmărit niciodată unde ajunge
  acel `-EINVAL`.

Recitirea raportului înainte de postare a prins ceva ce merită reținut: reproducerea scrisă inițial
**nu reproducea** — rulată exact așa cum era scrisă, clientul reușea, fiindcă orice altă cameră
funcțională maschează complet defectul. Condiția lipsă („`vivid` să fie singura cameră") e acum
îngroșată în raport.

Rămas nefăcut din plan: nimic — kernelul de debug cu KASAN/lockdep e făcut (secțiunea 3.2f).
`netconsole` (secțiunea 2) e pe jumătate: receptorul merge, emițătorul pornește, dar rămâne de
verificat dacă transmisia rară trece.

### 3.2g 🔵 17 august — verificare pe stivă curată, și curățenie în ce am trimis

Întrebare pusă direct: *defectele chiar se reproduc, sau le-am dedus din banc — care ar putea fi el
problema?* Întemeiată, fiindcă exact în ziua precedentă „caps ANY" se dovedise a fi tocmai așa ceva.

**Regula impusă: niciun cod construit local, niciun daemon privat, nicio variabilă de mediu.** Doar
pachete de distribuție, în sesiunea reală, cu mediul curățat explicit și cu plugin-ul GStreamer
verificat de fiecare dată că vine din `/usr`. Două stive independente: Debian + PipeWire 1.6.8 +
WirePlumber 0.5.15, și Ubuntu + PipeWire 1.0.5 + WirePlumber 0.4.17.

| MR | ce susține | ce a ieșit pe stivă curată |
|---|---|---|
| !2935 | fluxul moare când consumatorul ține tot pool-ul | 1/2/3 ținute → 145 cadre; **4 ținute → 4 cadre, mort la t=1,29 s** |
| !2950 | clientul fără preferință primește minimul | `facetimehd` 320x240–1296x736 → **320x240**; `vivid` 16x16–16384x8640 → **16x16** |
| !2951 | renegociere inutilă care demontează fluxul | 3 pauze × ~1,30 s pe 1.6.8, 3 × ~0,73 s pe 1.0.5, caps-urile sursei neschimbate |

Pentru !2951 și **mecanismul**, nu doar simptomul: `GST_DEBUG=pipewiresrc:4` pe binarul din
distribuție arată `gst_pipewire_src_negotiate: set format` de trei ori în plus, de fiecare dată cu
exact același format, iar „Skipping renegotiation" nu apare niciodată.

**Toate trei se reproduc fără niciun cod de-al nostru. Niciunul nu poate fi pus pe seama bancului.**
Detaliile în `pipewire-5363/results/VERIFICARE-STIVA-CURATA.md`.

⚠️ **Capcană găsită tot aici.** Prima rulare a lui !2951 pe 1.0.5 a fost cu `vivid` și a arătat
**zero pauze** — era gata să raportez „nu se reproduce pe 1.0.5". Schimbasem însă două variabile
deodată, versiunea și camera. Reluat pe aceeași stivă cu camera reală: trei pauze. `vivid` e driver
virtual, `STREAMON` la el e instantaneu, deci remontarea fluxului nu costă nimic măsurabil.
**Defectul e prezent, costul nu se vede** — cine încearcă să reproducă pe un dispozitiv virtual va
zice „nu reproduc", și va avea dreptate despre simptom, greșit despre defect.

**Curățenie în cele trei MR-uri**, toată prin editarea primului post, zero postări noi:

* scoase liniile de tipul „*Two commits, +66/−5, on …*" din toate trei — se văd în GitLab deasupra
  descrierii, iar repetate în text nu fac decât să rămână în urmă. Chiar rămăseseră: `+36/−4` era
  vechi după rescrierea patch-ului.
* corectate **mesajele de commit**, care intră permanent în istoric: citatul greșit al lui
  `wtaymans` și referința nesusținută `#5190` din !2935, plus formularea din !2951 care sugera că
  defectul cere o sursă cu intervale.

### 3.2f 🔵 Kernel de depanare pe Lenovo — KASAN, lockdep, KFENCE

> **Refăcut pe 24 septembrie 2026: `7.2.7-kasan`.** `7.2.5-kasan` a fost șters complet (kernel, initrd,
> `System.map`, config și cele 986 MB de module), iar în locul lui a fost compilat **7.2.7** (stable,
> lansat 21 sep, sha256 verificat față de kernel.org), cu **același config** — toate opțiunile de
> depanare verificate una câte una după `olddefconfig`. Compilare 72 de minute pe 4 nuclee, 139 de
> module, zero erori.
>
> **Ordinea din GRUB, reparată definitiv.** Intrarea de sus „Ubuntu" arăta mereu spre kernelul cu
> versiunea cea mai mare, adică spre cel de depanare (7.2.x > 7.0.0); de aceea `GRUB_DEFAULT` fusese
> pinuit pe `7.0.0-31`, care între timp nici nu mai era kernelul Ubuntu cel nou. Acum kernelul de
> depanare stă în **`/boot/kasan/`**, în afara zonei pe care GRUB o scanează automat, deci lista
> generată conține numai kerneluri Ubuntu, iar `GRUB_DEFAULT=0` pornește mereu **cel mai nou kernel
> Ubuntu** — inclusiv după viitoarele actualizări. Cel de depanare rămâne selectabil din intrarea
> `DEPANARE: Linux 7.2.7-kasan + ramoops + log verbos`. Verificat în `grub.cfg`: intrarea implicită
> pornește `/boot/vmlinuz-7.0.0-34-generic`, o singură intrare DEPANARE, zero referințe la 7.2.5.
>
> **Capcană plătită aici:** copia de siguranță a lui `40_custom` lăsată în `/etc/grub.d/` a fost
> **executată** de `grub-mkconfig` (orice fișier executabil de acolo rulează), deci a generat a doua
> oară intrarea veche. Copiile se țin în afara directorului.
>
> **Probat pe hardware în aceeași seară, trei porniri:** implicit → `7.0.0-34-generic` (209 s);
> `grub-reboot "DEPANARE: …"` → `7.2.7-kasan` (164 s); implicit, fără să cer nimic → iar
> `7.0.0-34-generic`, cu `next_entry=` gol în grubenv, deci one-shot-ul nu rămâne lipit. Pe kernelul
> de depanare: KASAN inițializat, `/proc/lockdep` 16035 de linii, pstore + ramoops montate, 6650 MB
> memorie utilizabilă față de 7799. `KFENCE` e compilat dar oprit (`sample_interval=0`), se pornește
> la nevoie cu `kfence.sample_interval=100`.
>
> **Instrumentul validat, nu doar compilat:** `kasantest.ko` rămăsese cu vermagic 7.2.5 (nu s-ar fi
> încărcat). Reconstruit și **încărcat** pe 7.2.7-kasan → `BUG: KASAN: slab-out-of-bounds in
> kasantest_init`. Detectorul chiar raportează pe acest build.
>
> **Atenție la numerotare:** pe kernelul de depanare `CONFIG_VIDEO_VIVID=y` ocupă `/dev/video0..3`, deci
> webcam-ul UVC ajunge la **`/dev/video4`** (pe kernelul Ubuntu e `/dev/video0`). Scripturile de banc
> iau nodul după nume, nu după număr.
>
> Cele două avertismente de boot (DMA-debug i915, lockdep nouveau/ttm) reapar identic pe 7.2.7 și sunt
> aceleași consemnate în august — străine de camera noastră.
>
> DKMS: intrarea moartă `v4l2loopback/0.15.3, 7.2.5-kasan` scoasă; v4l2loopback e construit și pentru
> `7.2.7-kasan`.
>
> **Pornire curățată (24 sep):** userspace **124 s → 79 s**, SSH utilizabil de la **93 s → ~70 s**.
> Dezactivate, nu dezinstalate: `e2scrub_reap`+timer, `apport`, `blueman-mechanism`, `ModemManager`,
> `cups`+`cups-browsed`, `avahi-daemon`, `networkd-dispatcher` (dispecer pentru `systemd-networkd`, care
> e oprit — rețeaua o ține NetworkManager) și `apache2` (zero cereri din 22 iunie). Bluetooth lăsat
> pornit: are mouse-ul `MX Anywhere 2S` împerecheat. Ce a rămas e structural (squashfs-urile snapurilor,
> profilele AppArmor ale celor 5 snapuri de desktop ≈ 57 s în snapd). Măsurătorile în JURNAL §31.2.
>
> **Netconsole merge în ambele sensuri** (dovedit: raportul KASAN de pe Lenovo a ajuns pe MacBook la
> 07:47:59). Reparate două goluri de persistență: `loginctl enable-linger vik` pe MacBook (receptorul e
> unitate de utilizator și murea fără sesiune) și rotirea la miezul nopții în `netconsole-asculta`
> (scria în fișierul zilei trecute). Adăugat `/etc/logrotate.d/netconsole` pe Lenovo.
>
> Versiunea din septembrie, pentru context. **Refăcut pe 12 septembrie 2026:** `7.1.8-kasan` a fost șters și înlocuit cu **`7.2.5-kasan`**
> (stable, lansat 11 sep, sha256 verificat față de kernel.org), cu aceleași opțiuni plus altele
> noi: `KASAN_INLINE`, `KASAN_VMALLOC` (tampoanele `vivid` sunt vmalloc, deci erau **invizibile**
> pentru KASAN), injecție de erori, `netconsole`, `pstore-ram`, `usbmon`, `VIDEO_ADV_DEBUG`, BTF,
> trasoare de latență, `DPM_WATCHDOG`, `BRCMDBG`, stivă Bluetooth cu controler HCI virtual, plus
> USB storage / exFAT / NTFS3 / overlayfs care lipseau. `GRUB_DEFAULT` e acum pinuit pe
> **`7.0.0-31-generic`**. Lista completă a capacităților și comenzile de pornire:
> `pipewire-5363/JURNAL.md` §5.6–5.8. Măsurat: boot 2 min 44 s față de 1 min 41 s, RAM vizibilă
> 6654 MB față de 7799.

Versiunea din august, pentru context: compilat mainline **7.1.8** (aceeași versiune cu MacBook-ul)
cu `KASAN`, `PROVE_LOCKING`, `DEBUG_VM`, `DEBUG_LIST`, `DEBUG_ATOMIC_SLEEP` și
`KFENCE_NUM_OBJECTS=16383`. Instalat ca `7.1.8-kasan`, **nu** implicit — `GRUB_DEFAULT` era fixat
explicit pe `7.0.0-28-generic`, fiindcă intrarea „Ubuntu" din GRUB alege mereu cel mai recent
kernel, adică ar fi ales tăcut pe cel de 2–5× mai lent și ar fi falsificat orice măsurătoare.

**Rezultat pe căile noastre: zero rapoarte.** Stres v4l2 pe camera reală, pe `vivid` inclusiv
alocări de 3840x2160, plus sarcina PipeWire completă. Ambele detectoare au control pozitiv verificat:
o depășire de redzone (`slub_debug`) și o **citire** în afara limitelor (`KASAN`), amândouă
raportate corect.

Singurul lucru găsit e un impas potențial AB-BA în `nouveau`, la suspendarea automată a GPU-ului —
dar e [cunoscut din 2021](https://gitlab.freedesktop.org/drm/nouveau/-/issues/101), aceeași pereche
de mutex-uri, și n-are legătură cu camera. *(Reapărut identic pe `7.2.5-kasan` la 12 sep;
`nouveau#101` e tot deschis, verificat prin API. „N-are legătură cu camera" rămâne valabil —
dacă are legătură cu **afișajul** e altă întrebare, încă deschisă: vezi `JURNAL.md` §7.3.)*

**Nou pe `7.2.5-kasan`, fiindcă `DMA_API_DEBUG` a fost activat pentru prima dată:** `i915`
eliberează memorie DMA cu alte atribute decât cele cu care a mapat-o
(`mapped with 0x130` / `unmapped with 0x0`), cu `WARNING` în `kernel/dma/debug.c:1091`.

⚠️ **Kernelul Ubuntu are deja `KFENCE` compilat, dar e inutil fără rebuild:** pool-ul de 255 de
obiecte se umple la boot cu alocări de lungă durată, și de atunci refuză tăcut orice eșantion — în
prima fază a arătat `skipped allocations (capacity): 121648` și **zero** eșantioane reale. Verifică
întotdeauna acel contor înainte să crezi un „zero bug-uri".

### 3.3 🔵 Driver — 20 PR-uri integrate, #356 în Draft

**Verificat pe 8 octombrie 2026:** toate PR-urile noastre de dinainte de #356 sunt integrate.
Cele șapte care mai erau deschise pe 29 sep au intrat pe **5 oct**. Lista completă, datele,
commit-urile și comentariile întreținătorului sunt în [secțiunea 0.1](#01-rapoarte-trimise-upstream--tablou).

[#356](https://github.com/patjak/facetimehd/pull/356) rămâne **Draft**, fără comentarii sau review-uri.
[#355](https://github.com/patjak/facetimehd/pull/355), al lui pschatzmann, rămâne deschis upstream
și este inclus în forkul nostru; tratează regresia USERPTR introdusă de #333. Integrarea PR-urilor
nu constituie un test nou pe hardware și nu repară implicit defectele de ordine investigate separat.

<details>
<summary>Istoric — primele șapte PR-uri și configurația din august 2026</summary>

> Text anterior, păstrat ca istoric. Stările PR-urilor și ale driverului instalat descrise aici
> sunt cele de atunci; starea curentă a contribuțiilor este cea de mai sus.

**Pe 25 august `patjak` a integrat #328 și #330.** Restul de cinci sunt deschise și verificate
că se aplică și toate împreună, fără conflict, pe `master`-ul de azi (`54fb8f2`); vezi
[3.3j](#33j--25-august--patjak-a-integrat-primele-două-pr-uri-cinci-rămân) și
[3.3a](#33a--17-august--fiecare-patch-verificat-prin-măsurătoare).

| PR | Ce repară |
|---|---|
| [#328](https://github.com/patjak/facetimehd/pull/328) | ✅ **în master** `fad52fa07` (25 aug) — `break` lipsă la AWB, `FTHD_BUFFERS` în loc de literalul 4, `mdelay`→`msleep` (o secundă de CPU ars la fiecare STREAMON) |
| [#329](https://github.com/patjak/facetimehd/pull/329) | controalele erau aruncate la fiecare STREAMON; `ALIGN(width, 7)` — nu e putere a lui doi, deci era pur și simplu stricat |
| [#330](https://github.com/patjak/facetimehd/pull/330) | ✅ **în master** `b7bddfe9b` (25 aug) — `cmd.y2` scris de două ori, `cmd.y1` niciodată, în comanda de decupare. *Rescrierea decupajului centrat a rămas deoparte, `n-330b`, netrimisă* |
| [#331](https://github.com/patjak/facetimehd/pull/331) | `ENUM_FRAMESIZES` raportează intervalul real, nu o singură dimensiune |
| [#332](https://github.com/patjak/facetimehd/pull/332) | un singur timeout de firmware lăsa camera fără buffere până la reîncărcarea modulului |
| [#333](https://github.com/patjak/facetimehd/pull/333) | **coruperea de memorie**: până la 4095 de octeți scriși *înaintea* bufferului, când acesta nu începe pe graniță de pagină |

| [#334](https://github.com/patjak/facetimehd/pull/334) | așteptarea AE de la fiecare STREAMON: 1000 ms → 200 ms, plus `mdelay`→`msleep` *(comitul mutat aici din #328 pe 23 aug, deci n-a intrat cu #328)* |

Driverul instalat pe mașină e **exact** suma lor *(verificat prin `diff -rq` pe 8 aug)*, construit
pentru ambele kerneluri. Scriptul de instalare/revenire e local, în
`pipewire-5363/camera-fix/install-pr333.sh` (nu e publicat — vezi nota din [secțiunea 3.2](#32--pipewire--treisprezece-patch-uri-acceptate-unul-în-review)).

</details>

### 3.3a 🔵 17 august — fiecare patch verificat prin măsurătoare

Aceeași întrebare ca la PipeWire: patch-urile chiar repară ce pretind, sau am dedus pe alocuri?

**Metoda:** șapte module compilate din git, fiecare din HEAD-ul exact al PR-ului său, peste un master
**verificat că e chiar `364b1c6`** și că nu conține patch-urile noastre. Md5-uri distincte, tipărite
înainte de fiecare măsurătoare, `insmod` cu cale explicită, variantele alternate.

| PR | master | cu patch-ul |
|---|---|---|
| #328 | 1198 ms, **1130 ms CPU ars (94% dintr-un nucleu)** | 1231 ms, **50 ms CPU (4%)** |
| #329 `TRY_FMT(321)` | **321** — nealiniat, trece neatins | **328** |
| #329 luminozitate 128→255 | 14,4 → **14,0** (niciun efect) | 14,5 → **141,0** |
| #330 | colț **0,996** / centrat −0,028 | colț −0,070 / centrat **0,996** |
| #331 | `Discrete 1296x736`, Scaling **FAIL** | `Stepwise 320x240–1296x736 step 8/1`, Scaling **OK** |
| #333 | **8176** linii „scris înaintea bufferului" | **0** |
| #334 | 1198 / 1231 ms | **463 / 461 ms** |

Fiecare repetare confirmă; la #330 corelațiile se inversează complet. Detalii în
`pipewire-5363/results/VERIFICARE-FACETIMEHD.md`.

**#332 nu se poate testa** — cere un timeout de firmware, care nu se declanșează la comandă. Rămâne
verificat doar prin recitire de cod.

**Ce am corectat:** #328 avea în corpul PR-ului o justificare greșită pentru `break` — spunea că
devine capcană „*as soon as anything calls `s_ctrl` for every control*". Fals: cazul cade în
`default: break;`, identic cu un `break;`, indiferent câte apeluri se fac. Mesajul commit-ului
spunea de la început formularea corectă, deci istoricul era curat; corectat doar corpul, prin
editare.

⚠️ **Două capcane, ambele ale mele.** Arborele `fthd-master-src` din cache **avea deja patch-urile
noastre**, deci orice verificare pe el ar fi fost fără valoare. Și prima serie de compilări a
etichetat drept „master" un arbore aflat de fapt la `a9c99dd` — master cu toate PR-urile — fiindcă
`checkout` eșuase tăcut peste un index murdar. Prinsă doar pentru că tipăream hash-ul fiecărui build;
altfel aș fi comparat master cu master și aș fi raportat că patch-urile n-au niciun efect.

**Precizie de spus:** proba mea măsoară `STREAMON` plus un cadru plus pornirea procesului, nu
`STREAMON` singur ca tabelul din #334 — aceeași direcție și mărime, dar nu aceeași măsurătoare.

### 3.3b 🔵 Cele șapte împreună — și o declarație lipsă găsită astfel

Fiecare patch fusese verificat separat; asta verifică ce ar lua efectiv un întreținător.

| | master curat | toate cele șapte |
|---|---|---|
| `framesizes` | `Discrete 1296x736` | `Stepwise 320x240–1296x736 step 8/1` |
| `TRY_FMT(321)` | **321** | **328** |
| STREAMON | 1222 ms, **1040 ms CPU (85%)** | **496 ms**, 20 ms CPU (4%) |
| luminozitate 128→255 | 53,1 → **51,8** (niciun efect) | 53,7 → **180,6** |
| decupare | **COLȚ STÂNGA-SUS** | **CENTRAT** |
| scrieri înaintea bufferului | **8176** | **0** |
| `v4l2-compliance` | 51 reușite, **6 eșecuri** | 52 reușite, **5 eșecuri** |
| captură 1296x736 | 30/30 cadre | 30/30 cadre |

Toate efectele apar simultan, niciun patch nu-l anulează pe altul, iar `v4l2-compliance` **scade** de
la 6 eșecuri la 5 — deci setul nu introduce regresii, ci repară un test în plus.

⚠️ **Ce a scos la iveală runda asta, și e cel mai important lucru din ea:** prima coloană arată că
`facetimehd` de pe `patjak/master` raportează **o singură dimensiune discretă**. Intervalul vine din
**#331, un patch de-al nostru încă în review acolo**. Adică toate cifrele despre `facetimehd` din
descrierea lui **!2950** depindeau de un driver modificat local, iar un recenzent PipeWire cu un
MacBook și driverul publicat **n-ar fi reprodus nimic** — și ar fi închis MR-ul ca nereproductibil.

!2951 declara deja asta („*by reverting one commit in its driver*"); !2950 nu. Corectat prin editarea
descrierii, cu trimitere la #331 și cu precizarea că `vivid` nu cere nimic, fiind în arborele
kernelului. **Piciorul solid al lui !2950 rămâne `vivid`**, nu `facetimehd`.

**Trei defecte în scriptul de test**, toate de aceeași formă — verificate într-un mod care nu putea
găsi defectul: variabilă neinițializată sub `set -u`, funcție care returna starea lui `tee` în loc de
a lui `insmod`, și `fs.protected_regular=2` care împiedică root-ul să scrie fișiere din `/tmp` lăsate
de o rulare anterioară ca utilizator. `bash -n` nu execută nimic, iar o rulare ca utilizator nu poate
găsi o problemă care apare doar sub root.

### 3.3d 🔵 23 august — verificare live: nimic nou nicăieri, în afară de un RESEND în `linux-media`

Trecere prin tot ce e deschis, la cerere. **Zero mișcare** peste tot unde așteptam:

| Loc | Stare la 23 aug | Ultima mișcare |
|---|---|---|
| facetimehd `#328`…`#334` | toate `OPEN`, zero review-uri, zero comentarii noi | ultimul comentariu străin: `patjak`, **17 aug** |
| facetimehd master | `364b1c6` | **30 iunie** |
| pipewire `!2935 !2950 !2951 !2954 !2963 !2964 !2965` | toate `opened`, `mergeable`, CI **verde** pe toate șapte, zero conflicte, zero reviewer/assignee | ultima notă străină: `pobrn` pe !2950, **15 aug** |
| 👍-uri | `rmader` pe !2950, !2954, !2964 — **aceleași trei**, niciunul nou | 22 aug 16:45 |
| **aprobări** | **`pobrn` a aprobat !2954 și !2964** — găsit abia la a doua trecere | 22 aug 17:34 / 17:45 |
| pipewire master / wireplumber master | `f03a55d7` / `8cf44a43` — neschimbate față de verificarea de ieri | 21 / 20 aug |
| `pipewire#5431` (fostul `wireplumber#986`) | **închis 24 aug**, 4 note *(era „deschis, 5 note" — verificat prin API pe 12 sep)* | `pobrn`, **18 aug** |
| `pipewire#5363` | deschis, 3 note | 15 aug |
| `snapshot#367` / `!464` | **#367 închis de noi pe 8 sep**, după ce reparația a intrat în PipeWire; `!464` încă deschis *(verificat 13 sep)* | 10 / 8 aug |
| notificări GitHub, todo-uri GitLab | **zero** amândouă | — |
| comentarii inline de review pe cele 7 PR | **zero** (verificat separat de comentariile de pe fir) | — |
| `patjak/facetimehd` branch `development` | `45f6e62b5`, divergent, **ultimul comit oct. 2024** | 2024 |
| release `0.7.0.3` | publicat **19 aug**, dar pe `364b1c66` — **același cod din 30 iunie**, doar eticheta | 19 aug |

**A doua trecere a găsit ce prima ratase: două aprobări.** `pobrn` a apăsat *Approve* pe **!2954**
(22 aug 17:45) și pe **!2964** (17:34). Nu apar nici ca 👍, nici ca notă, deci nici `upvotes`, nici
`user_notes_count` nu se mișcă — singurul loc unde se văd e nota de sistem sau
`/merge_requests/:id/approvals`. Le luasem drept propria noastră activitate, fiindcă sunt exact
`updated_at`-ul acelor două MR-uri.

Ce înseamnă și ce nu: `pobrn` e **Developer** în proiect, nu Owner (aceia sunt `wtaymans`, `gkiagia`,
`arun`, `whot`, `julian`; plus `tom.wagner` Maintainer), iar proiectul are `approvals_required: None`
— deci aprobarea **nu declanșează** niciun merge, e un semnal de la cineva care a citit codul. Dar e
primul semnal de genul ăsta pe MR-urile astea, și vine chiar de la omul care a pus întrebările pe
!2950 și a propus forma comitului din !2954. Cele două aprobate sunt și cele două cu 👍 de la
`rmader`, deci fiecare are acum două semnale independente.

**A treia trecere a găsit mai mult decât aprobările: un triaj complet.** `pobrn` a pus **etichete pe
toate cele șapte** MR-uri, iar pe cele patru noi le-a luat la rând aseară, în douăsprezece minute:

	17:33:02  !2964  + v4l2
	17:34:51  !2964  aprobat
	17:35:10  !2965  + gstreamer
	17:35:15  !2963  + v4l2
	17:35:20  !2954  + v4l2
	17:45:47  !2954  aprobat

Adică s-a uitat la **toate patru**, le-a clasificat pe toate patru, și a aprobat **două** — !2964 și
!2954. Pe !2963 și !2965 **nu** a apăsat aprobare, deși le-a etichetat. Nu e tăcere: e o alegere.
(!2963 e chiar comitul pentru care el propusese altă formă în `pipewire#5431`.)

**Și un lucru de decis: pe !2950 sunt două fire nerezolvate**, amândouă întrebările lui `pobrn` din
15 aug. Le-am răspuns în fir, dar niciunul nu e marcat rezolvat — deci în coada oricui triază, !2950
apare cu „2 unresolved threads", exact semnul care ține un MR nedeschis. Ca autori **putem** să le
rezolvăm noi; nu s-a făcut nimic fără cerere.

**Postat pe firul 1 al lui !2950 — prin editare, nu prin postare nouă.** Verificat înainte: nota
separată din 22 aug *spunea deja* „Now !2965, generalised rather than special-cased to size, as you
suggested", deci un comentariu nou ar fi fost o dublură. Ce lipsea în **fir** era altceva: răspunsul
meu din 15 aug descria fixarea ca și cum `pipewiresrc` ar fixa, ceea ce măsurătoarea de pe 22 aug
infirmase (`gst_pipewire_src_negotiate()` nu fixează niciodată, trimite caps-urile ca filtru și
serverul alege) — și întrebarea cu care îl lăsasem („extinzi aici sau faci follow-up?") rămăsese
formal fără răspuns în locul unde o pusese el.

Editată **nota 3617142** (a mea, din 15 aug), adăugat un paragraf marcat *(Edited 23 August)* cu
ambele: corectarea mecanismului și faptul că am ales prima variantă, în !2965. Verificat după:
`user_notes_count` **6 → 6**, firul tot cu **3** note, `updated_at` al notei 23 aug 13:50. Zero
postări adăugate.

**Aceeași verificare amănunțită și pe cele șapte PR-uri de facetimehd.** Nu doar contoare, ci tot ce
are GitHub echivalent cu ce am găsit pe GitLab:

| Verificat | Rezultat |
|---|---|
| review-uri, recenzenți ceruți, `reviewDecision` | **zero** pe toate șapte |
| fire de review nerezolvate (GraphQL `reviewThreads`) | **zero** — spre deosebire de !2950, unde sunt două |
| comentarii inline pe diff | **zero** |
| etichete, asignați, milestone, blocare | **niciuna**, pe niciunul |
| reacții (corp de PR și fiecare comentariu) | **zero**, inclusiv pe cele două ale lui `patjak` |
| cross-referințe | **toate ale noastre** — nimeni din afară n-a legat vreun PR de nimic |
| CI | depozitul **nu are niciun workflow** (`total_count: 0`), deci `status=pending` nu înseamnă „picat", ci „nu există CI" |
| `mergeable` / `mergeable_state` | `true` / `clean` pe toate șapte |
| baza | toate pe `364b1c663` = masterul curent, niciunul în urmă |

**Afirmațiile publice, reverificate prin execuție, nu prin citire:**

* fiecare PR se îmbină singur în master: **7/7 OK**;
* `#328` + `#334` **intră în conflict în ambele ordini**, în `fthd_isp.c` — exact cum scrie harta
  seriei; linia e chiar cea citată: `mdelay(1000)` → `msleep(1000)` (#328) → `msleep(200)` (#334);
* `545cb18` (22 mai 2020, *„Revert to discrete frame sizes and frame intervals"*) chiar scotea
  `step_width = 8; step_height = 1;`, iar comitul 2 al lui #331 le pune **exact pe acelea** înapoi;
* descrierile publicate sunt **identice** cu `descrieri/final/NNN.md` (diferă doar prin rândul gol
  final adăugat de GitHub);
* randarea pe pagină, luată cu `body_html`: tabelul hărții **se randează** pe toate șapte (1 tabel,
  8 rânduri), toate referințele `#NNN` devin linkuri, zero titluri accidentale, zero markdown brut.
  *(Prima citire, prin `POST /markdown`, raportase „0 tabele" — artefact al acelui endpoint, nu al
  descrierii; `body_html` e sursa de adevăr.)*
* cele trei scripturi de verificare, rulate din nou pe textul de acum: **0 citate de cod inexistente**,
  **0 simboluri inexistente**, **42 de cifre confruntate cu datele brute, 0 nepotriviri**;
* zero `Co-Authored-By`, zero `(cherry picked from …)`, `Signed-off-by` pe **fiecare** comit.

**Un lucru găsit și reparat, în evidența noastră, nu upstream.** `patches/pr-live/` era **exportat la
12:34**, iar rescrierea finală a mesajelor de comit s-a făcut la **13:19** — deci exportul local era
cu o rundă în urmă: la 5 din 7 mesajele diferă, cel publicat fiind cel **scurt** (#333: 385 de
cuvinte publicat față de 945 în exportul vechi). Codul era identic peste tot (`patch-id` identic
7/7), deci nimic greșit sus; dar o comparație viitoare „publicat == testat" ar fi dat fals alarmă,
exact capcana notată pentru worktree-ul `fthd-crop`. Reexportat din capetele live; acum **7/7 cod
identic și mesaje identice**.

Și patch-ul ținut deoparte e în continuare valid: `n-330b` se aplică curat pe master **și** peste
#330, `2 files changed, 47 insertions(+), 20 deletions(-)` — cifra din `CITESTE.md`, neschimbată.

### Duplicatul scos din #328 — 23 august

Găsit la analiza ordinii: comitul `isp: sleep instead of spinning for a second while AE settles`
exista în **amândouă** PR-urile, #328 și #334, cu **același `patch-id` `ea9a0ad56562`**. Aceeași
modificare, două SHA-uri. De asta se ciocneau — nu fiindcă una ar depinde de cealaltă.

Matricea completă 7×7, îmbinare efectivă în ambele sensuri, arăta o singură coliziune: #328↔#334.
Toate celelalte 20 de perechi, în orice ordine, curat.

**Făcut, cu acordul lui vik:** comitul scos din #328, rămâne doar în #334. Ramura
`cleanup-buffer-count-and-sleep` force-push-uită cu `--force-with-lease` (849cbf7 → 6a1b5f2).

| După | Verificat live |
|---|---|
| #328 | 2 comituri, `+3/-3`, un fișier, titlu nou: *„Two small cleanups: missing break and a hardcoded buffer count"* |
| conflictul | **dispărut în ambele sensuri**; linia finală rămâne `msleep(200)` |
| toate șapte împreună | zero conflicte în **ambele ordini**, rezultat identic: `3 files changed, 62 insertions(+), 22 deletions(-)` |
| compilare | #328 singur: 0 avertismente. Toate șapte împreună: 0 avertismente |
| descrieri | toate 7 actualizate — rândul din hartă, excepția scoasă (`two exceptions` → `one exception`), plus nota din #328 care spune de ce s-a micșorat |
| verificare text | `change the same line` 0/7, `two exceptions` 0/7, `one exception` 7/7, `two small cleanups` 7/7; publicat == fișier local 7/7 |
| randare | tabel prezent pe toate 7, 8 rânduri, zero markdown brut |
| scripturi | citate 7/7, simboluri 7/7, cifre **30/30** |
| comentarii | neschimbate: #328 la 3, #331 la 1, restul 0; zero recenzii, zero inline — **nicio postare adăugată** |

`verifica-cifre.py` a semnalat 9 nepotriviri la prima rulare: cerea ca #328 să conțină în continuare
tabelul de timpi al comitului `msleep`. Corect — tabelul a plecat odată cu comitul. Scriptul verifică
acum cifrele alea doar în #334, singurul care le mai afirmă; #334 le conține pe toate șapte
(1077/988/990/991/1088/1102/1119), iar #328 nu mai afirmă niciun timp.

Efectul practic: **harta seriei nu mai are nicio excepție de ordine.** Rămâne o singură rezervă, cea
de conținut — comitul 2 al lui #331, care nu trebuie luat încă.

### Verificare independentă, clonă nouă — 23 august

Cerută de vik: descărcat tot de pe GitHub într-o clonă **proaspătă**, fără nimic local, și compilat.

| Ce | Rezultat |
|---|---|
| clonă nouă + cele 7 capete aduse din `pull/N/head` | toate pe `364b1c6`, comituri 2/1/1/2/1/2/2 |
| compilare master (reper) | 0 avertismente, modul 3 969 528 |
| compilare fiecare PR singur | **7/7 la 0 avertismente, 0 erori** |
| compilare toate șapte împreună | `3 files changed, 62 insertions(+), 22 deletions(-)`, 0 avertismente |
| `W=1` (avertismente suplimentare) | masterul are **2 ale lui** (`format-truncation` în `fthd_isp.c:663`, `unused-but-set` în `fthd_drv.c:134`); niciunul din cele 7 patch-uri nu adaugă sau scoate vreunul — **NOI=0 peste tot** |
| matricea 7×7 | 42 de perechi, **0 conflicte**; trei ordini diferite → același rezultat |
| `modinfo` | `license GPL`, alias `pci:v000014E4d00001570`, `vermagic 7.1.8+deb14.1-amd64` — corect |

**`checkpatch.pl`** (extras din `linux-source-7.1`, kernelul n-are `scripts/checkpatch.pl` în headers):
1 ERROR și câteva WARNING. Verificate **linie cu linie**, toate trei sunt **stilul existent al lui
patjak**, pe care patch-urile noastre îl păstrează:

* `#333` ERROR `space required before '('` → linia `for(i = 0; ...` e **a lui**; noi doar i-am adăugat
  ` {`. `for(` fără spațiu apare peste tot în fișier;
* `#332` `suspect code indent` → indentarea amestecată tab+4 spații e **a lui**, o păstrăm identic;
* `#334` `Block comments use a trailing */` → fișierele lui au **6** comentarii în exact stilul ăsta,
  unul chiar lângă linia noastră (`fthd_isp.c:1151`).

Concluzia: a le „repara" ar însemna diff zgomotos care amestecă preocupări. Pentru copia din kernel
problema se rezolvă singură — patch-ul 3/5 al lui `jackflusche` reformatează chiar liniile astea.

**Un defect real, cosmetic, găsit așa:** mesajul comitului 1 din **#333** are **o linie de 104
caractere** — un rând care n-a fost împachetat la o editare, între vecini de 78 și 76. Iar `patjak`
nu depășește niciodată 75 de caractere: **0 linii peste 75** în ultimele 40 de comituri ale lui, în
timp ce ale noastre stau la 76–80. Nesemnalat și nereparat — cere rescrierea mesajului și force-push.

**Trei „NU" la proba de fond au fost grep-urile mele, nu codul.** Verificate una câte una:
`v4l2_ctrl_handler_setup()` **există**, dar în `fthd_v4l2.c:275`, imediat după `fthd_start_channel()`
— exact ce spune #329. `ctx->vb = NULL` rămas la `fthd_v4l2.c:108` e în `fthd_buffer_cleanup()`, adică
**locul corect**, și e chiar funcția despre care #332 spune că nu mai găsea intrarea — deci confirmă
raționamentul, nu-l infirmă. `VB2_USERPTR` apare doar în comentariul nostru explicativ; `io_modes` e
`VB2_MMAP | VB2_DMABUF | VB2_READ`.

### Remăsurare pe unirea reală, și #333 corectat — 23 august

**Remăsurat pe cod exact ce e online**, fiindcă `v-tot` din 22 august avea **13 comituri**, iar cele
șapte de azi au **11** — atunci #330 încă purta rescrierea decupajului. Trei module noi, marcaj
`MODULE_VERSION`, rulătorul refuză să măsoare dacă `/sys/module/facetimehd/version` nu e cel cerut.
Varianta de control nu mai e `v-328` (comitul a plecat la #334), ci **`v-334a`** = master + doar
primul comit al lui #334.

	v-master  49f1f4558de7   (identic cu 22 aug — masterul n-a mișcat)
	v-334a    ce23e5d15f19
	v-tot     94dc225f3cde   (11 comituri; pe 22 aug era 497657d98098, cu 13)

| defect | master | v-334a | v-tot |
|---|---|---|---|
| `STREAMON` | 1078,8 ms | 1111,1 ms | **290,5 ms** |
| CPU de sistem ars | 986,1 ms | **0,8 ms** | 1,0 ms |
| control pus înainte de `STREAMON` (media Y) | A=55,64 ≈ D=55,56 → **pierdut** | — | A=1,08 ≈ C=0,88 → **păstrat** |
| lățimi impare acceptate de `S_FMT` | **12** | — | **0** |
| contradicție cu `ENUM_FRAMEINTERVALS` | **4** | — | **0** |
| `ENUM_FRAMESIZES` | `Discrete 1296x736` | — | `Stepwise 320x240–1296x736 pas 8/1` |
| `REQBUFS` cu `USERPTR` | ok, count=4 | ok | **EINVAL (22)** |
| octeți distruși în fața bufferului | 100/1000/2048/**4000** | idem | **nu se ajunge** |
| `WARN` în jurnalul de kernel | **8** | 8 | **0** |

`v-334a` e dovada că cele două comituri ale lui #334 fac lucruri diferite: singur, **nu scurtează
nimic** (1111 ms) dar dă înapoi 986 ms de CPU.

**Repetarea de control ține.** Master r1 vs r2: `STREAMON` 1078,8 → 1077,3 (0,14% derivă), primul
cadru identic la zecime, 12 = 12 lățimi impare, 4 = 4 contradicții, 8 = 8 `WARN`, santinela identică
(100/1000/2048/**4000** în ambele). Deriva e cu două ordine de mărime sub efectele măsurate — deci
diferențele sunt ale patch-urilor, nu ale zilei. A doua rulare pe master confirmă și corectarea din
#333: **4000, nu 3999**. Raport complet: `fthd-masuratori/rezultate/REMASURARE-23aug.md`.

**Și confirmarea că măsurăm chiar ce e trimis:** decupajul câștigă colțul pe **amândouă**
(0,844 master / 0,768 v-tot) — corect, patch-ul de decupaj nu e în niciun PR. Pe 22 august, cu 13
comituri, acolo câștiga cadrul întreg.

**#333 corectat, cu acordul lui vik.** Două lucruri, ambele în mesaje, **zero cod**:

* linia de **104 caractere** din comitul 1 — reîmpachetată;
* cifra **3999**: azi s-au numărat **4000** de octeți la offset 4000. Nu e o greșeală de atunci —
  contorul numără octeții care diferă de umplutura `0xA5`, iar pe 22 august camera a scris
  întâmplător un octet egal cu ea. Textul spune acum că tot spațiul e suprascris și că **numărul e o
  limită inferioară**, cu explicația de ce o rulare a numărat 3999.

Reîmpachetate ambele mesaje la **≤75 de caractere**, cât ține `patjak` (0 linii peste 75 în ultimele
40 de comituri ale lui). Verificat: `patch-id` **identic pe fiecare comit** — s-au schimbat doar
mesajele; compilare 0 avertismente; `checkpatch` **0 warnings** pe ambele patch-uri (rămâne doar
ERROR-ul de pe linia `for(` a lui patjak); `mergeable/clean`; matricea cu #333 nou — **6/6 curat**,
toate șapte împreună `62 insertions(+), 22 deletions(-)`; comentarii **0**, nicio postare.

Celelalte șase mesaje rămân la 76–80 de caractere. Nesincronizat cu stilul lui, dar nu e greșeală.

### Runda a doua de măsurători, și cifrele publicate refăcute — 23 august, seara

**Lanțul de verificare, dus până la capăt.** Trei clone complet noi, una după fiecare schimbare:

* SHA-urile din API == clonă nouă: **7/7**;
* patch-urile locale aplicate pe master → **arborele** rezultat == arborele PR-ului: **7/7**
  (mai tare decât `patch-id`);
* **modulele pe care le-a încărcat vik == module reconstruite din clona nouă, bit cu bit**, toate
  trei, iar `ko_md5` din fiecare rezultat se potrivește. Asta e dovada că s-a măsurat exact codul
  trimis, nu altceva.

**A doua rundă completă pe cameră** (18:35–18:38), cu repetare de control. Fiecare PR își face
treaba:

| PR | promite | măsurat | verdict |
|---|---|---|---|
| #328 | două curățenii latente | nimic observabil | *nemăsurabil, scris ca atare* |
| #329 | controlul dinainte de `STREAMON` se pierde | A=37,38 ≈ D=37,46 → pierdut; cu patch A=0,02 ≈ C=0,01 | **confirmat** |
| #330 | `cmd.y1`, latent | nimic observabil | *latent, scris ca atare* |
| #331 c1 | `ALIGN(w,7)` lasă impare | 12 → 0 (321→321 vs 321→328) | **confirmat** |
| #331 c1 | contradicție `ENUM_FRAMEINTERVALS` | 4 → 0 | **confirmat** |
| #331 c2 | gama reală | `Discrete` → `Stepwise 320x240–1296x736 pas 8/1` | **confirmat** |
| #332 | scurgere la timeout de firmware | cere firmware care nu răspunde | *netestabil, scris ca atare* |
| #333 | scrie în fața bufferului nealiniat | 100/1000/2048/4000 octeți + 8 `WARN` → `EINVAL`, 0 `WARN` | **confirmat** |
| #334 c1 | dă CPU-ul înapoi fără să scurteze | 1097 ms / **0,7 ms** vs 1078 ms / 986 ms | **confirmat** |
| #334 c2 | 1000 → 200 ms | **288 ms** | **confirmat** |

**O problemă creată de mine, reparată.** Rulările de azi au scris în `v-master.json` și `v-tot.json`
— aceleași nume ca pe 22 august — și le-au **suprascris**. S-au pierdut datele brute din 22 august
pentru `v-tot`. Acum fiecare fișier poartă data, iar `ruleaza.py` **refuză** să suprascrie un
rezultat.

**Cifrele publicate, refăcute pe codul trimis.** Textul de până acum cita rularea de 22 august,
făcută pe un `v-tot` cu 13 comituri — adică nu pe ce e în PR-uri. Cu acordul lui vik:

* **#329**, mesajul comitului și tabelul din descriere — înlocuite cu măsurătoarea de azi, iar
  descrierea are acum și **coloana cu patch-ul**, nu doar cele două rulări pe master;
* **#334**, mesajul comitului 1 — tabel pe două coloane (`1078 ms / 986 ms` față de
  `1097 ms / 1 ms`) în loc de o singură linie; tabelul din descriere refăcut, cu `v-334a` în locul
  lui `v-328`, care nu mai corespunde niciunui PR;
* ambele mesaje ale lui #334 și cel al lui #329 reîmpachetate la **≤75 de caractere**.

Verificat după, din a treia clonă: **codul identic** la amândouă (doar mesajele s-au schimbat),
compilare 0 avertismente, `checkpatch` 0 ERROR (rămâne un WARNING de stil pe comentariul bloc, care
respectă stilul lui patjak), matrice 7×7 **0 conflicte**, toate șapte împreună `62 insertions(+),
22 deletions(-)`, descrieri live == fișiere locale **7/7**, comentarii neschimbate. Modulele de banc
reconstruite din clona a treia: **identice bit cu bit**.

`verifica-cifre.py` a fost repointat pe rulările de azi și schimbat să compare **mediana**, cum sunt
publicate cifrele (înainte compara media, ceea ce dădea 289 unde textul spune 288): **30/30**.

**Rămân la 76–80 de caractere** mesajele lui #328, #330, #331 și #332. Nesincronizat cu stilul lui
patjak (0 linii peste 75 la el), dar nu e greșeală și nu s-a atins.

**A doua noutate: trimiterea în kernel.** `lore` e în spatele unui anti-bot (`t.mbox.gz` întoarce
tot pagina de verificare), dar **API-ul patchwork de la linuxtv răspunde**, deci de acolo:

`Jack Flusche`, seria *„Add driver for Broadcom FacetimeHD camera"* (5 patch-uri, `drivers/media/pci/facetimehd/`,
6063 de linii), trimisă **13 aug** și **retrimisă identic pe 20 aug**. Verificat: toate cele cinci
părți sunt **byte-identice** între cele două trimiteri. Starea în patchwork e `new` la toate cinci,
delegat `None`, **zero comentarii** — deci nimeni din linux-media nu s-a uitat încă, nici măcar cu un
`Reviewed-by` sau o obiecție de stil. Retrimiterea identică e semnul obișnuit de „n-a răspuns nimeni".

**Ce înseamnă pentru cele șapte PR-uri ale noastre.** Copia trimisă upstream e din masterul lui
`patjak`, deci **cară aceleași defecte**. Verificat linie cu linie în diff-ul seriei, nu presupus:

| PR-ul nostru | În seria trimisă în kernel |
|---|---|
| #328 `break` lipsă după `AUTO_WHITE_BALANCE` | **reparat deja** — patch-ul 3/5 adaugă exact `break;` (l. 1530 din diff) |
| #328 `*nbuffers = 4` hardcodat | **prezent**, `fthd_v4l2.c`; 3/5 doar reindentează antetul funcției |
| #328/#334 `mdelay(1000)` „Needed to settle AE" | **prezent**, neatins de 3/5 |
| #329 `brightness_set(…, 0x80)` + `contrast_set(…, 0x80)` la `start_channel` | **prezente** amândouă |
| #330 `cmd.y2 = y2;` scris de două ori, `cmd.y1` niciodată | **prezent**, identic |
| #331 `ALIGN(pix->width, 7)` | **prezent**, neatins |
| #332 `vb2_buffer_done(…, VB2_BUF_STATE_DONE)` + `ctx->vb = NULL` | **prezente**; 3/5 doar le reindentează |
| #333 `WARN_ON(sg->offset)` / `WARN_ON(dma_addr & 0xfff)` + `VB2_USERPTR` în `io_modes` | **prezente** toate trei |

Adică **șase din șapte** defecte măsurate de noi pe cameră ar intra în kernel așa cum sunt, dacă seria
se acceptă în forma asta. Al șaptelea — `break`-ul — l-a prins și el, independent, într-un patch de
formatare.

**Nu s-a trimis nimic nicăieri astăzi.** Asta e doar constatarea; ce facem cu ea (rebazat pe seria
lui, așteptat să vedem dacă media o acceptă, sau lăsat la `patjak`) e o decizie separată — și
`patjak` însuși spunea pe #328 că nu e sigur dacă locul e `media` sau `staging`.

### 3.3e 🔵 24 august — `wtaymans` a integrat trei MR-uri; patru comituri de-ale noastre în `pipewire/master`

Prima mișcare de la un **Owner** pe MR-urile astea. Nu aprobare, nu comentariu — merge direct.

| Ora (UTC) | MR | Ce s-a întâmplat | Comit în master |
|---|---|---|---|
| 12:58 | **!2965** | integrat, **fast-forward** — sha neschimbat | `c4309f0eb` *clamp a fraction that does not fit a GstFraction* + `acea30afa` *keep the value a source prefers when converting a choice to caps* |
| 13:02 | **!2964** | integrat, **fast-forward** — sha neschimbat | `cefb4e926` *report the step of a stepwise frame size, not the maximum* |
| 13:04 | **!2954** | integrat, **rebazat** `f5589a4e` → `6734d69c` | `6734d69c8` *do not expose compound controls as props* |

**Rebazarea lui !2954 n-a schimbat nimic în conținut** — verificat, nu presupus: `md5` peste diff-ul
întors de API pentru ambele sha-uri = `59c702f5f5b1b41576ab53cc63125fed`, identic; `md5` peste mesaj
= `8c36efd03b209c399ee06915bb16ace7`, identic; singura diferență e părintele (`f03a55d7f` →
`cefb4e926`). Autorul rămâne **Viorel Cernate** pe toate patru comiturile. Zero comituri de merge —
proiectul merge liniar.

**Un lucru care contrazice ipoteza de ieri:** !2965 **nu** fusese aprobat de `pobrn` (el aprobase doar
!2954 și !2964) și totuși a intrat primul. Deci aprobarea lui e semnal de recenzie, nu poartă de
merge — exact cum scria și `approvals_required: None`. Nu trebuie citită ca o condiție.

**Ce a rămas deschis: !2935, !2950, !2951, !2963.** Toate patru arată acum
`detailed_merge_status: need_rebase` — nu e conflict, e doar că master-ul a avansat sub ele
(`f03a55d7` → `69187d4cd`) și proiectul cere istorie liniară. Testat local, nu dedus: fiecare dintre
cele patru se aplică **curat** prin `cherry-pick` pe `69187d4cd`.

**!2963 nu a devenit redundant prin merge-ul lui !2954**, deși amândouă sunt în `v4l2-utils.c`:
!2954 atinge `spa_v4l2_enum_controls()`, !2963 atinge `spa_v4l2_update_controls()` — funcții
diferite. Aplicat pe master-ul de azi: 10+/10−, iar `res` rămâne folosit de `spa_v4l2_open()`, deci
nici avertisment de variabilă nefolosită.

**Restul: zero.** 👍-urile lui `rmader` tot cele trei din 22 aug, niciunul nou. Pe !2950 cele două
fire ale lui `pobrn` sunt **tot nerezolvate** și n-a răspuns la nota editată pe 23 aug. `#5431` fără
notă nouă din 18 aug, `#5363` din 15 aug. Zero reviewer sau assignee pe vreunul din cele patru
rămase.

**facetimehd: nicio mișcare pe ale noastre, dar doi vecini noi în depozit.**

| Loc | Stare la 24 aug |
|---|---|
| `#328`…`#334` | toate `OPEN`, `mergeable: clean`, zero review-uri, zero comentarii inline, zero comentarii noi pe fir |
| master | `364b1c6`, **30 iunie**, neschimbat |
| `patjak` | ultimul comentariu **17 aug**, neatins |
| serie `linux-media` | RESEND-ul din 20 aug, toate cele 5 patch-uri `state: new`, **zero comentarii** (verificat pe `/api/patches/<id>/comments/`, nu doar starea) |

Cei doi vecini ating amândoi `fthd_v4l2.c`, adică fișierul din 5 din cele 7 PR-uri ale noastre:

* **#335** (`vicamo`, 20 aug) — pune `#if LINUX_VERSION_CODE < KERNEL_VERSION(4,2,0)` în jurul
  completării descrierii de format, fiindcă `strncpy` dispare din kernel în 7.2. Atinge doar
  `fthd_v4l2_ioctl_enum_fmt_vid_cap()`, funcție pe care **niciunul** din PR-urile noastre n-o atinge.
* **#337** (`3within1`, 24 aug 13:18) — refuză suspend-ul cât camera e deschisă: `int users` devine
  `atomic_t`, `open`/`release` proprii, `kfree(dev_priv)` și `pci_set_drvdata(NULL)` la teardown,
  eroarea de probe propagată din resume. Niciunul din cele șapte diff-uri ale noastre nu pomenește
  `users` (`grep -c` = 0 pe toate șapte). În practică nu ne schimbă nimic oricum — suspend-ul e
  won't-fix permanent pe mașina asta.

Testate toate **14 perechi** local (`merge` pe worktree, nu judecată din ochi): **zero conflicte**.

**Verificarea proprie, iar: cele 11 comituri ale noastre, live vs local.** `patch-id` per comit,
nu pe diff-ul cumulat — **11 din 11 identice**. Prima comparație pe care am făcut-o a raportat patru
PR-uri „diferite"; era artefactul meu, comparam un `patch-id` cumulat cu câte unul per fișier de
patch. Diferență reală a existat totuși, în altă parte: exportul local `patches/pr-live/` pentru
**#329** și **#334** era cel **dinaintea** re-măsurării — purta tabelele vechi (`90.77` la #329,
`1.092 s` la #334), nu cifrele publicate pe 23 aug. Live era corect, local era vechi. Reexportat;
acum toate șapte sunt identice cu live, ignorând linia de semnătură a lui `git`.

### 3.3s ✅ 24 septembrie — TRIMISE: mesajele pentru set file, DMI, și cele două din unealtă

**TRIMISE pe 24 sep 2026, ~12:40, cu aprobarea explicită a lui Vik:** [facetimehd #350](https://github.com/patjak/facetimehd/pull/350)
(mesajele, `b316e7d`) · [#351](https://github.com/patjak/facetimehd/pull/351) (DMI, `4506ac6`, **netestat pe Air**, scris în descriere) ·
[facetimehd-firmware #14](https://github.com/patjak/facetimehd-firmware/pull/14) (a doua sursă, `7edfb6d`+`530858f`) ·
[#15](https://github.com/patjak/facetimehd-firmware/pull/15) (două greșeli reale + shellcheck, `026ac9b`+`1814328`) ·
comentariu pe #349 cu numărul #351. Fork de `facetimehd-firmware` creat în aceeași zi (nu exista).
Toate patru `OPEN` și `MERGEABLE`, cu **exact** commit-urile probate. La `patjak/facetimehd` avem acum
**douăsprezece** PR-uri deschise.

**Driver — `setfile-diagnostic`, commit `b316e7d` pe master `c5c7fac`, +8/−2.**
Când fișierul de calibrare lipsește, driverul tăcea complet (doar `pr_debug`, invizibil fără dynamic
debug): camera merge, culorile sunt greșite, utilizatorul nu află nici că lipsește ceva, nici cum se
cheamă fișierul. Acum ambele căi care renunță sunt `dev_info`, iar calea care reușește spune ce a
încărcat. Rulează o singură dată, din `fthd_pci_probe`.
Probat pe hardware în trei variante separate: `no set file for sensor 0005 0248` (master curat,
senzorul nostru nemapat), `set file facetimehd/1571_01XX.dat is missing` (cu #348, fișierul mutat),
`loaded set file facetimehd/1571_01XX.dat` (fișierul la locul lui). Captură de 5 cadre după, zero
erori noi. Dovezi: `fthd-masuratori/rezultate/setfile-mesaje-24sep/`.

**Unealtă — ramura `setfiles` în `facetimehd-firmware`, `7edfb6d` + `530858f`. Zero constatări shellcheck noi față de upstream, ba chiar patru rezolvate.**
Corecție importantă: **upstream extrage deja toate cele 11 set file-uri** (`60ee212`, PR #12), din
`AppleCameraAssistant` de pe macOS 10.12.6 — copia noastră locală era veche și m-a făcut să afirm
contrariul. Ce am adăugat: driverul Boot Camp 041-89042 ca **a doua sursă** (le are pe toate 11, nu
patru ca pachetul vechi), plus ștergerea fișierelor pe jumătate extrase la un hash greșit, ca
`make install` să nu copieze nevalidate. Cele 11 sha256 ale noastre ies identice cu tabelul lor,
dintr-un binar complet diferit — sursele se validează reciproc.
Probe: sursa reală 11/11, calea macOS neatinsă 11/11 pe binar sintetic, binar necunoscut refuzat,
offset deplasat cu un octet prins, `make install DESTDIR=…` corect. Dovezi:
`fthd-masuratori/rezultate/setfiles-unealta-24sep/`.

**A doua trecere (cerută înainte de trimitere) a găsit lucruri reale:** mesajul din driver era la 100
de coloane, fix pe limita checkpatch — scurtat, commit amendat, **modulul reconstruit și cele trei
variante reverificate**; patch-ul DMI amendat pentru un `sizeof(...) - 1` (SHA nou **`4506ac6`**);
uneltei îi lipsea ramura implicită pentru o sursă fără tabel de offseturi, avea un
`rm -f $(for …)` neîncadrat și o afirmație prea tare în `--help`. Toate trei patch-urile de driver
trec `checkpatch --strict` curat, se aplică **împreună** pe `c5c7fac` și compilează fără avertismente.
Matricea de probe a uneltei rulată integral din nou: 5/5.

**Issue #349 închis pe 24 sep de raportor**, cu mulțumiri. Are **MacBookAir6,2** — singura cale de a
testa patch-ul DMI pe hardware real.

**Ordinea convenită cu Vik pe 24 sep, după trimiteri:**

1. ✅ **FĂCUT pe 24 sep, 16:20–17:05:** bitul face **0 → 1 la 16–18 µs** (banc v2, 1 µs pe citire,
   15 încărcări, zero tranziții inverse); A/B alternat, 13 perechi: master 11 eșecuri, #340 13/13.
   **Răspuns trimis** în firul de review al lui `patjak`. Rămâne doar să vedem ce zice.
   Dovezi: `rezultate/pll-polaritate-24sep/`, JURNAL §41–43.
2. ✅ **FĂCUT COMPLET pe 25 sep.** Partea funcțională dimineața, apoi **testul în lumină slabă** (care
   era testul care conta, nu cel la lumină de zi): estimatoare noi, validate pe cinci cazuri sintetice;
   3 runde alternate, 160 de cadre pe braț. **5.60.0: zgomot −58 %, dar detaliu −33 %** — alt compromis,
   nu un câștig. Raportul detaliu/zgomot îl favorizează cu 60 %. **Decizia e a lui Vik**, uitându-se la
   `comparatie.png`. Rămas pe 1.43.0. Detalii mai jos și în JURNAL §52.

   Partea funcțională, pe scurt: 5.60.0 (care se prezintă ca `S2ISP-01.57.00`) **pornește pe
   MacBookPro14,1**, păstrează formatele, dimensiunile, captura și **calibrarea 1571**; `Failed to lock
   S2 PLL` neschimbat. Pe scenă neagră: Y 1,10 → 2,62 și zgomot −27 %. **Testul care rămâne NU e cel la lumină de zi.**
   La lumină, 1.43.0 se comportă deja bine, iar dungajul a fost măsurat **la nivelul zgomotului**
   (0,087–0,136 față de un prag de 0,093) — deci un A/B la geam ar reproduce cel mai probabil „nicio
   diferență". Singurul semnal real e în **lumină slabă**, care e și cazul de folosire adevărat.
   **Protocol, cu criteriu de oprire scris înainte:** scenă de interior cu structură fină cunoscută,
   30 de cadre per firmware, alternate; se măsoară **zgomotul ȘI detaliul împreună** — dacă zgomotul
   scade dar scade și detaliul, e doar netezire, nu câștig. Dacă diferența nu iese peste zgomot,
   **se închide firul și rămânem pe 1.43.0**. Firmware-ul e la `~/.cache/fw560/`,
   cu hash verificat. Dovezi: `rezultate/firmware-560-25sep/`, JURNAL §51.
3. ✅ **FĂCUT pe 24 sep, 17:53:** toate cele 12 PR-uri deschise retestate pe hardware, fiecare în
   build-ul lui, din worktree verificat că e exact la capul PR-ului. **Toate conform descrierii**; iar **seria completă (17 commit-uri, zero conflicte) duce `v4l2-compliance` de la 6 eșecuri pe stock la 57/57 fără avertismente** — 48/48 fără `-s`;
   cifre: #331 `Stepwise 320x240-1296x736` vs `Discrete`, #342 compliance 47/48 vs 45/48, #345 acordă
   8 tampoane vs 4, #334 primul cadru în 490 ms. Rămâne de făcut partea cu **PipeWire × WirePlumber**
   în combinații. Detalii: `rezultate/retest-toate-24sep/`, JURNAL §48.
4. **Retestarea combinațiilor** — patch-urile facetimehd în combinații diferite, plus
   PipeWire cu WirePlumber în combinații diferite; n-a mai fost făcută de mult. **Seara, după ora 21**,
   Vik dă semnalul.

**Decis pe 24 sep, nu se mai întreabă:** pe Lenovo se **păstrează** și arborele `~/kernel` (12 G, fără
el nu se mai pot compila module pentru kernelul de depanare), și `linux-image-7.0.0-31-generic` ca
rezervă. Nu mai sunt întrebări deschise.

**A șasea trecere (efort ridicat, după crash) a găsit două defecte de conținut** — exact ce poarta nu
poate prinde: mesajul „loaded set file" era tipărit **înaintea** comenzii care încarcă fișierul în ISP,
deci jurnalul s-ar fi contrazis cu `set file load failed` (mutat pe ramura de succes, `b316e7d`); și
„orice Air cere 1871" era imprecis — cu `sensor_id0 == 4` cere **1874** (corectat în commit `4506ac6`,
în descriere și în comentariul pentru #349). Plus trei afirmații prea tari înmuiate în texte și calea
`--dmg` declarată explicit ca neprobată.

**Poarta de dinainte de trimitere** — `pipewire-5363/fthd-masuratori/banc/poarta/verifica-trimitere.sh`:
bază = `origin/master` după `fetch`, se aplică pe master curat, compilează fără avertismente,
`checkpatch --strict` pe **fiecare** commit, nicio linie peste 100 de coloane, niciun rest de nume
vechi în tot depozitul, `bash -n` + `shellcheck` comparat cu fișierul dinainte, **textul** de `--help`
fără substituenți orfani, plus probele funcționale (11 fișiere cu md5 corecte, binar necunoscut
refuzat, offset deplasat prins, `make install`). Validată în ambele sensuri: `proba-poarta.sh` pe
intrări cunoscute și `proba-poarta-negativ.sh`, care sparge intenționat patru lucruri și cere porții
să se facă roșie — 4/4. **Acum: 39 PASS, cod de ieșire 0.** Nu mai spun „gata de trimis" fără ea.

**Greșelile mele din ziua asta, adunate** (JURNAL §36, memorie `feedback-lista-inainte-de-trimitere`):
copie veche de pe disc luată drept stare upstream · checkpatch rulat abia la a doua trecere · `--help`
testat ca **cod de ieșire**, nu ca text, deci un fragment orfan a supraviețuit până la a cincea trecere ·
redenumire incompletă · ramură implicită lipsă · ghilimele lipsă în cod nou · hamul de test omorât de
SIGPIPE. Niciuna de raționament — toate de disciplină, fiecare prinsă de o comandă de zece secunde
rulată **la construire**, nu la revizuire.

**A cincea trecere, cu `shellcheck` instalat:** fișierul de la upstream are **16 constatări** proprii,
dintre care **două sunt defecte reale** — mesajul de nepotrivire tipărește `${firm_hash}` în loc de
`fw_hash`, deci iese **fără hash** (dovedit pe viu), și un „then" rămas ca argument în plus. Ramura
separată `shellcheck-cleanup` (`026ac9b` + `1814328`, **netrimisă**; *24 oct: reparația `fw_hash` e în
[facetimehd-firmware #14](https://github.com/patjak/facetimehd-firmware/pull/14), deschis; #15 închis pe 26 sep*) le repară, plus ghilimele, `-gt`
și `|| exit` la `cd`; zero constatări după. Dovedit că nu schimbă comportamentul: aceleași intrări,
ieșiri identice octet cu octet, singura diferență fiind chiar mesajul reparat.

#### De făcut: versiunea de firmware — 1.43.0 vs 5.60.0 pe MacBookPro14,1

Criteriul **nu e vechimea**, ci ce acceptă ISP-ul. Textul upstream: *„For most Macs only the version
1.43.0 of the firmware from OS X works"*; excepția e MacBook-ul de 12 inci, care are nevoie de 5.60.0
fiindcă tabelele de senzori din 1.43.0 sunt anterioare acelor mașini. La noi rulează **1.43.0**
(`sha256 e3e6034a…`, din OS X 10.11.5), și **toate măsurătorile din ultimele luni s-au făcut pe el**.

**Ipoteză, nu concluzie:** MacBookPro14,1 e din iunie 2017, iar 1.43.0 vine din mai 2016 — aceeași
situație de „firmware anterior mașinii" care a impus 5.60.0 la cel de 12 inci. La noi camera merge, dar
„merge" nu înseamnă „optim". Ar merita încercat 5.60.0 și văzut dacă schimbă ceva **măsurabil**,
inclusiv eroarea veche `Failed to lock S2 PLL`.

Costul e mic: uneltea aduce 5.60.0 prin cereri cu interval, nu tot pachetul; se păstrează
`firmware.bin` cu 1.43.0 și se pune la loc. **Dar e o schimbare la baza de măsurare**, deci se face
doar ca experiment separat, cu revenire imediat după.

**Ce nu se știe:** dacă Ventura mai conține un `AppleCameraInterface` folosibil, ce versiune duce și
dacă facetimehd merge cu ea. N-avem niciun binar de Ventura și niciun raport. Hash-ul lui n-ar fi în
tabelul uneltei, deci offseturile ar trebui determinate de noi, ca la Boot Camp 6 — fezabil, dar are
sens doar dacă apare un motiv să credem că aduce ceva.


### 3.3f 🔵 24 august — curățenie: ce a intrat upstream nu mai stă local, și bancul mutat pe master-ul de azi

Odată ce !2954, !2964 și !2965 au intrat în master, copiile locale nu mai puteau decât să inducă în
eroare: încarci un `.so` construit dintr-un patch care e deja în master și crezi că măsori efectul
lui. S-a șters tot ce era acceptat, pe amândouă mașinile.

**Verificat înainte de ștergere, nu presupus din nume.** Testul folosit: patch-ul se aplică
**invers** curat pe `origin/master`? Dacă da, conținutul lui e deja acolo. Pentru cele două unde
contextul se dusese prea departe (`B-generalizat`, `limitare-fractii`), verificarea a fost alta:
helper-ul pe care îl introduc — `set_pref_int_range`, respectiv `fraction_to_gst` — e prezent în
`src/gst/gstpipewireformat.c` pe master.

| ce s-a șters (MacBook, `pipewire-5363/patches/`) | MR | unde e acum |
|---|---|---|
| `caps-any/` | !2933 | `c81badc1b` |
| `p1-redus/`, `revizuit-5aug/trimise/mr2934/` | !2934 | `7a8e49384` |
| `pe-master/0001-…`, `revizuit-5aug/trimise/mr2941/` | !2941 | `30ff8da17` |
| `5431/0001-…-compound-controls-as-props.patch` | !2954 | `6734d69c8` |
| `B-generalizat/B-generalizat.patch` | !2965 | `acea30afa` |
| `fractii/limitare-fractii.patch` | !2965 | `c4309f0eb` |

Uneltele de măsurătoare din `B-generalizat/` și `fractii/` au rămas — alea sunt bancul, nu patch-ul.

**Un singur fișier șters n-a fost recuperabil din upstream** și merită spus: 
`p1-v4l2-use-granted-buffer-count.patch`, ciorna lui P1 din 29 iulie, în forma dinaintea reviewului
lui `pobrn`. Forma finală e în master (`7a8e49384`), iar povestea e în `retrase/CITESTE.md`, dar
octeții exacți ai ciornei nu mai există nicăieri. Directorul `patches/` **nu e sub git** — e în
`.gitignore` la `pipewire-5363/` — deci ștergerea de acolo e definitivă.

**Au plecat și copiile vechi ale MR-urilor care sunt încă deschise.** Erau trei surse de adevăr
pentru același comit (`pe-master/0002-…`, `p4b-…-copy-when-starving.patch`,
`revizuit-5aug/trimise/mr2935/`), toate exporturi mai vechi. Acum e una singură:
`patches/deschise/`, exportată din capetele live, cu md5-urile de referință în `CITESTE.md`:

	!2935  83cdc11f5  b56296842a95d9313174b02d688bb5ba   2 fișiere, +52/−2
	!2950  cfd72f706  4de35f7391a3ea8843dd4f47d9290246   1 fișier,  +36/−3
	!2951  a39b6f20e  906314dcd11f8287d208315b0d8971d1   1 fișier,  +5/−1
	!2963  133c5b933  bc924d485f89a35f4e464847b0f129f0   1 fișier,  +10/−10

**Pe Lenovo, în `~/pw-test`:** 25 de ramuri șterse și 8 worktree-uri cu tot cu build-urile lor.
Rămăseseră ramuri pentru fiecare variantă măsurată vreodată — `v-A`, `v-B`, `v-C`, `t-doar-pas`,
`t-fara-pas`, `rb2954`, `v4l2-payload`, `tmp-efect` — plus combinații (`toate`, `ambele`) construite
peste un master de acum două săptămâni. Au plecat și **139 MB de `.so`-uri de variantă**
(`so/`, `so-asan/`, `gst-var/`, `gst-asan/`, `spa-ctrl/`, `spa-nomap/`), construite între 15 și 22
august: toate reproductibile, niciuna pe master-ul de azi. Au rămas `dump-props/` și `confd/`, care
sunt date, nu binare.

Ce a rămas pe Lenovo: `master` pe `69187d4cd` și exact patru ramuri, `mr2935 mr2950 mr2951 mr2963`,
fiecare fixată pe capul live al MR-ului.

**Bancul de pe MacBook e acum pe clone proaspete.** `git clone` nou pentru amândouă, în ziua
verificării: `pw` pe `69187d4cd`, `wp` pe `5019de2a`. Vechile clone au fost verificate întâi —
aveau exact aceleași patru ramuri și niciun comit propriu nepublicat — și abia apoi șterse. Adăugat `verif-mr/actualizeaza.sh`, care
aduce amândouă proiectele la ultimul master și reîmprospătează cele patru `refs/mr/*` dintr-o
comandă — ca „bancul e vechi" să nu mai fie o stare în care poți ajunge fără să vrei.

### 3.3g 🔵 24 august — cap-coadă pe Lenovo: suitele upstream, apoi fiecare MR pe hardware

Bancul reconstruit de la zero pe `pipewire 69187d4cd` + `wireplumber 5019de2a`, două variante
compilate identic (`-Dtests=enabled`, restul opțiunilor la fel):

* **`wt-curat`** — master gol
* **`wt-pr`** — master + cele patru MR-uri deschise, `cherry-pick`, cu `patch-id` verificat comit cu
  comit față de capetele live: **4 din 4 identice**

WirePlumber a fost recompilat **contra arborelui nostru** de pipewire (`libpipewire 1.7.0`), nu
contra celui de sistem — pe Lenovo ăla e `1.0.5`, adică altceva decât ce testăm. Pe MacBook nici nu
există `libspa-0.2` de sistem, deci acolo era obligatoriu oricum.

**1. Compilarea: zero avertismente noi.** Trei avertismente pe fiecare variantă, aceleași trei
(`plugin_sofa.c` `res` posibil neinițializat, `websocket.c` `asprintf` ×2) — toate în cod pe care
nu-l atingem. Diferența dintre listele de avertismente e **goală**.

**2. Suitele upstream — toate trec.**

| suita | rezultat |
|---|---|
| pipewire, `wt-curat` | **52 Ok**, 0 Fail, 0 Skipped, 0 Timeout |
| pipewire, `wt-pr` | **52 Ok**, 0 Fail, 0 Skipped, 0 Timeout |
| wireplumber | **55 Ok**, 0 Fail, 0 Skipped, 0 Timeout |

Verificat că nu e doar același *număr*: mulțimile de nume de teste sunt identice între variante
(diferă doar ordinea, fiindcă rulează în paralel). Prima comparație pe care o făcusem raporta
„identice" pe două fișiere **goale** — `sed`-ul picase și comparam nimic cu nimic. Refăcută.

**3. Fiecare MR, pe hardware, alternat între variante.** Pluginul încărcat verificat de fiecare dată
prin md5: `fc29834e0327` pentru `wt-curat`, `fbdf4684f218` pentru `wt-pr` — deci chiar se testează
două binare diferite.

**!2935 — consumatorul ține tot pool-ul.** Cadre livrate în 5 s, cameră UVC:

	hold     1     2     4     6     8    12    16
	curat   38    38     4     4     4     4     4
	cu-pr   38    38    32    32    31    31    30

Sub dimensiunea pool-ului (4) nu e nicio diferență. De la 4 în sus master-ul livrează **exact patru
cadre și apoi tace definitiv**; cu patch-ul fluxul merge mai departe. Reprodus de două ori, în două
rulări separate.

**!2951 — reconfigure din mers.** `reconf3.py`, aval cu caps concrete, eveniment `reconfigure` la
2 s și la 4 s:

	curat   30 cadre | primul la 1614 ms | pauze >200 ms: 2  (1517 ms, 1513 ms)
	cu-pr   54 cadre | primul la 1615 ms | pauze >200 ms: 0

Cele două pauze de ~1,5 s sunt exact cele două reporniri de flux. Reprodus identic în a doua rulare
(1618/1514 ms, respectiv 0).

**Riscul lui !2951, testat separat:** scurtătura ar putea sări peste o renegociere *chiar* necesară.
Probă: pornit la 640x480, cerut 1280x720 din mers.

	cerere realizabila (1280x720 @ 10 fps)   curat: 1280x720, 31 cadre   cu-pr: 1280x720, 31 cadre
	cerere imposibila  (1280x720 @ 30 fps)   curat:  640x480,  1 cadru   cu-pr:  640x480,  1 cadru

Identic pe ambele. **Prima rulare a raportat „PROBLEMA" pe amândouă** și era proba mea de vină:
`schimba-format.py` cere `1280x720@30` în YUY2, iar camera asta face 1280x720 doar la 10 fps. Cu o
cerere realizabilă comutarea se face pe ambele — deci scurtătura **nu** sare peste renegocierea
necesară.

**!2950 — dimensiunea pe care sursa o produce nativ.** Pe `vivid`, singura sursă cu dimensiuni
STEPWISE (16x16 – 16384x8640, pas 2). Prima intrare din `EnumFormat`:

	intrare vivid   CROP_BOUNDS   curat        cu-pr
	TV (1)          720x576       16x16    →   720x576
	HDMI (3)        1280x720      16x16    →   1280x720

`min` și `max` rămân neatinse în ambele cazuri (16x16 / 16384x8640), deci un consumator care *are* o
preferință găsește în continuare tot intervalul. Și valoarea **urmărește dispozitivul**, nu e o
constantă: se schimbă cu intrarea, exact odată cu `CROP_BOUNDS`.

**!2963 — un control necitibil.** Pe `failctrl`, driverul scris anume, al cărui control VOLATILE
`Gain` întoarce `-EIO` din `g_volatile_ctrl`. Rezultatul e mai tare decât „proprietăți lipsă":

	wt-curat   nodul NU APARE DELOC in graf
	wt-pr      nod prezent, 6 PropInfo, Props cu brightness/contrast/gain

Nu dedus — scris în jurnalul WirePlumber:

	Failed to activate V4L2 node v4l2_input._sys_devices_virtual_video4linux_video3:
	Object activation aborted: enum params id:2 (Spa:Enum:ParamId:Props) failed

Verificat și că nu e o chestiune de timp: cu 8 s în plus de așteptare, pe master apar patru obiecte
`Video/Device` dar tot **două** noduri `Video/Source` — camera de test lipsește. Adică pe master-ul
de azi, **cu !2954 deja înăuntru**, !2963 e diferența dintre o cameră care există și una care nu
există deloc pentru aplicații.

**4. Și un defect care nu e al nostru, găsit pe drum.**

Blocul 2 din `neregresie.sh` dădea **0 cadre la orice rezoluție**, pe amândouă variantele. Nu e
regresie — e un defect pe master curat, iar reproducătorul e de o linie:

	gst-launch-1.0 pipewiresrc ! "video/x-raw,width=640,height=480" ! fakesink

	** CRITICAL **: handle_format_change: assertion 'gst_caps_is_fixed (pwsrc->caps)' failed
	ERROR: stream error: error use input buffers: -22 (Invalid argument)

Matricea care izolează condiția:

	video/x-raw                                   CRITICAL + -22
	video/x-raw,width=640,height=480              CRITICAL + -22
	video/x-raw,framerate=30/1                    CRITICAL + -22
	video/x-raw,format=YUY2                       OK
	video/x-raw,format=YUY2,width=640,height=480  OK
	image/jpeg                                    OK
	image/jpeg,width=640,height=480               OK

Deci: **caps de video brut fără câmpul `format`**. Mecanismul, din `GST_DEBUG=pipewiresrc:6`:

	peer caps      image/jpeg, width=640, height=480, framerate=30/1, colorimetry=2:4:5:1
	possible caps  video/x-raw, width=640, height=480
	CRITICAL: assertion 'gst_caps_is_fixed (pwsrc->caps)' failed

Serverul răspunde cu **`image/jpeg`** deși filtrul cerea `video/x-raw`; în `handle_format_change`
intersecția dintre `image/jpeg` și `video/x-raw` e **vidă**, `gst_caps_fixate()` pe caps vide dă tot
vid, iar `g_return_if_fail (gst_caps_is_fixed (...))` cade, fiindcă „fix" înseamnă *exact o*
structură, iar aici sunt zero.

Filtrul e onorat **pe jumătate**: cu `width=99999,height=99999` eroarea e alta (`set output format:
-22`), deci constrângerea de dimensiune ajunge la server; subtipul nu.

Condiții: **nu se reproduce pe MacBook** (facetimehd oferă doar YUYV/YVYU, n-are ce alege greșit);
apare pe camera UVC de pe Lenovo, care oferă și MJPG. Se reproduce și pe pipewire **1.0.5** de
sistem, cu altă eroare și fără CRITICAL — deci vechi, nu regresie recentă.

**E deja raportat upstream, și de mult:** [pipewire#4665](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/4665),
deschis **23 aprilie 2025** de `mahkoh`, ultima activitate 25 august 2025, **zero note, zero
upvotes**. Raportul de acolo n-are decât „Weylus sub Jay nu pornește" — niciun reproducător.
Noi avem o linie de `gst-launch-1.0`, condiția exactă (caps brute fără `format`, pe o sursă care
oferă și un format comprimat) și mecanismul.

**Postat pe 24 august**, la cerere — nota `3629375`, prima notă de pe tichet în 16 luni. Înainte de
postare lanțul a fost verificat **empiric**, nu dedus din citirea codului: intersecția
`image/jpeg` ∩ `video/x-raw` iese `EMPTY` cu `size=0`, `fixate()` o lasă `EMPTY`, iar `is_fixed()`
pe caps vide întoarce `False` — deci `g_return_if_fail` cade fiindcă „fix" cere *exact o* structură,
iar acolo sunt zero. Verificat după: note **0 → 1**, una singură, a noastră; tabelul și cele 7
blocuri de cod se randează corect (verificat prin `/api/v4/markdown`, nu presupus).

Formulat ca al doilea punct de date, nu ca „e același bug": raportul original e un caz de
screencast, al nostru e o cameră V4L2, iar dacă e aceeași cale sau doar aceeași aserțiune nu am de
unde să știu.

### 3.3h 🔵 24 august, a doua trecere — nu testele mele, ci ale lor

Prima trecere folosea probe scrise de mine. A doua a citit `.gitlab-ci.yml` din **pipewire** și din
**wireplumber** și a rulat joburile lor, pe amândouă variantele.

**Prima descoperire a fost o scăpare a mea din prima trecere.** PipeWire are două opțiuni cu nume
aproape identic: `tests` (construiește suita) și `test` (**pluginul SPA de test**). Eu pusesem doar
`-Dtests=enabled`; `test` era `disabled`. CI-ul WirePlumber îl cere explicit, cu comentariul lor în
clar: *„Fedora also ships that, but without the test plugins that we need"*. Deci suita WirePlumber
din prima trecere rulase fără pluginul pe care ei îl consideră necesar.

**Verificările statice — trec toate trei**, pe arborele cu PR-urile: `spellcheck`, `doccheck`
(50 de pagini de modul, 0 fără `\subpage`), `shellcheck` (0 observații). Plus
`check_missing_headers`, rulat pe un `meson install --destdir` fără recompilare: **0** pe amândouă.

**Matricea de build+test — cinci configurații CI × două variante:**

| job CI | curat | cu-pr |
|---|---|---|
| `build_with_no_commandline_options` | 53 Ok, 0 Fail | 53 Ok, 0 Fail |
| `build_all` (`auto_features=enabled`) | 53 Ok, 0 Fail | 53 Ok, 0 Fail |
| `build_release` (`NDEBUG`) | 53 Ok, 0 Fail | 53 Ok, 0 Fail |
| `build_with_asan_ubsan` | 47 Ok, **6 Fail** | 47 Ok, **6 Fail** |
| `valgrind` | 47 Ok, **6 Fail** | 47 Ok, **6 Fail** |

Comparate pe **conținut**, nu pe numere: aceleași nume de teste, aceleași verdicte, aceleași mulțimi
de avertismente — **zero avertismente noi** în oricare configurație. La `build_release` sunt 55 de
avertismente pe fiecare, aproape toate `unused-variable`, fiindcă `NDEBUG` elimină `assert` — exact
ce urmărește jobul; mulțimile sunt identice.

Notă onestă despre `build_all`: pe mașina asta ajunge **aceeași configurație** ca implicitul (1169 vs
1172 de ținte), fiindcă instalasem dependențele înainte de ambele, iar opțiunile `auto` se activează
singure când dependența există. Nu adaugă mare lucru aici.

**Trei abateri de la CI-ul upstream, toate din același motiv:** ei rulează pe Fedora 44, noi pe
Ubuntu 24.04.

* `-Dlibcamera=disabled` la patru joburi care lasă opțiunea pe `auto` — libcamera 0.2.x din Ubuntu
  n-are `ControlTypeUnsigned16`, `vendor()`, `enumerators()`, `ControlList::MergePolicy`. Pachetul de
  dezvoltare **este** instalat, deci `auto` îl alege și build-ul cade. Prima rulare a matricei a
  murit exact aici, ca și jobul WirePlumber.
* `-Donnxruntime=disabled` la `build_all` — nu există în Ubuntu 24.04.
* 17 pachete de dezvoltare instalate ca `auto_features=enabled` să configureze.

#### Cele 6 teste care pică sub ASan și valgrind

Aceleași șase pe amândouă instrumentele și pe amândouă variantele:
`pw-test-protocol-native`, `pw-test-endpoint`, `pw-test-stream`, `pw-test-security-context`,
`pw-test-filter`, `test-context` — adică exact cele care construiesc un `pw_context` complet.

**Ce raportează ASan: numai scurgeri.** 7 × `LeakSanitizer: detected memory leaks`, **zero** alte
erori AddressSanitizer, **zero** erori UBSan. Din ~200 de cadre identificabile, **194** trec prin:

	pw_context_new (context.c:571) -> pw_context_parse_conf_section (conf.c:1439)
	  -> pw_conf_section_for_each (conf.c:1145) -> parse_modules (conf.c:817)
	    -> load_module (conf.c:606) -> pw_context_load_module (impl-module.c:251)

ASan nu poate merge mai sus: modulul e `dlopen`-uit, cadrele apar ca `<unknown module>`. Valgrind cu
`--keep-debuginfo=yes` le rezolvă și numește vinovatul:

	pipewire__module_init (module-rt.c:1209) -> rtkit_get_bus (module-rt.c:935)
	  -> init_dbus_for_name (module-rt.c:912) -> spa_dbus_connection_get (dbus.h:94)
	    -> impl_connection_get (dbus.c:339) -> libdbus

Pe `test-context`: **18 din 18** înregistrări „definitely lost" pe drumul ăsta, 3.120 octeți în 44 de
blocuri, `suppressed: 0`. `module-rt` deschide o conexiune D-Bus pentru RTKit la crearea contextului
și ce alocă libdbus nu se eliberează.

**Control:** cu bus-ul de sesiune scos și cel de sistem trimis spre un socket inexistent, scade la
1.182 octeți / 9 înregistrări — dar tot pe același drum. Un bus accesibil mărește scurgerea, nu o
declanșează.

**De ce e verde upstream pe exact același comit** (pipeline `1732686` pe `69187d4cdf`, 64/64 success):

* **valgrind — dovedit.** Jobul lor **nu construiește** `libpipewire-module-rt`. În jurnalul lor:
  `No module "libpipewire-module-rt" was found` și `skipping unavailable module`. Jobul n-are
  `meson compile`, iar `meson test` construiește doar dependențele testelor — **234 de ținte** față
  de 1173 la noi. Drumul care pierde memorie nu se execută acolo. Artefactul lor confirmă:
  `definitely lost: 0 bytes in 0 blocks`, `suppressed: 0`.
* **ASan — nedeterminat.** Acolo explicația nu ține: jobul lor rulează `meson compile` complet,
  `module-rt.c.o` chiar se compilează (`[519/1171]`), modulul apare în configurația încărcată în
  jurnalul lor de test, nimic nu spune că a fost sărit, și totuși zero ieșire LeakSanitizer. **Nu am
  determinat de ce.** Ar lămuri-o o reluare cu `detect_leaks=0` și una fără D-Bus accesibil.

#### WirePlumber, așa cum îl compilează ei

PipeWire compilat cu **opțiunile lor** (inclusiv `-Dtest=enabled`, `-Dv4l2=disabled`) și **instalat
într-un prefix**, apoi WirePlumber contra lui — nu contra celui de sistem. Verificat că s-a legat de
`libpipewire 1.7.0` din prefixul nostru, nu de `1.0.5` al distribuției.

	wireplumber contra pipewire-curat   55 Ok, 0 Fail
	wireplumber contra pipewire-pr      55 Ok, 0 Fail

#### Peste granițele de subsistem, cu uneltele lor

* **`pipewire-v4l2`** — shim-ul `LD_PRELOAD` care arată nodurile PipeWire ca `/dev/video*`, rulat prin
  wrapper-ul lor în modul `PW_UNINSTALLED=1`. Camera și `vivid` apar corect prin el, identic pe
  ambele variante. **Dar nu discriminează pentru !2950:** shim-ul raportează un set fix de formate
  (`MJPG`, dimensiuni discrete) în loc de `EnumFormat`-ul nodului, deci diferența de dimensiune
  implicită nu se vede prin el. Rămâne verificare de neregresie, nu probă țintită.
* **`pipewire-alsa`** — un client ALSA obișnuit prin pluginul PCM al PipeWire, într-un sink nul creat
  în daemonul privat, ca să nu se atingă placa de sunet reală. `speaker-test -c2 -t sine -l1` trece
  pe ambele: două canale, o perioadă completă, **11,073 s** pe curat și **11,066 s** pe cu-pr.
* `pw-dump` (43 de obiecte), `pw-cli info`, `pw-top -b -n1` — toate identice pe ambele.

#### Ce n-am reprodus, și de ce

`container_*` și `build_on_{ubuntu,debian,fedora,alpine}` (construiesc imagini de container),
`build_on_fedora_html_docs` + `pages` (documentație), `build_with_coverity` (cere jeton Coverity),
`bluez_tests` (cere KVM și un kernel pregătit; mașina n-are controller Bluetooth oricum),
`build_with_custom_options` (11 opțiuni × 2 valori = 22 de build-uri),
`build_meson_prerelease` / `build_meson_exact_release` (instalează versiuni anume de meson prin pip;
amândouă sunt `allow_failure: true` la ei).

#### Două defecte în bancul meu, găsite tot aici

Matricea a rulat fără `--print-errorlogs` și ștergea directorul de build, deci prima dată știam **că**
pică cele șase, nu **de ce** — a trebuit recompilat. Iar scriptul de reluare copia
`meson-logs/testlog.txt`, dar pentru un setup cu nume meson scrie `testlog-valgrind.txt`, așa că
jurnalul de valgrind s-a pierdut a doua oară. Diagnosticul a venit până la urmă din rulări manuale
directe, nu din banc.

### 3.3i 🔵 25 august — trecere peste tot unde am scris, nu doar peste ce am trimis

Diferența față de trecerile de dinainte: locurile n-au mai fost luate dintr-o listă ținută de mână,
ci **enumerate din evenimentele contului** (`/events?action=commented`). Asta a scos la iveală și un
tichet pe care nu-l aveam pe listă (`#4863`) și, mai important, un răspuns pe care îl ratasem.

**1. Cineva ne-a răspuns pe [#4797](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/4797)
acum o săptămână și nu observasem.** `Be` — raportorul, cel cu `x264enc` și două webcam-uri USB — a
scris pe **18 august** (nota `3619586`):

> Thanks for digging into this and working on a fix! I'll try your suggestions in the next week or
> so and report what happens.

E răspuns direct la comentariul nostru din 15 august, care leagă #4797 de #5363 și îi arată !2935.
**Nu e nimic de răspuns și nu e nicio decizie de luat**: a spus că încearcă !2935 și revine cu
rezultatul, deci mingea e la el. Singurul lucru care contează e că, de pe 18 august, cineva din
afară testează patch-ul — al doilea semnal de genul ăsta pe !2935, după cel de la `rmader`.

De ce l-am ratat: trecerile din 23 și 24 august s-au uitat la MR-uri și PR-uri, adică la ce am
*trimis*, nu la tichetele unde doar *comentasem*. Contoarele de pe MR-uri nu se mișcă de la un
răspuns pe un tichet.

**2. [#5431](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/5431) a fost închis** de
`wtaymans` pe 24 august la 13:04, adică exact în minutul în care a fost integrat !2954. Era prevăzut
— nota de mai jos din secțiunea 3.2 spunea „dacă upstream ia doar comitul 1, #5431 se închide
oricum" — dar faptul în sine e nou. **Nu acoperă !2963**, care rămâne deschis și are cauză proprie:
măsurat pe 24 august pe master-ul de azi (deci cu !2954 înăuntru), fără !2963 camera de test
`failctrl` **nu apare deloc** în graf.

**Restul: zero mișcare peste tot.**

| Loc | Stare la 25 aug | Ultima mișcare străină |
|---|---|---|
| facetimehd `#328`…`#334` | toate `OPEN`, `mergeable: clean`, **zero** review-uri, **zero** comentarii inline, zero comentarii noi | `patjak`, **17 aug** |
| facetimehd master | `364b1c6` | **30 iunie** |
| pipewire `!2935 !2950 !2951 !2963` | zero note noi, **zero aprobări**, emoji neschimbat (👍 `rmader` doar pe !2950) | `pobrn` pe !2950, **15 aug** |
| !2950, cele două fire ale lui `pobrn` | tot **nerezolvate**; fără răspuns la nota editată pe 23 aug | 15 aug |
| `#4665` (reproducătorul postat ieri) | nota noastră e tot singura | — |
| `#5363` / `#2489` / `#4174` / `#4863` | ultima notă e a noastră în fiecare | 15–16 aug |
| wireplumber `#972` / `#986` | amândouă închise, neschimbate | 15 iul / 19 aug |
| snapshot `#367` / `!464` | **#367 închis de noi pe 8 sep** (reparația intrase în PipeWire); `!464` nemerged și neatins din 8 aug | `msandova`, 8 aug |
| `snd_hda_macbookpro #187` / `#189` | neschimbate | `davidjo`, **5 iul** |
| serie `linux-media` (RESEND 20 aug) | toate 5 patch-urile `new`, **zero comentarii** | — |
| notificări GitHub / todo-uri GitLab | **0** / **0** | — |

### 3.3j 🔵 25 august — `patjak` a integrat primele două PR-uri; cinci rămân

Prima mișcare a întreținătorului de `facetimehd` de la răspunsul din 15 august. **#328 și #330 au
intrat în `master`**, la 25 august dimineața:

| PR | Integrat la | Comit de îmbinare | Ce a intrat |
|---|---|---|---|
| [#328](https://github.com/patjak/facetimehd/pull/328) | **06:53Z** | `fad52fa07` | `6a1b5f2` *cap the buffer count with FTHD_BUFFERS, not a literal 4* + `e82e363` *add the missing break after the auto white balance case* |
| [#330](https://github.com/patjak/facetimehd/pull/330) | **07:51Z** | `b7bddfe9b` | `2713264` *isp: assign y1 in the crop command* |

**Nu s-a schimbat nimic în ele.** Verificat cu `patch-id --stable`, comit cu comit, între ramurile
noastre și `master`:

| Comit | `patch-id` trimis | `patch-id` în master |
|---|---|---|
| `6a1b5f2` | `12cb2183ea2e` | `12cb2183ea2e` |
| `e82e363` | `1df5aabe0a4f` | `1df5aabe0a4f` |
| `2713264` | `4419338d8dac` | `4419338d8dac` |

Îmbinări adevărate, nu `squash` și nu rebazare — autor și mesaje păstrate. **Zero comentarii** la
integrare: le-a luat fără să scrie nimic, deci nu e nimic de răspuns.

**`master` s-a mutat prima oară din 30 iunie:** `364b1c6` → `54fb8f2`. Între ale noastre a intrat și
`#335` al lui `vicamo` (`05b8f99`, *omit filling format description when >= v4.2*), tot azi.

**Cele cinci rămase se aplică în continuare curat.** Testat cu `merge-tree --write-tree` pe
`54fb8f2`, plus toate perechile cu vecinul `#337`, care e încă deschis:

| PR | Comituri | Pe `master`-ul nou | Cu `#337` | Fișiere |
|---|---|---|---|---|
| #329 | 1 | curat | fără conflict | `fthd_isp.c`, `fthd_v4l2.c` |
| #331 | 2 | curat | fără conflict | `fthd_v4l2.c` |
| #332 | 1 | curat | fără conflict | `fthd_v4l2.c` |
| #333 | 2 | curat | fără conflict | `fthd_buffer.c`, `fthd_v4l2.c` |
| #334 | 2 | curat | fără conflict | `fthd_isp.c` |

`#334` își păstrează cele două comituri: `mdelay`→`msleep` a plecat din #328 la #334 pe 23 august,
deci n-a intrat acum cu #328 și nu s-a dublat nimic.

**În rest, peste tot, zero mișcare.** Aceeași enumerare din evenimentele contului ca ieri
([3.3i](#33i--25-august--trecere-peste-tot-unde-am-scris-nu-doar-peste-ce-am-trimis)), plus
GitHub, patchwork și GNOME:

| Loc | Stare | Ultima mișcare străină |
|---|---|---|
| pipewire `!2935 !2950 !2951 !2963` | zero note noi, **zero aprobări**, 👍 `rmader` doar pe !2950 | `pobrn` pe !2950, **15 aug** |
| !2950, cele două fire ale lui `pobrn` | tot **nerezolvate** | 15 aug |
| `#4665` | nota noastră e tot singura | — |
| `#4797` | `Be` tot n-a revenit cu rezultatul testului (a zis „în vreo săptămână", pe 18 aug) | 18 aug |
| `#5363` `#2489` `#4174` `#4863` | ultima notă e a noastră în fiecare | 15–16 aug |
| `#5431` | închis de `wtaymans` pe 24 aug | 24 aug |
| wireplumber `#972` `#986` | închise, neschimbate | 15 iul / 19 aug |
| snapshot `#367` / `!464` | **#367 închis de noi pe 8 sep** (reparația intrase în PipeWire); `!464` nemerged și neatins din 8 aug | `msandova`, 8 aug |
| `snd_hda_macbookpro #187` / `#189` | neschimbate | `davidjo`, **5 iul** |
| serie `linux-media` (RESEND 20 aug) | toate 5 `new`, **zero comentarii** | — |
| notificări GitHub / todo-uri GitLab | **0** / **0** | — |

### 3.3k ✅ 30 august — review-uri nepostate ale lui `patjak` citite, cele două patch-uri ținute rescrise, PR #338 trimis

Evenimentele contului `patjak` de pe GitHub arată și comentarii de recenzie care nu au fost niciodată
publicate (parte dintr-un review lăsat în ciornă) — vizibile prin `/repos/.../events`, invizibile prin
API-ul obișnuit de recenzii. Patru, toate din **25 august**, câte unul pe #329, #332, #333, #334, toate
spunând **același lucru** cu cuvinte diferite: codul nu trebuie să povestească istoricul schimbării, aia
e treaba mesajului de commit, nu a comentariului din sursă.

> „There is no need to explain what the code used to do here." (#329) · „Can you make this comment
> shorter?… there is no need to explain the history of the change in the code itself." (#333) · „There
> is no need to explain how the code was fixed here." (#332) · comentariul de la #334 poate fi șters de
> tot, se repetă din mesajul de commit.

Cele două patch-uri ținute la sertar (`patches/n-330b/`, redenumirea câmpurilor + crop-ul centrat)
aveau exact viciul criticat: comentariul din cod de la crop narra istoricul („used to do… that is what
the old hardcoded 1280x720 got wrong"), iar mesajele de commit cărau tabele de măsurători întinse.
Recalibrate pe stilul chiar acceptat de el la #330 (`271326499`): un paragraf, un fragment mic de cod,
fără tabel.

**Rescrise prin git, nu prin editare de text** — commit-urile refăcute de la zero (`git commit -F`),
nu `rebase -i`, ca să nu existe risc de dezacord între antet și diff:

| | înainte | după |
|---|---|---|
| comentariul din cod (crop) | 10 rânduri, istoric | 3 rânduri, timp prezent |
| mesaj commit (redenumire) | 5 paragrafe + tabel | 2 paragrafe |
| mesaj commit (crop) | 5 paragrafe + tabel de măsurători | 2 paragrafe |

**Codul funcțional neatins** — verificat linie cu linie față de versiunea deja testată pe hardware:
singura diferență e comentariul. Numerotarea fișierelor corectată `2/3, 3/3` → `1/2, 2/2`, fiindcă
partea 1 din seria originală de trei (fix-ul `y1`) e deja în `master` prin #330.

Retestat de la zero după rescriere: se aplică singure și cu toate cele cinci PR-uri deschise (zero
conflicte), compilează curat inclusiv sub `W=1`.

**Trimis** — ramură `crop-window` pe fork, [PR #338](https://github.com/patjak/facetimehd/pull/338),
două comituri. Descrierea e scurtă și trimite direct la promisiunea din #331: *„There is one more patch
not sent yet: the channel-start crop returns the top left corner of the frame at any size below the
sensor… I am holding it back rather than adding an eighth PR to the pile."* Zero comentarii, zero
recenzii la trimitere — normal, abia deschis.

### 3.3l ✅ 30 august — masterul de azi, pe amândouă mașinile, cap-coadă, cu camera reală

**PipeWire și WirePlumber s-au mai mișcat**: `69187d4cd` → `adad3f54d` (+18 comituri), WirePlumber a
lansat **0.5.16** (`5019de2a` → `ec59fa56`). Cele patru MR-uri (`!2935 !2950 !2951 !2963`) tot aplicate
curat, tot fără nicio mișcare străină.

**Lenovo — un incident real, prins din timp a doua oară.** `make clean` urmat separat de `make modules`
pentru facetimehd, pe acest kernel, intră într-o buclă recursivă de Kbuild (`need-builtin=1
need-modorder=1`) — **2421 procese `make`** la al doilea episod, memorie epuizată. Primul episod a
înghețat mașina de tot (fără reacție la tastatură USB, ecran, sau consolă — power-off dur, recuperat
fizic). Al doilea a fost prins la 431 MiB disponibil și oprit cu `kill -9` pe tot grupul de procese,
înainte să se repete. Cauza, izolată: **nu `W=1`, ci `clean`** — o singură invocare `make modules`,
fără `clean` niciodată, pe clonă proaspătă, a mers curat de fiecare dată, inclusiv sub `W=1`. Instalat
`earlyoom` (nu exista deloc pe mașină) ca plasă de siguranță permanentă, activă la fiecare boot de-acum.

**Bancul de pe Lenovo reconstruit din zero**, `wt-curat`/`wt-pr` (worktree-uri separate, ca înainte),
`52/52` + `52/52` (aceleași nume de test, nu doar același număr) + `55/55`, zero avertismente noi.
Identitatea binarului chiar încărcat verificată cu md5, nu doar presupusă.

**MacBookPro14,1 — aceeași verificare, plus camera reală.** Bancul din `~/.cache/pipewire-5363/verif-mr`
era blocat la aceleași comituri vechi ca Lenovo dinainte de actualizare — adus la zi, worktree nou
`wt-pr` creat acolo (nu exista separarea gol/cu-patch). Build curat pe amândouă variantele
(`488/488` + `962/962` + `160/160` ținte, zero avertismente), teste `52/52` + `52/52` + `55/55`.

**Plus, pentru prima oară, un test funcțional cu camera reală** (facetimehd live, DKMS, neschimbat):
matricea de hold la `hold=1/4/8/12/16` — pe master gol, blocaj total (4 cadre, mereu, din hold=4 în
sus), cu cele patru MR-uri, salvat complet (89–115 cadre). Confirmare directă pe hardware-ul țintă,
lucru pe care Lenovo nu-l putea oferi vreodată (are doar UVC).

**facetimehd, compilare separată** (fără să ating `/usr/src/facetimehd-0.7.0.1`, sursa DKMS activă):
master gol și master+cinci PR-uri+cele două patch-uri (10 comituri, zero conflicte), ambele curate,
inclusiv sub `W=1` — aceleași două avertismente pre-existente (`fthd_drv.c:134`, `fthd_isp.c:663`),
zero noi.

**Testare reală, cu schimbare temporară a modulului activ** — folosit bancul deja existent din
`fthd-masuratori/unelte/ruleaza.py` (marcaj `MODULE_VERSION`, verificare de identitate înainte de
măsurare, nu presupunere). Două variante noi înregistrate, `v-master-30aug` și `v-tot-30aug`:

| măsurătoare | master | combinație (5 PR + 2 patch) |
|---|---|---|
| `REQBUFS` cu `USERPTR` | acceptat | **refuzat** (`EINVAL`) |
| timp `STREAMON` | 1078 ms | **297 ms** |
| avertismente kernel | 8 | **0** |
| controale la `STREAMON` | A≈D — pierdute (126.86/126.75) | **A≈C** — păstrate (29.06/28.77) |
| crop, corelație colț stânga-sus | 0.96 | **0.23** |
| crop, corelație centru | 0.24 | **0.65** |
| lățimi impare acceptate | 12 | **0** |
| contradicții `ENUM_FRAMEINTERVALS` | 4 | **0** |
| santinelă buffer nealiniat | trece (bug) | **refuzat la toate 4 offset-urile** |

Toate opt defectele măsurate, reparate — exact cifrele din campania inițială, reconfirmate pe
masterul de azi. Modulul original restaurat (`rmmod` + `modprobe`) și verificat sănătos: firmware
încărcat curat, `/sys/module/facetimehd/version` inexistent (dovadă că nu mai rulează o variantă
marcată de-a noastră).

**După trimiterea PR #338**, re-verificare live, nu din fișiere locale: clonă proaspătă, cele șase
PR-uri trase direct de pe GitHub (`pull/N/head`), toate zece comituri se combină fără conflicte,
`patch-id` identic cu ce fusese testat înainte de push (o nepotrivire aparentă la prima verificare
s-a dovedit a fi o comparație greșită, cu o copie locală veche de pe Lenovo, dinainte de rescriere —
corectată), compilare curată inclusiv `W=1`, `insmod`/`rmmod` fără nicio eroare.

### 3.3o ✅ 7–12 septembrie — cinci acceptări, o rescriere, și matricea de acoperire

Cronologia detaliată, cu fiecare măsurătoare, stă în jurnalul local
(`pipewire-5363/JURNAL.md`, care nu face parte din acest depozit). Aici doar ce schimbă starea:

**Acceptate.** `wtaymans` a luat !2963 (7 sep), !2985 (7 sep, la 2h28m după trimitere), !2935
(7 sep, după 38 de zile), !2950 și !2986 (9 sep). Cu ele, **issue-ul #5363 s-a închis**. Trei dintre
ele au fost culese și în ramura `1.6` și vin cu 1.6.9.

**Închis de noi.** !2980: după ce !2985 a rezolvat central partea care conta, `wtaymans` și `pobrn`
au spus amândoi că un client fără preferință trebuie să primească ceva conservator. Cifrele de
memorie din propria descriere susțineau poziția lor, nu pe a mea.

**Trimis.** !2998 — enumerarea v4l2 rescrisă ca `enumerate all + spa_pod_filter()`, **+23/−287**,
exact forma cerută de `pobrn` în #4842 (2025) și de `wtaymans` pe 8 sep. Enumerarea nefiltrată e
**identică bit cu bit** înainte și după, pe două mașini (778 și 789 formate). Costul, măsurat cu
`strace`: 174 → 272 de ioctl-uri pe o negociere, cu timpul neschimbat; partea de *cache* pe care o
menționa `wtaymans` **nu** e făcută, și scrie în descriere de ce.

**Driver.** Cinci PR-uri noi între 6 și 12 sep: #342 (`CREATE_BUFS`), #343 (unitățile ratei, cu un al doilea comit
care pune implicitul înapoi la 30 fps și face `G_PARM` să spună adevărul), #344, #345, #347
(`VIDIOC_G_SELECTION`). Toate cele nouă deschise plus #346 al lui `kurobeats` fuzionează fără
conflict și trec `v4l2-compliance` **48/48**, față de 45/48 pe master curat — `test Scaling` e al
lui #331, ambele eșecuri `CREATE_BUFS` sunt ale lui #342, verificat aplicându-l singur.

**Matricea de acoperire (12 sep, MacBookPro14,1).** Cinci configurații, cu control:

| | facetimehd | PipeWire | WirePlumber | reconfigurare | tampoane 4/8/16 |
|---|---|---|---|---|---|
| distro forky | 0.7.2 | 1.6.8-1 | 0.5.15-1 | 215 cadre, 3 pauze | 4/4/4 |
| stabil, control | master | ramura 1.6 | 0.5.17 | 213, 3 | 4/4/4 |
| stabil + ale noastre | master + toate + #346 | 1.6 + !2951 + !2998 | 0.5.17 | **351, 0** | 4/**4**/4 |
| master, control | master | master | master | 215, 3 | 4/4/4 |
| master + ale noastre | master + toate + #346 | master + !2951 + !2998 | master | **349, 0** | 4/**8**/4 |

Cele trei controale sunt **identice la fiecare măsură**, deci diferențele sunt ale patch-urilor
noastre, nu ale mișcării upstream. Iar #345 are efect **doar pe master**: pe 1.6 driverul dă tot opt
tampoane, dar clientul primește patru, fiindcă !2985 nu a fost cules acolo.

### 3.3p 🔵 16–18 septembrie — seria revizuită și republicată, bancurile auditate, ciornele PipeWire ținute local

**Seria facetimehd, revizuită pe 16 sep și republicată pe 17 sep** (tot ce s-a
făcut e în `pipewire-5363/JURNAL.md` §10, §15–17). Toate cele nouă
ramuri PR au fost actualizate într-un singur push atomic (`--force-with-lease`), 14 commit-uri în 9
teme. Seria completă: `v4l2-compliance` **57/57** fără avertismente; PipeWire
master `a7eb57adb` (conține !2998) 54/54 teste; WirePlumber master 57/57; fiecare ramură compilată
separat cu `W=1` (9/9, cu două avertismente preexistente).

| PR | Ce s-a schimbat față de versiunea trimisă înainte |
|---|---|
| #340 — PLL | **cod nou:** eroarea DDR e propagată până la funcția principală, care oprește inițializarea |
| #342 — `CREATE_BUFS` | **cod nou:** verificarea locurilor disponibile și a memoriei deja alocate (plafon 16 MiB) |
| #343 — rata cadrelor | **cod nou:** fără pierdere de precizie prin milisecunde, conversii mari protejate, schimbarea refuzată în timpul capturii |
| #344 — expunere | **cod nou:** starea internă se schimbă doar după ce firmware-ul acceptă comanda; ramura conține întregul #343 |
| #345 — opt tampoane | **cod nou:** indexul din mesajul de debug reparat (ieșea din tablou la sloturile 4–7) înaintea creșterii plafonului |
| #347 — dimensiunea senzorului | cod identic; scopul și legătura cu #331 explicate mai clar |
| #331 — rezoluții | cod identic; dependența de #347 și limitele de compatibilitate clarificate |
| #334 — așteptarea expunerii | cod identic; separarea dintre eliminarea așteptării active și reducerea duratei păstrată |
| #338 — decupaj central | cod identic; separarea redenumirilor de calculul decupajului păstrată |

„Cod identic” la ultimele patru înseamnă că nu aveau nevoie de o corecție funcțională, nu că ar fi mai
slabe. Până pe 18 sep, **niciun răspuns** de la `patjak` la vreunul (ultima lui activitate: 4 sep).

**Snapshot, pe master cu !2998:** două filmări 1296×736 decodabile (139 și 150 de cadre), dar cu pauze
de ~0,55 s. Toate șapte vin din renegocieri ale aceluiași format — comportamentul pe care îl repară
!2951. A/B-ul pe același master, cu și fără !2951, rămâne de făcut.

**Auditul bancurilor (16–17 sep, ambele mașini):** instrumentele mele aveau defecte reale — runner-ul
MacBook de la 05:44 nu transmitea opțiunile clientului, analizorul accepta orice eroare drept eșec de
alocare prezis și numea „OK” și rulări fără EOS, reîncercările amestecau negocieri în același caz,
selecția WirePlumber depindea de ordinea brațelor, reconfigurarea declara succes după o eroare,
numărătorul de cadre număra și pachete audio, iar pe Lenovo 12 probe vechi dădeau succes pe un socket
inexistent. Reparate (10 fișiere pe MacBook, 17 pe Lenovo) și reanalizate 953 de înregistrări:
**431** capturi cu EOS, **430** terminări de proces prezise, **38** eșecuri de alocare prezise, **54**
excluse. Rectificări: „640/640” e **639/640** (un caz cu 12 încercări); „zero rapoarte KASAN” nu
dovedește că driverul nu corupe memoria, doar că nu s-a detectat nimic în acele rulări. Rapoarte: jurnal §11–14.

**Ciornele de reparație PipeWire, ținute local (16 sep):** două comituri pe `2fd2d224c`
(`~/.cache/banc-mbp/wt-fix-16sep`, ramura `fix-tampoane-16sep`) — garda de index din `mmap_read()`,
care oprește căderea daemonului pe v4l2loopback, și tăierea preferinței la interval în `filter.h`,
care dă 8 tampoane în loc de 4 unui client fără setări. *(24 oct: garda a devenit !3013, acceptat; tăierea din
`filter.h` nu s-a trimis — problema tampoanelor a fost reparată central de !2985, acceptat pe 7 sep.)* **Netrimise, după regula lui Vik**: nimic nu
pleacă până nu sunt acoperite joburile CI, efectul asupra audio și ramura 1.6. Plan:
`pipewire-5363/fthd-masuratori/descrieri/PLAN-weekend-19-20sep.md`; rapoartele-ciornă sunt alături.

**19 sep — o zi lungă, totul măsurat înainte de trimitere** (jurnal: `pipewire-5363/JURNAL.md` §19–23):
- **Garda din `mmap_read()`**, separată de `filter.h`, a devenit **!3013**. Înainte a fost testată local pe ambele
  mașini (suita, ASan/UBSan, patru treceri, gdb, reproducere verbatim) și pe 1.6.9, unde e nevoie și de !2934.
  După primul review, comentariul din cod și mesajul au fost reformulate: e un ocol pentru un driver neconform.
- **!2951:** A/B-ul în Snapshot e făcut, apoi rebase și comentariu (vezi tabloul).
- **Testul de calibrare 1571 e făcut:** cu `1571_01XX.dat`, tenta pe foaia albă e cu 46% mai aproape de neutru,
  iar dungile scad cu 10%. Patch-ul facetimehd pentru senzorul `0x248` și nota de wiki (extragerea din Boot Camp,
  11 fișiere) sunt gata **local**, netrimise.
- **Cele 9 PR-uri facetimehd, testate separat pe hardware:** fiecare face doar ce spune descrierea. 11 reîncărcări,
  fără cădere.
- **20 sep — patch-ul `0x248` trimis** ca #348 și secțiunea de wiki publicată (commit wiki `050e214`).
- **20 sep — firul dungilor, închis cu răspuns.** Patru capturi de câte 400 de cadre (obiectiv acoperit, foi pe
  ecran, câmp plat luminos ×2): camera **are** un tipar fix pe coloane, dar de 0,08–0,29 unități de luma, dovedit
  prin două montaje fără nicio legătură (corelație +0,845, +0,907 după scoaterea alternanței pare/impare). Structura
  mare de pe scenele luminate (0,22) **nu e a camerei**. O captură a fost respinsă automat fiindcă scena s-a mișcat —
  verificarea de stabilitate a intrat în banc.
- **20 sep — firul „ce face Apple", închis.** Din binarul lui `AppleCamera.sys` (85 KB de cod): Apple trimite doar
  **șase** comenzi pe care driverul Linux nu le trimite, toate acționate din setările utilizatorului. Măsurate pe
  hardware: claritatea (0xa09) și saturația de culoare (0xa01) **nu fac nimic**; corecția de expunere (0x204) are
  efect puternic, dar nu e timp de expunere și nu e ținta AE, iar maparea în EV cerută de V4L2 nu e stabilită.
  **Nu se trimite nimic din firul ăsta.** Reglajul care conta stătea în fișierul de calibrare, deci în #348.
- **Issue-ul Range×Range** e refăcut cu o reproducere C verificată și **trimis ca #5481** (întrebare de politică, fără patch).

**21–24 sep — ce s-a întâmplat de atunci:**
- ✅ **!3013 e integrat în PipeWire master** — `682932a6f`, pe 22 sep la 08:21 UTC. `wtaymans` l-a rebazat el
  însuși peste șase commit-uri de master și l-a fuzionat, fără să ne ceară nimic; exact motivul pentru care nu
  rebazăm după fiecare commit străin. **Al treisprezecelea** patch PipeWire acceptat. **Nu** e cules în `1.6`,
  iar acolo ar avea nevoie și de !2934 ca să folosească la ceva.
- **`!2951` și `#5481` neatinse** — o notă, respectiv zero, ultima mișcare din 19 sep. Cele **zece** PR-uri
  facetimehd, neatinse din 17 sep (#348 din 20 sep); master-ul lui `patjak` e tot `c5c7fac`, din 5 sep.
- **facetimehd #349** (MacBookAir6,2, raportat de `rsramkis`): i-am arătat pe 21 sep că urma din kernel vine de la
  `wl`, nu de la facetimehd, iar căderea din Snapshot e în Mesa. A confirmat pe 22 sep: `broadcom-wl-dkms` fusese
  actualizat chiar în ziua aceea. A rămas deschis: el instalează `facetimehd-data`, dar tot vede
  `1871_01XX.dat (-2)`. Pachetul AUR chiar instalează fișierul (verificat în PKGBUILD), deci fie modulul a fost
  încărcat înainte de instalare, fie e altceva. Separat, **am găsit un bug vechi din 2015**: verificarea pentru
  MacBook Air compară `DMI_BOARD_NAME` cu „MacBookAir", dar pe firmware-ul Apple acolo stă identificatorul de
  placă (`Mac-…`), deci Air-urile cer `1871` în loc de `1771`. Ar trebui `DMI_PRODUCT_NAME`. **Netrimis.** *(24 oct: trimis ca
  [facetimehd #351](https://github.com/patjak/facetimehd/pull/351), acceptat pe 26 sep — `DMI_SYS_VENDOR` + `DMI_PRODUCT_NAME`.)*
- 🖥️ **Kernel 7.2.6+deb14** instalat pe 23 sep la 06:12, cu `linux-source-7.2` pus în aceeași tranzacție —
  regula din [secțiunea 6](#6--upgrade-de-kernel) a ținut. Toate cele trei module DKMS (facetimehd,
  snd_hda_macbookpro, v4l2loopback) construite pentru el; camera merge. Rulăm pe el din 23 sep 06:20.
  156 de pachete actualizate din 20 sep, între care PipeWire `1.6.9-1` și GNOME Shell/mutter 50.5.
- 📶 **Al doilea boot cu Bluetooth mort prins de detector**, pe 21 sep 08:45 (`bt-ab/la-110/`): aceeași semnătură
  (`0xfc18` timeout, `Reset failed (-110)`, adresă zero) și **din nou rebind-ul l-a readus**, fără power-cycle.
  Acum **n = 2**. Restul boot-urilor, sănătoase.
- 📶 **WiFi:** doar **2** evenimente `Invalid packet id` în patru zile — trendul în scădere ține.

**Tot pe 16 sep:** a opta moarte a MacBook-ului la reîncărcarea driverului ([8.2](#82-stare-de-fapt)) și
uneltele noi de depanare ([8.1](#81-instrumentarea-netconsole-panic-on-lockup-test-cu-blacklist--scoasă-de-pe-listă-30-august)).

### 3.3c 🔵 Auditul de declarare pe cele trei MR-uri PipeWire

Întrebarea care l-a declanșat: dacă !2950 se sprijinea nedeclarat pe un driver modificat local, are
și !2935 aceeași problemă?

| MR | depinde de driver modificat? | era declarat? |
|---|---|---|
| **!2950** | **da** — intervalul de dimensiuni vine din #331, încă în review | **nu** → corectat, cu trimitere la #331 și cu precizarea că `vivid` nu cere nimic |
| **!2951** | da | **da**, deja: „*by reverting one commit in its driver*" |
| **!2935** | **nu** | acum spune explicit că nu cere nimic out-of-tree |

La !2935 am procedat invers decât la !2950: în loc să adaug o precauție, am **eliminat îndoiala prin
măsurătoare**. Driverul publicat încărcat direct (identitate verificată: `Discrete 1296x736`,
`TRY_FMT(321) → 321`), pragul cade în același loc:

| cadre ținute | driver publicat | driver cu patch-urile noastre |
|---|---|---|
| 1 / 2 / 3 | 146 / 145 / 146 | 145 / 144 / 145 |
| **4** | **4 cadre, mort la t=1,26 s** | 4 cadre, mort la t=1,29 s |
| 6 / 12 | 4 / 4 | 4 / 4 |

Pool-ul de patru e `FTHD_BUFFERS` al driverului, adică upstream. Precizat în descriere, fiindcă
preîntâmpină exact întrebarea pe care un recenzent și-o va pune după ce citește precauția din !2950.

Precizat tot acolo și că sursa I420 din proba cu `x264enc` era un `v4l2loopback`, nu o cameră, iar
pool-ul de acolo e 2–3, **sub pragul patch-ului** — altfel „2 frames, then dead" se putea citi ca
„patch-ul nu rezolvă cazul din #4797".

### 3.2h 🔵 17 august seara — #986: cauza găsită, și în alt loc decât credeau toți

**Primul răspuns de la un întreținător de WirePlumber.** `julian` a presupus în #986 că nodul
`vivid` *nu reușește să se activeze* și a cerut să testăm cu
[!876](https://gitlab.freedesktop.org/pipewire/wireplumber/-/merge_requests/876) — între timp
în master ca `35d5d199` — care face hook-ul `monitor/v4l2/create-node` asincron și raportează
eroarea activării.

Testat pe **Lenovo**, cu `35d5d199` luat prin cherry-pick **exact peste `bf2a473d`**, comitul pe
care fusese raportat bug-ul, ca să nu se schimbe decât o singură variabilă.

**Presupunerea lui e falsă.** Cu !876 aplicat nu apare niciun mesaj: activarea nodului reușește,
iar nodul chiar există în graf (`44 Video/Source v4l2_input.platform-vivid.0`). Eșecul e mai
târziu, în object manager:

```
wp-proxy  <WpNode:44> error res:-22 enum params id:2 (Spa:Enum:ParamId:Props) failed
wp-object-manager  on_proxy_ready: proxy activation failed: Object activation aborted
```

Lanțul complet, urmărit până la `ioctl`:

1. `spa_v4l2_enum_controls()` comută **doar pe `queryctrl.type`**, iar `VIDIOC_QUERY_EXT_CTRL`
   raportează un **array de întregi** ca `V4L2_CTRL_TYPE_INTEGER`. Măsurat pe controlul vinovat:
   `"S32 2 Element Array" type=1 elems=2 nr_of_dims=1 flags=0x1100 (HAS_PAYLOAD|…)`.
2. E înregistrat deci ca proprietate `Int` scalară.
3. `spa_v4l2_update_controls()` îl citește cu `VIDIOC_G_CTRL` → **EINVAL** (nucleul nu permite
   `G_CTRL` pe controale cu payload). Doar `EACCES` e tratat ca netatal.
4. `SPA_PARAM_Props` întoarce `-EINVAL` **în întregime**.
5. WirePlumber cere `WP_OBJECT_FEATURES_ALL` pe fiecare nod, deci activarea obiectului e
   abandonată → `node-added` nu se emite → `create-item.lua` nu vede nodul → `target not found`.

Deci **defectul e în PipeWire, nu în WirePlumber**, deși simptomul apare la WirePlumber.

Sondă scrisă ca să refacă exact selecția făcută de spa: din **53** de controale înregistrate pe
`vivid`, **exact unul** pică la `VIDIOC_G_CTRL`; pe camera UVC reală, **0 din 9**. De aceea numai
`vivid` e afectat — și de aceea am crezut o zi întreagă că e „zgomot în log".

**Reparație**, `~/pw-test/wt-ctrl` branch `v4l2-payload`, comit `216c897f5`, +7 linii: se sare
peste controalele cu `V4L2_CTRL_FLAG_HAS_PAYLOAD`. Flag-ul e păstrat și pe calea de rezervă
`VIDIOC_QUERYCTRL`, deci merge și pe drivere fără `QUERY_EXT_CTRL`.

A/B alternat, ambele variante din același comit și aceeași configurare meson, cu md5-ul
plugin-ului **chiar încărcat de daemon** citit din `/proc/PID/maps` la fiecare rulare:

| rulare | plugin | `enum_params` eșuat | session item | client |
|---|---|---|---|---|
| 1, 3 | master | 2 | 0 | `target not found` |
| 2, 4 | +patch | 0 | 1 | OK, 10 cadre |

Non-regresie pe camera reală: `pw-cli enum-params PropInfo` + `Props` pe UVC, master vs patch —
**ieșire identică**, 150 de linii. Pe `vivid`, singura diferență e dispariția intrării
`"S32 2 Element Array"`, adică exact controlul care nu putea fi citit oricum.

**A doua observație, pentru WirePlumber:** eșecul e complet mut la nivelul implicit de log —
`on_proxy_ready()` (`lib/wp/object-manager.c:780`) folosește `wp_debug_object`. !876 nu acoperă
cazul, fiindcă activarea din monitor reușește; nodul e aruncat după aceea. Un `wp_warning_object`
acolo ar fi făcut diagnosticul imediat — exact ce voia `julian` de la !876.

### 3.2i 🔵 17 august, târziu — auditul bancului cerut înainte de a crede rezultatul

Întrebarea pusă: *„verifică bancul a 11-a oară — ce te face așa sigur că defectul e cel
diagnosticat și că patch-ul e corect?"* Șase probleme găsite, una dintre ele gravă.

* **`git stash` întoarce 0 și când n-are ce pune deoparte.** Rețeta de construire a variantelor
  era `git stash && ninja && cp`. După ce patch-ul a fost **comis**, `git stash` n-a mai avut ce
  lua, `&&` a mers mai departe, și a copiat varianta patch-uită peste `/tmp/v4l2-master.so`.
  **Ambele „variante" erau același fișier.** Prins doar fiindcă tipăream md5-urile. Înlocuit cu
  `fa-variante.py`: fiecare variantă se face prin `git checkout <comit> -- <fișier>`, cu
  verificare **în sursă** înainte de compilare și cu asertarea că toate au md5-uri distincte.
* **Trei directoare de build erau învechite** — dar doar ca mtime: după rebuild complet,
  md5-ul fiecărui artefact e neschimbat. Măsurătorile anterioare n-au fost afectate, și în plus
  se vede că build-urile sunt reproductibile.
* **Sonda mea ocolea verificarea bancului** (`whichplugin.py`), fiindcă rula `gst-launch`
  direct. Reintrodusă.
* **`wt-ctrl` era configurat altfel** decât build-ul principal (`libcamera` pornit). Aliniat —
  și după aliniere, varianta „master" are `.text` și `.rodata` **identice la bit** cu plugin-ul
  build-ului principal, compilat separat din același comit. Deci brațul de control chiar e
  master-ul upstream.
* **`pkill -f` s-a potrivit iar cu propria mea linie de comandă** — a șasea oară în sesiune, de
  data asta omorându-mi sesiunea SSH în mijlocul unei probe.
* **`gst-launch` nu iese după `stream error`** — rămâne blocat; vechea sondă ascundea asta în
  spatele lui `timeout`.

**Probe construite ca să răstoarne diagnosticul**, cu predicțiile scrise înainte, două treceri, a
doua în ordine inversă:

| variantă | ce schimbă | rezultat |
|---|---|---|
| `log` | master + sondă în `update_controls` | pică, și spune **care** control: `ctrl_id=0098f90f errno=22`, unul singur |
| `tolerant` | master + `EINVAL` tratat ca `EACCES` — alt cod, controlul **rămâne** în `PropInfo` | **repară** → legătura e „enumerarea `Props` eșuează", nu „controlul a dispărut" |
| `sabotat` | fix + eșec forțat al enumerării | **strică la loc** → simptomul urmărește eșecul, nu vreun efect secundar al patch-ului |

Verificat și pe **WirePlumber master de azi** (`35d5d199`): master pică, fix merge, de două ori.

### 3.2j ⚠️ 17 august — o eroare în ce **postasem deja** pe #986

Auditul a scos la iveală că randul din raportul trimis —

> | 1.0.5 (Ubuntu) | 0.4.17 (Ubuntu) | implicit | **works** — links and streams, YUY2 320x180 |

— **nu se reproduce**. Cu reproducerea scrisă în același raport (`media.role=Camera`), `vivid`
pică la fel și pe stiva distribuției. Ce merge acolo e `pipewiresrc` **simplu**, fără proprietăți
de flux; aproape sigur asta măsurasem, fără să notez că schimbasem comanda.

Controlul care exclude explicația comodă („0.4.17 n-ar ști de rolul de cameră"): pe aceeași
stivă, **camera UVC reală merge cu exact aceeași comandă**.

Și atunci, o singură variabilă schimbată — daemon master + **WirePlumber 0.4.17 al
distribuției**, alternat de patru ori: cu plugin-ul master clientul pică, cu patch-ul merge.

**Concluzia corectă: defectul e în PipeWire și se vede pe fiecare versiune de WirePlumber
încercată.** Diferă doar cât de departe ajunge simptomul. Fraza din raportul postat, *„it is
neither the profile nor the PipeWire version"*, a fost dedusă dintr-un rând măsurat greșit și
trebuie corectată când răspundem. Corectarea e deja în draft.

### 3.2k 🔵 Câte drivere reale au defectul: **niciunul**

Căutat în `linux-source-7.1`, `drivers/media` + `drivers/staging/media`. Forma periculoasă e
precisă: un control **array** al cărui **tip de bază** e `INTEGER`, `BOOLEAN` sau `MENU` —
singurele trei pe care `spa_v4l2_enum_controls()` le înregistrează. Toate celelalte (`U8`, `U16`,
`U32`, `INTEGER64`, `STRING`, tipurile compuse) cad deja pe `default: goto next`.

Toate cele 14 fișiere cu `.dims`: `go7007` (U8), `tw5864` și `solo6x10` (U16), `si4713` (U32),
`vsp1` lut/clu (U32) și hgt (U8), `dw100` (U32), `hantro`/`rkvdec`/`visl`/`cedrus`/`mtk-vcodec`
(structuri compuse) — **niciunul atins**. Singurul din tot arborele e `vivid`, cu
`"S32 2 Element Array"` (`V4L2_CTRL_TYPE_INTEGER`, `.dims = { 2 }`). Chiar și celălalt array al
lui `vivid`, `"S64 5 Element Array"`, e `INTEGER64` și e deja sărit.

Din afara arborelui: `facetimehd` folosește numai `v4l2_ctrl_new_std` cu controale scalare;
`v4l2loopback` nu e instalat pe niciuna dintre mașini.

Confirmat și în nucleu de ce pică exact acolo: `ctrl->is_int = !ctrl->is_ptr && type !=
INTEGER64` (`v4l2-ctrls-core.c:2173`), iar `v4l2_g_ctrl()` întoarce `-EINVAL` dacă `!is_int`
(`v4l2-ctrls-api.c:797`). `WRITE_ONLY` dă `EACCES` — singurul caz pe care codul spa îl tratează.

**Deci severitatea pentru utilizatorul cu cameră reală e zero azi.** Ce rămâne: `vivid` e
driverul de test standard, folosit tocmai ca să se probeze stivele de cameră; codul e greșit
oricum, fiindcă un singur control necitibil dărâmă enumerarea `Props` a întregului nod; și
aceeași cădere apare fără niciun array — pentru un control `VOLATILE`, eroarea întoarsă de
`g_volatile_ctrl` al driverului se propagă până la `VIDIOC_G_CTRL` (`v4l2-ctrls-api.c:788`), deci
un driver USB care întoarce `-EIO` ar dărâma la fel toată enumerarea. De aceea varianta
`tolerant` merită propusă **pe lângă** sărirea controalelor cu payload, nu în locul ei.

### 3.2m 🔵 18 august — postat, și o corecție proprie: 1.0.5 **nu** arată defectul

Verificând reproducătorul **înainte** de postare, am dat peste ceva ce infirma o frază scrisă de
mine cu o zi înainte: *„codul fatal e în toate versiunile, în 1.0.5 e chiar mai rău"*. Codul chiar
e acolo, dar **defectul nu se manifestă pe 1.0.5**: enumerarea controalelor folosea un buffer de
pod **static**, care dă peste margine (`can't create Control 'Test Pattern' overflow 1080`) și se
oprește înainte să ajungă la controlul vinovat. Builder-ul dinamic a intrat cu `2c1ec7fa4`
(9 iulie 2024), prima versiune care îl conține fiind **1.3.81**.

Ce rămâne și ce cade:

* **Rămâne valid** experimentul decisiv — același daemon master, schimbat doar plugin-ul v4l2,
  rezultatul se răstoarnă și cu WirePlumber master, și cu 0.4.17.
* **Nu mai atribui nouă** eșecul clientului măsurat ieri pe stiva 1.0.5 + 0.4.17: acolo `Props`
  nu eșuează deloc, deci acel eșec are altă cauză, **neidentificată**. Nu l-am pus în ce am
  postat. Dacă îl scriam, trimiteam dezvoltatorii pe pistă greșită — exact ce voiai evitat.

Reproducătorul final e de două comenzi, **fără WirePlumber și fără client media**, și nu cere ca
`vivid` să fie singura cameră: `pw-cli enum-params <nod> PropInfo` arată `"S32 2 Element Array"`,
iar `pw-cli enum-params <nod> Props` întoarce `res:-22 (Invalid argument)`.

Postat ca **un** comentariu (nota `3619570`, 04:17 UTC) plus **o** editare a descrierii în patru
locuri: nota de sus, rândul retras, concluzia trasă din el, secțiunea „Where I stopped" (cu
tabelul de proprietăți, care era o pistă falsă) înlocuită cu „Cause", și rândul din „Versions".
Verificat după: comentarii **1 → 2**, toate cele trei afirmații vechi dispărute.

Textul postat: `results/NOTA-986-POSTAT.md`. **Patch-ul rămâne local**; MR-ul la PipeWire, cu două
comituri, abia după ce răspunde.

### 3.2n 🔵 18 august — toate patch-urile deschise, retestate pe master-ul de azi

Cerut: *„testează PipeWire master la zi cu patch-ul tău și ia și patch-urile trimise de noi care
așteaptă review, să vedem dacă mai sunt valabile și dacă fixează ce spun că fixează."*

Punctul de plecare, verificat înainte de orice măsurătoare: `origin/master` = `adfb948ec`, **n-a
mișcat**; cele trei MR-uri aduse prin `refs/merge-requests/N/head` (deci **exact ce văd
recenzenții**, nu ramurile mele locale); toate trei se aplică curat, **CI verde**, `mergeable`,
fără conflicte; iar cele cinci comituri se combină într-un singur arbore fără conflict.

| MR | ce pretinde | stock | cu patch | verdict |
|---|---|---|---|---|
| **!2935** | nu blochează fluxul când consumatorul ține bufferele | 4 cadre, mort la t=0,78 s (×2) | 53 și 65 cadre, ultimul la t≈5,9 s | **valid** |
| **!2951** | nu repornește fluxul la renegocieri inofensive | 3 pauze de ~715 ms (×2) | **0 pauze**, 119 cadre vs ~90 | **valid** |
| **!2950** SPA | implicit = nativul, pasul e pasul | `16x16`, pas `16384x8640` | `1280x720`, pas `2x2` | **valid** |
| **!2950** GStreamer | clientul fără preferință primește implicitul | `16x16` | `720x576` / `1280x720` | **valid** |
| **v4l2-payload** | `vivid` devine utilizabil | `Props` EROARE, `target not found` | `Props` DATE, 74 cadre | **valid** |

Fiecare rând alternat, cu identitatea verificată la fiecare rulare (daemonul din
`/proc/PID/maps`, plugin-ul GStreamer prin `whichplugin.py`). Punct de funcționare de control la
!2935 (`hold=1`, care trebuie să meargă peste tot): 78 / 45 / 78 cadre. !2951 **nu** repară
blocajul și !2935 **nu** repară repornirile — fiecare face exact ce spune, nici mai mult.

Partea GStreamer a lui !2950 măsurată pe **două** configurații native diferite ale lui `vivid`
(HDMI 1280x720 și TV 720x576): valoarea urmărește `CROP_BOUNDS` în ambele. Iar în arborele
combinat, `vivid` devine utilizabil **și** primește dimensiunea nativă în aceeași rulare — deci
patch-urile nu se încurcă.

**Ce a prins bancul de data asta:** stare de plecare greșită (rămăsese `vivid` singura cameră, de
la verificarea reproducătorului, deci prima calibrare a dat `target not found` peste tot);
un filtru pentru `EnumFormat` care nu se potrivea cu nimic în **ambele** brațe; și `spa-ctrl`
rămas cu varianta de probă. Toate trei prinse înainte să producă un număr fals. La final,
`verifica-bancul.sh` iese 0 pe toate cele opt verificări, cu zece directoare de build la zi.

**Două capcane noi de la `vivid`**, salvate și în memorie: intrarea 3 (HDMI) livrează **un singur
cadru** prin PipeWire, fiindcă cere DV timings pe care sursa v4l2 nu le tratează (driverul direct
dă 30 de cadre repede) — pentru numărat cadre se folosește intrarea 1 (TV), unde ies 99 în 4 s;
iar intrarea 0 (webcam) merge sub 1 fps chiar la nivel de driver.

Măsurători complete: `results/MATRICE-18aug.md`. **Nimic nu s-a trimis**: patch-ul v4l2 rămâne pe
`wt-ctrl:v4l2-payload`, MR-ul abia după ce răspunde `julian`.

### 3.2o 🔵 19 august — tichetul mutat în PipeWire (#5431), și un fix propus de upstream identic cu al nostru

`wireplumber#986` a fost **închis și mutat** de `julian` în `pipewire#5431` pe 18 aug 12:43 UTC
(`moved_to_id=155435`), cu descrierea și nota noastră intacte. Două lucruri noi acolo:

- **`julian`** confirmă diagnosticul și explică de ce mesajul din object manager stă la `debug`:
  a fost coborât intenționat (`3fa4165513`), fiindcă apare normal când clienții creează și distrug
  noduri repede. Propune, în schimb, un semnal `"object-error"` în object manager, ca monitorul V4L2
  să avertizeze doar pentru nodurile video — cc `gkiagia`. E design pe partea lor; punctul nostru
  („e tăcut la nivelul implicit") a fost preluat, nu respins.
- **`pobrn`** propune, într-un comentariu, exact schimbarea pe care o măsurasem:
  `if (queryctrl.flags & (V4L2_CTRL_FLAG_DISABLED | V4L2_CTRL_FLAG_HAS_PAYLOAD))`. Aceeași funcție,
  același loc, același predicat — noi îl pusesem ca `if` separat, el l-a împăturit în cel existent.
  **Nu e alt fix, e același fix.** Confirmare independentă, nu divergență. Antetul lui de hunk
  (`@@ -1439,7 +1443,7 @@`) nu se potrivește cu master, deci e o sugestie scrisă din arborele lui,
  nu un patch trimis: **nimeni nu a deschis MR** (verificat prin API — niciun MR legat de #5431 în
  afară de `wireplumber!876`, deja merged).

**Ramura pregătită:** `wt-ctrl:v4l2-payload-v2`, peste `adfb948ec` (master n-a mișcat nici azi),
două comituri: `23f742e59` *do not expose compound controls as props* (forma lui `pobrn`, cu
`Suggested-by:`) și `c940697ce` *keep reading the other controls when one cannot be read*.
Patch-uri exportate în `pipewire-5363/patches/5431/`, descrierea MR-ului în
`results/MR-5431-DESCRIERE.md`. *(Directorul a dispărut pe 24 august: primul comit e în master ca
`6734d69c8`, al doilea a devenit !2963 și stă acum în `patches/deschise/2963/`.)*

**Trimis pe 19 august ca [!2954](https://gitlab.freedesktop.org/pipewire/pipewire/-/merge_requests/2954)**
— ramura `v4l2-compound-controls` pe fork, țintă `master`, `mergeable`, fără conflicte, `+15 -11`
într-un singur fișier. Referința a apărut automat pe #5431 (`mentioned in merge request !2954`),
numărul de comentarii a rămas 4 — nicio postare stivuită. Push-ul s-a făcut prin HTTPS cu un
credential helper care ia jetonul **din mediu** (`/tmp/cred.sh`), fiindcă portul 22 către
`gitlab.freedesktop.org` e blocat din rețeaua asta și Lenovo-ul n-are cheie SSH; jetonul n-a atins
nici linia de comandă, nici vreun fișier.

**CI verde pe MR:** pipeline-ul `1729503`, 62/62 joburi trecute.

**Întărirea comitului 2, 19 august — cerută fiindcă e plauzibil ca upstream să ia cauza dar nu și
efectul.** Argumentul „orice control VOLATILE poate pica" suna a speculație; l-am transformat în
dovadă, din sursa nucleului 7.1:

- `get_ctrl()` are **patru** căi de eșec, dintre care doar două se văd **înainte** de citire:
  compound (comitul 1) și `WRITE_ONLY` (scutit din 2017). Celelalte două — controlul dispărut și
  `VOLATILE` — se văd doar la citire, deci nu există filtru posibil.
- Din **40** de handlere `g_volatile_ctrl` înregistrate în `drivers/media`, **11** au cale reală de
  eroare (nu `default: return -EINVAL` de neatins): `ov5648`, `ov7740`, `ov965x`, `mt9m114`,
  `vd55g1`, `vd56g3` propagă eroarea de citire I2C; `pwc` una USB; **`s5c73m3` întoarce `-EBUSY`
  cât timp senzorul nu e alimentat** — stare perfect normală.
- **`uvcvideo` nu înregistrează niciun `ctrl_handler`.** Lanțul verificat în sursă:
  `VIDIOC_G_CTRL` → `v4l_g_ctrl()` → (ambele `ctrl_handler` NULL) → `ops->vidioc_g_ext_ctrls` =
  `uvc_ioctl_g_ext_ctrls` → `uvc_ctrl_get` → `uvc_query_ctrl(UVC_GET_CUR)` → `usb_control_msg()`.
  Deci pe **orice webcam USB** citirea unui control e un transfer USB, iar un stall/timeout face azi
  să pice toată enumerarea `Props` și, prin ea, activarea nodului.

Descrierea MR-ului **editată** cu asta (nu comentariu nou — numărul de comentarii 0 înainte și după).
Ce rămâne declarat nemăsurat: n-am reușit să fac un dispozitiv de aici să pice așa, și scriu asta
explicit în MR. Dacă upstream ia doar comitul 1, #5431 se închide oricum, iar comitul 2 se
repropune separat — acum cu driverele numite, nu cu un raționament.

Pipeline-ul de pe ramura fork-ului (`1729499`) **eșuează la etapa `container`** — nu din cauza
codului: *„Looks like you don't have enough privileges"*, [fd.o#540](https://gitlab.freedesktop.org/freedesktop/freedesktop/-/issues/540),
fork-ul n-are voie să construiască imagini. Pipeline-ul MR-ului (`1729503`) rulează în contextul
oficial și acolo etapa `container` a trecut.

**Măsurat pe Lenovo, kernel 7.0.0-29, `vivid n_devs=1 node_types=0x1` singura cameră**, fiecare
comit separat și amândouă, secvența rulată și în ordine inversă — rezultat identic de ambele dăți:

| plugin | enum `Props` | session item | client cameră |
|---|---|---|---|
| master `adfb948ec` | eșuează, -EINVAL | 0 | `target not found` |
| numai comitul 1 | ok | 1 | 10 cadre |
| numai comitul 2 | ok | 1 | 10 cadre |
| amândouă | ok | 1 | 10 cadre |

**De ce e nevoie de amândouă, deși oricare singur ascunde simptomul.** Diferența se vede în ce
rămâne expus, nu în dacă merge camera:

| | `PropInfo` pe vivid | `Props` pe vivid |
|---|---|---|
| master | 1001 linii (include `"S32 2 Element Array"`) | **eroare** |
| comitul 1 | 990 linii — controlul dispare | 111 linii |
| comitul 2 | 1001 linii — controlul **rămâne** | 113 linii, controlul raportează `Int 0` |

Comitul 2 singur repară efectul și lasă în graf o proprietate care minte: un `Int` scalar cu min/max
din array, care citit dă mereu 0 și scris nu face nimic. Comitul 1 e cauza; comitul 2 e raza de
explozie — orice control VOLATILE al cărui `g_volatile_ctrl` întoarce eroare (orice `errno`, e la
latitudinea driverului) omoară la fel toată enumerarea.

**Neregresie pe cameră reală:** pe UVC, `PropInfo` și `Props` sunt **identice octet cu octet** cu și
fără cele două comituri, măsurat intercalat (master / patch / master / patch). UVC-ul nu are niciun
control cu payload, deci comitul 1 nu are ce scoate.

**Review propriu pe patch, cerut înainte de trimitere — un defect găsit în el.** Comitul 2 punea
`c->value = 0` când citirea eșua. Dar `spa_v4l2_enum_controls()` inițializează fiecare control cu
`queryctrl.default_value` (l. 1456), deci zeroizarea **arunca valoarea implicită** și raporta 0 —
care nu e neapărat în intervalul anunțat de control. Corectat: se lasă valoarea în pace, deci
rămâne ultima citită cu succes, sau implicita. Măsurat direct pe vivid, controlul cu payload citit
fără comitul 1: `Int 0` înainte, **`Int 2`** (implicita lui) după. Comitul 2 e acum `c940697ce`;
binarul reconstruit are md5-ul măsurat `b25de7404f9b`. Pe UVC, tot identic octet cu octet — camera
aia n-are niciun control write-only sau volatile, deci comitul 2 n-are ce schimba acolo.

Restul review-ului, verificat în sursa nucleului 7.1 (`linux-source-7.1`), nu presupus:
`v4l2_query_ext_ctrl_to_v4l2_queryctrl()` copiază `to->flags = from->flags` **verbatim**, deci
`HAS_PAYLOAD` se vede și prin `VIDIOC_QUERYCTRL`-ul vechi — și fără verificarea noastră un control
compound ar fi ajuns înregistrat cu min=max=step=0, fiindcă acolo conversia le pune pe 0 pentru
tipurile compound. `get_ctrl()` confirmă cele trei căi: `!is_int` → `-EINVAL`, `WRITE_ONLY` →
`-EACCES`, iar pentru `VOLATILE` întoarce **exact** ce întoarce `g_volatile_ctrl` al driverului.
`V4L2_CTRL_FLAG_NEXT_COMPOUND` e în cod din 2017 (`e5e360d5d`, Wim), nu adăugat intenționat pentru
suport compound — deci alternativa „scoate NEXT_COMPOUND" ar merge și ea, dar e mai fragilă:
verificarea pe flag prinde și calea `QUERYCTRL`. Singurul apelant al lui
`spa_v4l2_update_controls()` e `v4l2-source.c:322`; după comitul 2 funcția mai poate eșua doar dacă
`spa_v4l2_open()` eșuează — adică exact cazul în care eșecul chiar înseamnă ceva.

Verificări de banc, făcute explicit: cele patru variante generate prin `git checkout <comit> --`, cu
aserțiuni în sursă (numărul de `HAS_PAYLOAD` și prezența căii fatale) și md5-uri distincte; md5-ul
chiar încărcat de daemon **și** de wireplumber citit din `/proc/PID/maps`; după corectarea mesajelor
de comit, binarele reconstruite din SHA-urile finale au **exact md5-urile măsurate** — deci ce se
trimite e ce s-a măsurat. `verifica-bancul.sh`: verde, înainte și după.

### 3.2p 🔵 21 august — !2954 decuplat, și comitul al doilea măsurat pe un driver scris anume

**De unde a pornit.** Întrebarea pusă direct: din cele două comituri ale lui !2954, al doilea
repară cauza sau efectul, și mai e nevoie de el aici? Răspunsul scurt e că **pentru #5431 e efect**,
dar **are cauză proprie**, iar la momentul acela cauza aia era **nemăsurată** — scria chiar în
descrierea MR-ului: *„that part is not measured"*. Cu regula „nu trimitem nimic copt pe jumătate",
asta îl scotea din MR.

**Decuplarea.** `fork/v4l2-compound-controls` forțat de la `c940697ce` la `23f742e59`; comitul 2
păstrat pe ramura locală `v4l2-nonfatal-read`. Cele două hunk-uri sunt în funcții diferite, la 117
linii distanță (`spa_v4l2_enum_controls()` l. 1439 vs `spa_v4l2_update_controls()` l. 1556) — un
`cherry-pick` al comitului 2 pe `adfb948ec` a intrat curat, `1 file changed, 10 insertions(+),
10 deletions(-)`, ceea ce **dovedește** independența, nu doar o sugerează. Descrierea MR-ului
rescrisă (editată, nu postată peste); numărul de comentarii a rămas 0.

**Bancul, actualizat — și !883 chiar schimbă ce se măsoară.** WirePlumber `35d5d199` → `8cf44a43`,
care conține !883 și !861. Din !883, monitorul activează `Features.ALL` și **nu mai stochează nodul**
când activarea eșuează: pe un plugin nereparat camera nu mai apare deloc în graf, în loc să apară
inutilizabilă, iar eșecul se scrie la nivel **N**:

```
N wp-event-dispatche <WpAsyncEventHook> failed: Failed to activate V4L2 node
  v4l2_input.platform-vivid.0: Object activation aborted: enum params id:2 failed
```

Adică exact ce lipsea când raportasem #986 — atunci era mut. Poarta veche din `banc.sh`
(„camera prezentă") expira; acum acceptă și a doua stare terminală. Copie: `banc.sh.pre883`.

**Un defect de măsurare, prins înainte să conteze.** Coloana nouă „nod Video/Source" dădea **0
pentru toate** variantele, inclusiv cele care mergeau. Cauza: `pw-dump` are nevoie de
`SPA_PLUGIN_DIR` ca să găsească `support.system`; fără el eșuează tăcut, `json.loads` arunca, iar
`except` întorcea listă goală. Aceeași familie cu „un grep care nu găsește nimic nu e o măsurătoare".
Reparat: primește mediul bancului, iar o ieșire goală oprește proba.

**!2954 retestat pe `vivid`**, patru variante distincte prin md5, fiecare verificată în sursă pe doi
markeri independenți înainte de compilare, și verificată la rulare că e chiar cea încărcată de
**ambele** procese:

| plugin | enum Props | nod | eroare N | item | props | prop falsă | client |
|---|---|---|---|---|---|---|---|
| master | eșuează, -EINVAL | 0 | 1 | 0 | — | — | `target not found` |
| cauza `23f742e59` | ok | 1 | 0 | 1 | **257** | nu | 10 cadre |
| efect `b7aabe7ac` | ok | 1 | 0 | 1 | **258** | **`S32 2 Element Array`** | 10 cadre |
| ambele `c940697ce` | ok | 1 | 0 | 1 | **257** | nu | 10 cadre |

**257 vs 258** e dovada numerică că efectul singur doar maschează: proprietatea falsă rămâne expusă.
Non-regresie pe camera UVC reală, alternat master/cauza ×4: `PropInfo` `fc73087f1273` și `Props`
`6ae844c01873` identice în toate patru rulările.

**Driverul care eșuează la `G_CTRL`.** Cazul comitului 2 nu poate fi produs de nimic din casă:
singurul `g_volatile_ctrl` din `vivid` (`vivid-ctrls.c:426`) se termină în `return 0;`
necondiționat, iar o cameră UVC sănătoasă nu-ți blochează un transfer de control la comandă.
Sursele `vivid` nu există pentru kernelul de pe Lenovo (în `linux-headers` sunt doar `Kconfig` și
`Makefile`). Deci **`failctrl`** (`pipewire-5363/failctrl/`): dispozitiv V4L2 de captură minimal cu
trei controale, dintre care `V4L2_CID_GAIN` e VOLATILE și al cărui `g_volatile_ctrl` întoarce
`-EIO`. Drumul e cel real din kernel — `get_ctrl()` face `ret = call_op(master, g_volatile_ctrl);`
și duce errno-ul driverului direct în userspace. Verificat înainte de orice măsurătoare:
`--get-ctrl=gain` → `Input/output error`, `--get-ctrl=brightness` → `128`. Defectul se stinge la
cald prin `/sys/module/failctrl/parameters/fail`, deci există **control negativ pe același
dispozitiv**, iar fiecare rulare verifică întâi că injecția chiar se comportă cum s-a cerut.

| # | plugin | fail | enum Props | nod | item | client |
|---|---|---|---|---|---|---|
| 1 | master | 1 | eșuează | 0 | 0 | `target not found` |
| 2 | efect | 1 | ok | 1 | 1 | 10 cadre |
| 3 | **cauza** | 1 | **eșuează** | 0 | 0 | **`target not found`** |
| 4 | ambele | 1 | ok | 1 | 1 | 10 cadre |
| 5 | master | **0** | ok | 1 | 1 | 10 cadre |
| 6 | master | 1 | eșuează | 0 | 0 | `target not found` |
| 7 | efect | 1 | ok | 1 | 1 | 10 cadre |

Brațele alternate, nu în loturi. Rândurile 6–7 repetă 1–2 identic; rândul 5 e controlul negativ —
același plugin, același dispozitiv, defectul stins, merge.

**Rândul 3 e concluzia:** comitul 1 nu ajută deloc acolo. Cu un control volatil care eșuează, camera
e la fel de moartă ca pe master. Deci comitul 2 **nu e efectul comitului 1** — are cauză proprie, iar
acum e măsurată, nu citită din sursă. S-a verificat și afirmația din mesajul lui despre valoarea
păstrată: `gain` rămâne în `Props` cu **42**, implicitul stocat de `spa_v4l2_enum_controls()`, nu 0.

**Ce s-a greșit la origine, ca să nu se repete:** comitul 2 a fost scris și trimis pe baza unui
raționament citit din sursa kernelului, fără niciun dispozitiv pe care să eșueze. Raționamentul s-a
dovedit corect — dar asta se știe abia acum, iar între timp ținea ostatic un fix de o linie care are
`Suggested-by:` de la recenzent. Argumentul din sursă justifică o **investigație**, nu o trimitere.

**Reverificat pe kernelul nou.** Lenovo-ul a fost trecut pe `7.0.0-30-generic` — GRUB era **fixat**
pe `7.0.0-28-generic` prin `GRUB_DEFAULT`, deci upgrade-ul nu se lua singur; schimbat (copie:
`/etc/default/grub.bak-21aug`), `update-grub`, restart. Kernelul vechi purjat, `7.1.8-kasan`
(cel compilat de noi, [secțiunea 3.2f](#32f--kernel-de-depanare-pe-lenovo--kasan-lockdep-kfence))
păstrat și verificat că e încă în meniul GRUB. Șterse și cinci directoare rămase în `/lib/modules`
de la kerneluri demult scoase (`6.17.0-22/23/29/35`, `7.0.0-29`) — fiecare cu **zero** module și
fără `vmlinuz`, verificat înainte de ștergere.

`failctrl` recompilat pentru `7.0.0-30-generic`, cele patru variante de plugin reconstruite cu
**exact aceleași md5-uri** ca înainte, iar ambele probe rulate din nou: rezultatele de mai sus se
reproduc identic, rând cu rând. La fel și non-regresia pe camera UVC — `PropInfo` `fc73087f1273`,
`Props` `6ae844c01873` în toate cele patru rulări alternate.

Artefacte: `pipewire-5363/failctrl/failctrl.c`, probele în `pipewire-5363/scripts/`
(`fa-variante2.py`, `proba986b.py`, `probauvc.py`, `probafail.py`), raportul complet în
`pipewire-5363/results/PLAN-UPSTREAM-20aug.md` secțiunea 10. Comitul 2 **nu s-a trimis**.

### 3.2q 🔵 22 august — cele șapte PR-uri de facetimehd, măsurate pe camera reală

**De unde a pornit.** Modulul instalat prin DKMS se numește `facetimehd-0.7.0.1`, iar upstream
are tag-ul `0.7.0.3`. Întrebarea firească: am trimis patch-uri peste cod vechi, și poate unele
buguri au fost reparate între timp?

**Nu.** Numele e o etichetă, nu codul. Comparat octet cu octet, `/usr/src/facetimehd-0.7.0.1/`
are 13 din 17 fișiere identice cu tag-ul `0.7.0.3` și doar 11 cu `0.7.0.1`; `fthd_drv.c` și
`fthd_drv.h` sunt identice bit cu bit cu `0.7.0.3`. Cele 4 fișiere care diferă de `0.7.0.3`
diferă **pentru că sunt patch-urile noastre în ele** (#328…#333, nu și #334). Șirul `0.7.0.1`
vine dintr-o singură linie din `dkms.conf`; modulul compilat nu are câmp `version:` deloc,
pentru că driverul upstream nu apelează niciodată `MODULE_VERSION()`.

Iar `0.7.0.3` = `364b1c66` = HEAD-ul de pe master. Verificat prin API: **toate cele șapte PR-uri
au baza `364b1c6`**. Nimic nu s-a trimis peste cod vechi.

Între `0.7.0.1` și `0.7.0.3` sunt 6 comituri. Singurul care ne atinge zona e `98b55fd3` (Thomas
Shirley, citește rezoluția reală a senzorului). Nu repară nimic din ce reparăm noi — dimpotrivă,
patch-urile noastre **se sprijină pe** câmpurile `sensor_width`/`sensor_height` introduse de el.

**Ce s-a măsurat.** Trei module compilate din același depozit peste `364b1c66`, fiecare cu un
marcaj `MODULE_VERSION` adăugat după copierea surselor (singura linie adăugată, nu atinge cod
executat), verificabil din `/sys/module/facetimehd/version`. Rulătorul refuză să măsoare dacă
marcajul nu e cel cerut. Ordinea intercalată: master → tot → 328 → master.

| observabil | `v-master` (0.7.0.3 curat) | `v-tot` (cu patch-uri) |
|---|---|---|
| `S_FMT` cu lățime impară | **acceptă impare**: 321→321, 323→329, 641→641 | toate → multiplu de 8 |
| contradicție cu `ENUM_FRAMEINTERVALS` | 4 cazuri | 0 |
| `ENUM_FRAMESIZES` | `Discrete 1296x736` | `Stepwise 320x240–1296x736, pas 8/1` |
| control pus înainte de `STREAMON` | **pierdut** (A=90.77 ≈ implicit D=91.06) | **păstrat** (A=16.04 ≈ C=15.78) |
| cerere de 640x360 | **colțul stânga-sus** (corel. 0.931) | câmpul întreg micșorat (corel. 0.944) |
| `REQBUFS` cu `USERPTR` | acceptat | `EINVAL` |
| octeți distruși în fața bufferului | **până la 3999 din 4000** | nu se ajunge acolo |
| `WARN_ON` în jurnal | 8 pe rulare, fără efect | 0 |
| CPU de sistem ars la `STREAMON` | **991 ms** | 1 ms |
| durata `STREAMON` | 1077 ms | 289 ms |

Reproductibil: a doua rulare pe master, intercalată, dă aceleași concluzii.

**Cel mai important rezultat.** Scrierea din fața bufferului (#333) e acum măsurată direct, nu
dedusă din cod. Buffer `USERPTR` așezat intenționat la un decalaj cunoscut după marginea unei
pagini, santinelă `0xA5` în fața lui, în propria alocare a procesului:

| decalaj | santinelă | **distruși** | primul | ultimul | după capătul bufferului |
|---:|---:|---:|---:|---:|---:|
| 100 | 100 | **100** | 0 | 99 | 0 |
| 1000 | 1000 | **1000** | 0 | 999 | 0 |
| 2048 | 2048 | **2048** | 0 | 2047 | 0 |
| 4000 | 4000 | **3999** | 0 | 3999 | 0 |

Camera scrie de la marginea paginii, adică exact `offset` octeți în fața bufferului primit.
Ambele `WARN_ON` existente (`fthd_buffer.c:76` și `:78`) trag — și driverul continuă oricum.

**#328c izolat de #334.** Varianta `v-328` are `mdelay`→`msleep` dar nu și scurtarea: peretele
rămâne 1092 ms, dar CPU-ul de sistem scade de la 991 ms la **1 ms**. Deci `msleep` nu scurtează
nimic, doar dă secunda înapoi sistemului; #334 e cel care scurtează.

**Ce NU s-a putut măsura:** #332 (cere un firmware care nu răspunde — injecția ar măsura
injecția, nu defectul), #328a și #328b (nu au observabil azi, `FTHD_BUFFERS` *este* 4),
#330a separat de #330c.

**Restructurarea propusă**, pregătită local și verificată (fiecare ramură compilează singură,
0 avertismente):

| PR | acum | după |
|---|---|---|
| #329 | controale + `ALIGN` | doar controalele (1 comit) |
| #331 | doar `framesizes` | `ALIGN` + `framesizes` — același contract |
| #330 | y1 + redenumire + decupaj centrat | doar `cmd.y1` (**1 linie**) |
| nou | — | redenumire + decupaj centrat, peste #330 |
| #334 | 4 comituri (trage și #328) | 2 comituri: `msleep` + 200 ms |
| #333 | neschimbat | descriere rescrisă cu tabelul santinelei |

**Ce mi-am schimbat.** Spusesem că scoaterea lui `VB2_USERPTR` din #333 e „retragerea unei
capabilități anunțate" și că ar trebui discutată separat. Măsurătoarea o infirmă: modul nu
funcționează deloc pe hardware-ul ăsta — fiecare decalaj testat a distrus memorie. Nu e
retragerea unei capabilități, e încetarea unei reclame pe care hardware-ul nu o poate onora.
Cele două comituri rămân împreună.

**Aplicat pe 22 august, cu acordul explicit al lui vik pentru punctele 1 și 2** (punctul 3, PR-ul
nou pentru decupajul centrat, a rămas nedecis):

| PR | acțiune | rezultat |
|---|---|---|
| #329 | `--force-with-lease` + titlu + descriere | 1 comit, 2 fișiere, +11/-6, `clean` |
| #330 | `--force-with-lease` + titlu + descriere | 1 comit, **1 fișier, +1/-1** |
| #331 | `--force-with-lease` + titlu + descriere | 2 comituri, 1 fișier, +8/-4 |
| #334 | `--force-with-lease` + descriere | 2 comituri (a scăpat de #328) |
| #333 | doar descrierea | neatins codul; tabelul santinelei adăugat |

Verificat după: numărul de comentarii **nu a crescut** la niciunul (#331 rămâne la 1, restul 0) —
s-au editat descrierile, nu s-au adăugat postări. Toate șapte `mergeable=true`, `clean`, pe
`364b1c66`. Descrierile dinainte și de după: `fthd-masuratori/descrieri/{inainte,dupa}-22aug/`.

**Verificare live, imediat după — au ieșit patru lucruri pe care prima trecere le ratase:**

1. **`(cherry picked from commit …)`** pe toate cele 6 comituri rescrise. `cherry-pick -x` le pusese;
   trimit către SHA-uri care există doar în fork-ul nostru, deci zgomot pur upstream. Scoase.
2. **Mesajul comitului `framesizes` din #331** zicea încă *„Depends on … (#329)"* și *„should not go
   in ahead of 'isp: crop a centred window' (#330)"* — ambele false după mutare. Rescrise fără
   numere de PR, care oricum se pot schimba.
3. **Titlul lui #331** zicea `(merge after #330)`. #330 nu mai conține decupajul, deci motivul
   ordonării dispăruse din el. Titlul curățat, iar în descriere argumentul e acum legat de
   comportament, nu de un număr de PR, cu tabelul de corelații în el.
4. **Comitul de 200 ms din #334 n-avea `Signed-off-by`** — defect vechi, de la deschiderea PR-ului,
   nu de azi. Adăugat.

Bonus: #330 a putut fi pus **exact pe comitul original `27132649`** (părintele lui era deja master),
deci acolo nu s-a rescris nimic. Verificat înainte de a împinge că arborele fiecărei ramuri e
**identic** cu ce era live — s-au schimbat doar mesajele.

După corectură, verificat live: toate șapte `mergeable=true`, `clean`, pe `364b1c66`; `Signed-off-by`
pe 12 din 12 comituri; zero trailere `cherry picked from`; zero referințe încrucișate moarte;
descrierile live identice cu fișierele locale. Numărul de comentarii tot neschimbat (#328 la 3,
#331 la 1, restul 0).

**A doua trecere de verificare, tot pe 22 august.** Prima verificare live se uitase doar la PR-urile
pe care le atinsesem. A doua le-a luat pe toate șapte, plus comentariile, identitățile de autor,
diff-urile de pe GitHub față de cele locale, și fiecare referință încrucișată din fiecare descriere.

Ce e **confirmat corect**:

* capul fiecărui PR = ramura din fork, la toate șapte;
* diff-ul de pe GitHub identic, linie cu linie, cu cel local, la toate patru cele rescrise;
* `Signed-off-by` pe 12 din 12 comituri, zero trailere `cherry picked from`;
* autor și comiter `Viorel Cernateanu <vrilutza@gmail.com>` peste tot, niciun `Co-Authored-By`;
* **zero comentarii create pe 22 august** — niciun fișier de comentarii nu conține data de azi;
* master-ul lui patjak tot la `364b1c66`, din 30 iunie; toate șapte `mergeable=true`, `clean`.

Ce **nu** e corect, și e vina restructurării de azi — trei descrieri **din PR-uri pe care nu le-am
atins** au rămas cu text fals:

1. **#328** își descria seria: *„#329 (control values discarded …, **and `ALIGN(width, 7)` aligning
   nothing**)"* — `ALIGN` e la #331 acum; și *„#330 (the camera returns the top left corner …)"* —
   #330 e acum doar `cmd.y1`. Ambele false. Zicea și „the first of five", când sunt șapte.
2. **#332**: *„measured … with the whole series … this patch together with #328, #329, #330 and
   #331"* — reuniunea acelor patru nu mai conține rescrierea decupajului, care era instalată la
   momentul măsurătorii. Devenită inexactă.
3. **#333**: *„the measurements above were taken with those five applied"* — aceeași problemă. Și e
   păcat, pentru că măsurătoarea santinelei a fost făcută pe **master curat**, ceea ce e mai tare
   decât spune textul.

Un al patrulea, mai mic: comentariul nostru de pe #331 din 15 august zice *„the numbers below are
for this commit alone"*. Când l-am scris, #331 avea un singur comit; acum are două, deci „this
commit" a devenit ambiguu.

**Aplicate, cu acordul lui vik pentru toate patru.** Doar descrieri și un comentariu editat, niciun
cod atins:

* **#328** — lista seriei rescrisă pe conținutul de azi, toate șase celelalte enumerate corect, plus
  nota că `msleep` apare și în #334 și că oricare ar intra prima, git îl ia pe celălalt deasupra.
* **#332** — nota de testare spune acum că build-ul măsurat conținea și rescrierea decupajului, care
  a ieșit din #330 și n-a fost retrimisă, deci setul exact nu mai e reproductibil din PR-urile
  deschise.
* **#333** — aceeași corectură, plus întărirea care lipsea: **măsurătoarea santinelei a fost făcută
  pe master curat**, deci nu depinde de restul seriei.
* **comentariul de pe #331** — *editat, nu adăugat*: „this commit" → „the enumeration commit alone",
  cu o paranteză care spune că ramura poartă între timp și fixul `ALIGN`, venit din #329 după ce
  comentariul fusese scris.

Verificat după: descrierile live identice cu fișierele locale la toate șapte; numărul de comentarii
**neschimbat** (#328 la 3, #331 la 1, restul 0); toate șapte `mergeable=true`, `clean`. Baleiaj
final peste **fiecare** referință `#3xx` din descrieri, comentarii și mesaje de comit — 17 în total,
toate adevărate acum.

Copiile: `descrieri/dupa-22aug-b/` (inclusiv `331-comentariu.md`).

**Runda a treia, 22 august: descrierile scurtate.** Pornit de la o observație a lui vik — vicamo a
deschis #335 pe 20 august și descrierea lui e scurtă. Verificat, și avea dreptate: proza din #335 e
de **două propoziții**, restul celor 104 linii e o ieșire `v4l2-compliance` lipită.

Două măsurători care au decis:

* **stilul depozitului**: mesajele de comit ale lui patjak au **mediana 14 cuvinte**, media 30,
  maximul 134 pe ultimele 30 de comituri. Ale noastre: mediana **259**, maximul **610**;
* **firul de pe #328**: patjak scrisese pe 15 august *„sorry for not looking at this earlier …
  I'll have a look during next week"*. Săptămâna trecuse.

Descrierile lungi nu conving, ridică prețul lui „mă uit puțin".

| PR | înainte | după |
|---|---:|---:|
| #329 | 379 cuv. | **128** |
| #330 | 235 | **89** |
| #331 | 901 | **248** |
| #332 | 448 | **140** |
| #333 | 1152 | **247** |
| #334 | 958 | **196** |
| comentariul de pe #331 | 405 | **278** (editat, nu dublat) |

**#328 lăsat neatins**, la cererea lui vik — e singurul unde a comentat patjak, iar firul de acolo
are valoare: acolo a dat linkul către trimiterea în linux-media.

Substanța n-a fost aruncată: în descriere au rămas mecanismul defectului și cifra decisivă, restul
e în mesajele de comit și în raportul de măsurători. Verificat live după: descrierile identice cu
fișierele locale la toate șase, comentariile **neschimbate ca număr**, toate șapte `mergeable`,
`clean`, pe `364b1c66`.

**Runda a patra: mesajele de comit — și o descoperire care schimbă #331.**

Măsurat corect de data asta, doar comiturile reale de cod ale depozitului (fără merge, fără
`dkms.conf`): **mediana 21 de cuvinte, maximul 134**. Ale noastre: mediana 259, maximul 610.
Rescrise la 139–225. Comitul `msleep` din #334 lăsat **neatins**, ca să rămână identic cu cel din
#328 — altfel nu mai sunt același patch (verificat: md5 identic al mesajului).

**Descoperirea.** Căutând stilul depozitului am dat peste `545cb18` (22 mai 2020):

> *Revert to discrete frame sizes and frame intervals. Skype and other applications don't support
> stepwise frame sizes and frame intervals … It seems they will never fix this so instead we reduce
> our functionality to just support the discrete type.*

**patjak a făcut exact ce propune #331 și a revenit deliberat asupra ei**, cu valori identice:
`step_width = 8`, `step_height = 1`. Cronologia:

```
2015-11-28  4758d7a  stepwise introdus
2016-01-24  #52 deschis: „Low resolution with Skype"
2020-05-22  545cb18  patjak REVINE la discrete
2026-06-28  patjak inchide #52
2026-07-30  noi deschidem #331 -- citand #52 ca argument PENTRU
```

Iar #52 și #36 sunt din era stepwise: **nu ne susțin, sunt parte din motivul revenirii**. Doar #243
(2021) și #323 (2026) sunt de după revenire și chiar ne susțin. Descrierea noastră cita toate patru.

Și mai important: măsurătoarea noastră de pe #331, făcută pe 15 august, spune că problema din 2020
**nu a dispărut, s-a mutat** — pe un PipeWire lansat, o gamă stepwise face GNOME Snapshot să
negocieze 320x240 în loc de 1296x736 și să pornească în ~4100 ms în loc de ~1500. Aceeași clasă de
defect ca Skype, altă aplicație. Descoperisem asta independent, fără să știm de `545cb18`.

**#331 rescris pornind de la asta:** comitul 1 (`ALIGN`) e o greșeală curată, se poate lua oricând;
comitul 2 (enumerarea) **scrie acum explicit că nu ar trebui luat acum**, cu scuze pentru citarea
greșită a lui #52 și cu oferta de a le despărți în două PR-uri. Descrierea a crescut de la 248 la
350 de cuvinte — singura care a crescut, și își merită lungimea.

**Autoverificare live după tot:** toate șapte `true`/`clean` pe `364b1c66`; diff-urile live identice
linie cu linie cu cele locale; mesajele de comit identice cu fișierele din `mesaje/`; descrierile
identice cu `descrieri/scurte/`; `Signed-off-by` pe 12 din 12; zero trailere `cherry picked from`;
**zero comentarii create pe 22 august** pe oricare din cele șapte; #328 neatins, cap tot `849cbf79`.
Cele 11 referințe încrucișate rămase, verificate una câte una — inclusiv cele două către #52 și #329
din #331, care sunt intenționate.

**A cincea trecere, 22 august — citit integral, live.** Nicio activitate nouă de la patjak: ultimul
lui comentariu e din 19 august (pe tichetul #178), iar pe #328 din 17 august. Promisiunea *„I'll
have a look during next week"* e din **15 august**. Tot ce s-a întâmplat azi pe cele șapte suntem
noi. Zero review-uri, pe oricare.

Patru lucruri găsite citind textul integral:

1. **Titlul lui #331 cerea exact ce descrierea zicea să nu ia.** Era *„make the advertised frame
   sizes match what the driver accepts"* — adică fix comitul 2, pus în așteptare. Schimbat în
   *„fix ALIGN(pix->width, 7); second commit re-does 545cb18 and should wait"*.
2. **#329 trimitea la ceva care nu mai exista:** *„a second interleaved run are in the commit
   message"* — tăiat la scurtare. Cifrele puse direct în descriere.
3. **#333 la fel:** *„v4l2-compliance numbers … are in the commit messages"* — tăiate. Puse înapoi
   compact în descriere: 6132 → 0 scrieri în afara bufferului, testele USERPTR de la `OK` la `FAIL`
   la `not supported`.
4. **Tabelul din #334 amesteca valori dintr-o repetare cu medii.** Publicase `1077 / 991`,
   `1092 / 1`, `289 / 1`. Mediile reale peste cinci repetări sunt `1077 / 990`, `1102 / 1`,
   `291 / 1`. Toate cele publicate erau în interval, dar nu erau medii și nu spuneam că sunt valori
   individuale. Rescris cu media plus min–max explicit.

Verificate și cinci SHA-uri citate în mesajele de comit — `6bbe3712`, `230e57ae`, `f3067f2`,
`98b55fd`, `545cb18` — toate există și fac exact ce spunem: `6bbe3712` (28 nov 2015) chiar adaugă
`if (interval->width & 7`, `230e57ae` (30 nov 2015) chiar adaugă `ALIGN(pix->width, 7)`, deci
„două zile apart" e corect, iar `f3067f2` chiar introduce `#define FTHD_BUFFERS 4`.

**Verificarea care lipsea din trecerile anterioare:** fiecare cifră publicată, confrontată cu
`rezultate/*.json`. După corectura de la punctul 4, toate se potrivesc — cele 6 valori de luma din
#329, cei patru octeți-santinelă din #333, cele 18 valori de cronometrare din #334, dimensiunile din
#331.

**Stare finală:** toate șapte `true`/`clean` pe `364b1c66`; diff-urile live identice cu cele locale
la **toate șapte** (inclusiv #328 și #330, neatinse azi la cod); mesajele identice cu `mesaje/`;
descrierile identice cu `descrieri/scurte/`; `Signed-off-by` 12/12; zero trailere `cherry picked`;
**zero comentarii create azi** pe oricare.

**A șasea trecere — de data asta enumerat mecanic, nu citit.** Trecerile 1–5 au fost citiri, iar o
citire găsește ce observi. Aici am enumerat categoriile de afirmații verificabile și le-am verificat
pe fiecare cu un script, inclusiv trei pe care nu le atinsesem niciodată:

* **fiecare simbol din driver citat** în descrieri, comentarii și mesaje de comit (`fthd_*`,
  `iommu_*`, `FTHD_*`, `CISP_*`), căutat în surse — **niciunul lipsă**, la toate șapte;
* **fiecare linie de cod citată**, căutată literal în surse după normalizarea spațiilor — 14 linii,
  **toate prezente**;
* **afirmațiile externe**: `!2950` și `!2951` încă deschise și cu titlurile pe care le descriem;
  `v4l2-compliance 1.32.0` confirmat local; blocurile markdown toate închise;
* **definiția lui `ALIGN`** citită din headerele instalate:
  `ALIGN(x,a)` → `__ALIGN_KERNEL_MASK(x, a-1)` → `((x) + (a-1)) & ~(a-1)`. Afirmația din #331 e
  exactă;
* **afirmații repetate în mai multe PR-uri** (1296x736, MacBookPro14,1, versiuni de kernel,
  `FTHD_BUFFERS`, 4095) — fără contradicții;
* niciun PR în stare `draft`, toate pe `master@364b1c66`.

**Un singur lucru găsit, și e exact genul pe care doar un script îl prinde.** #333 spunea că adresa
dată firmware-ului de `fthd_buffer_prepare()` este `(obj->offset << 12)`. În funcția aia variabila
nu se numește `obj` — expresia reală, la `fthd_v4l2.c:219`, este `(ctx->plane[0]->offset << 12)`.
`obj` e numele local din `iommu_allocate_sgtable()`, altă funcție. Cine dădea grep nu găsea nimic.
Corectat în descriere și în mesajul de comit, plus adăugat numărul de linie.

**Stare finală, verificată live după corectură:** toate șapte `true`/`clean`, `draft=false`, pe
`master@364b1c66`; diff-urile live identice cu cele locale la **toate șapte**; cele 7 mesaje de comit
identice cu `mesaje/`; cele 6 descrieri identice cu `descrieri/scurte/`; `Signed-off-by` 12/12; zero
trailere `cherry picked`; zero comentarii create azi; zero apariții rămase de `obj->offset`.

**Rescriere completă, nu peticire.** După șase treceri de corecturi incrementale, vik a cerut pe
bună dreptate să nu mai peticesc: rescrise **toate șapte descrierile de la zero**, ca un set coerent,
cu aceeași hartă a seriei în fiecare — tabel cu cele șapte, rândul propriu marcat `(this one)`, și
cele două note de ordonare (`msleep` comun între #328 și #334; comitul 2 din #331 în așteptare), plus
mențiunea patch-ului cu decupajul care nu e trimis.

**#328 inclus de data asta**, cu acordul explicit al lui vik. Conversația cu patjak rămâne intactă —
se editează doar corpul. Am corectat și afirmația de deschidere: zicea *„None of them changes
behaviour at the current values"*, dar comitul `msleep` schimbă exact ceva măsurabil. Acum spune
*„two change nothing at the current values; the third stops burning a CPU"*, cu tabelul.

**Scriptul de confruntare a cifrelor a prins încă una, înainte de trimitere.** În tabelul lui #329,
rândul `210` avea în coloana „run 2" valoarea **163.69** — care e de la `v-tot`, nu de la master
run 2. Corectă: **184.52**. Exact genul de greșeală pe care șase citiri n-au prins-o și un script o
prinde din prima.

**Uneltele de verificare sunt acum în repo**, ca să nu depindă de atenția mea:
`unelte/verifica-simboluri.py` (fiecare simbol din driver citat există în surse),
`unelte/verifica-citate-cod.py` (fiecare linie de cod citată există literal),
`unelte/verifica-cifre.py` (fiecare cifră publicată se potrivește cu `rezultate/*.json`).

**Verificat live după rescriere:** cele 7 descrieri identice cu `descrieri/final/`; **fiecare PR
trimite la celelalte șase, 6/6, la toate șapte**; rândul propriu marcat corect la toate; toate
`true`/`clean`, `draft=false`, pe `master@364b1c66`; diff-urile identice cu cele locale la toate
șapte; cele 7 mesaje de comit identice cu `mesaje/`; `Signed-off-by` 12/12; zero trailere
`cherry picked`; blocurile markdown închise la toate; **zero comentarii create azi** — #328 rămâne
la 3, #331 la 1, restul la 0.

**Verificarea patch-urilor, 22 august — o afirmație falsă în toate șapte.** Vik a cerut să verific
patch-urile și comiturile citind, fără să modific. Luate **de pe GitHub**, aplicate pe master curat
și compilate: toate șapte se aplică curat și compilează cu 0 avertismente, iar fiecare diff face
exact ce spune mesajul lui.

Dar aplicându-le **toate una peste alta**, prima șase intră și a șaptea pică pe `fthd_isp.c:1241`.
Harta seriei, prezentă în toate șapte descrierile, spunea:

> #334 carries the same `msleep` commit as #328. Whichever lands first, the other applies on top.

**Fals.** Testat în ambele direcții, pe o clonă nouă, simulând exact butonul „Merge pull request":

| | `git am` | `git merge` | `git rebase` |
|---|---|---|---|
| #334 peste #328 | eșuează | **CONFLICT** în `fthd_isp.c` | merge, păstrează 1 din 2 |
| #328 peste #334 | eșuează | **CONFLICT** | merge, păstrează 2 din 3 |

Merge doar cu `rebase`. Butonul de pe GitHub face merge, deci patjak ar fi primit exact conflictul
pe care descrierea îi promitea că nu-l are. Cauza e simplă și inevitabilă: ambele ramuri schimbă
aceeași linie, `mdelay(1000)` → `msleep(1000)` → `msleep(200)`.

Corectat în toate șapte, spunând ce se întâmplă de fapt și oferind rebazarea.

**Și scriptul de cifre a prins o a doua greșeală, la regenerare.** Corectasem `163.69` → `184.52`
direct în `329.md`, nu în `329-corp.md`; regenerarea a luat corpul vechi și a readus valoarea
greșită. Reparată la sursă. Fără script ar fi ajuns pe GitHub a doua oară.

**Verificat live după:** cele 7 descrieri identice cu fișierele; afirmația veche dispărută din toate
7, cea nouă prezentă în toate 7; toate `true`/`clean`; comentariile neschimbate (#328 la 3, #331 la
1, restul 0); cele trei scripturi trec — simboluri 7/7, citate 14/14, cifre 42/42.

**Decizia despre decupajul centrat (`n-330b`): se ține gata, NU se trimite acum.** Luată de vik pe
22 august, după ce am pus cifrele pe masă.

Ce le-a decis:

* depozitul lui patjak are **10 PR-uri deschise în total, dintre care 7 sunt ale noastre** (celelalte
  trei: unul din 2018, unul din 2020, unul de la vicamo din 20 august);
* ritmul lui de acceptare în 2026: **trei** — #320 în martie, #327 și #324 în iunie. Plus unul în
  septembrie 2025 și unul în martie 2025. E un driver de hobby, un singur om, fără firmă în spate,
  și e prietenos când răspunde (#328, 15 aug: *„sorry for not looking at this earlier"*);
* decupajul centrat e cea mai mare cerere de **decizie** din tot lotul, nu de **greșeală** — și
  categoria decizie e cea care stă blocată peste tot, pentru că cine aprobă își asumă regresia
  altcuiva iar cine nu decide nu plătește nimic;
* ~~am scris chiar azi în #330 și #331 că niciunul n-ar trebui să intre înaintea unui fix de
  decupaj, deci al optulea ar face un lanț de trei la un întreținător cu trei acceptări pe an;~~
  **Greșit, verificat pe 23 august:** avertismentul ăsta exista în ciornele `inainte-scurtare/`
  (#331 se deschidea cu *„this should not go in ahead of a fix for the channel-start crop"*), dar a
  fost **tăiat la runda de scurtare** din 22 august, cu 45 de minute înainte de decizie. Live nu-l
  mai are niciunul din cele șapte: #330 spune doar că vine primul, *„ahead of the crop rewrite that
  needs it"*, iar #331 nu mai pomenește ordinea deloc. Deci argumentul „lanț de trei" **nu stă**;
  celelalte patru motive stau;
* așteptarea nu costă nimic: master-ul e nemișcat din 30 iunie.

**Ce ar schimba decizia:** orice mișcare pe vreunul din cele șapte — o acceptare, sau chiar și numai
un comentariu de la patjak. Atunci al optulea are unde să se așeze.

**Salvat ca să nu se piardă:** ramura trăia doar în clona temporară din `/tmp`. Exportată în
`fthd-masuratori/patches/n-330b/` (3 patch-uri, md5-uri în `patches/CITESTE.md`), verificat la export
că se aplică curat pe master, dau +47/-20 și compilează cu 0 avertismente. Comitul 0001 e identic cu
ce e deschis ca #330, deci ordinea nu creează conflict. Descrierea pregătită: `descrieri/330b.md`.
Tot acolo, în `patches/pr-live/`, sunt exportate și cele 7 PR-uri deschise în starea de azi — 15
patch-uri, o copie care nu depinde de GitHub.

Datele brute, uneltele și raportul: `pipewire-5363/fthd-masuratori/` (ignorat de git, ca tot
bancul). Raportul: `rezultate/MASURATORI-CAMERA-22aug.md`.

### 3.2r 🔵 22 august, seara — cele patru MR-uri rebazate, și două remăsurate

Masterul PipeWire a avansat cu **11 comituri** pe 21 august (14:30–17:10), de la `adfb948ec` la
`f03a55d7f`. Toate patru MR-urile noastre au trecut din `mergeable` în `need_rebase`. Printre cele
11 e **!2955** (`31b556d6`, sangchul), care atinge `dequeue_buffer` — exact funcția modificată de
!2935.

**Rebazate local, fără un singur conflict:** `rb2935` → `83cdc11f5`, `rb2950` → `11756ee0f`,
`rb2951` → `a39b6f20e`, `rb2954` → `f5589a4ed`, `rbnonfatal` → `43cf22e03`.

**Cine e de fapt expus.** Intersectând fișierele atinse de cele 11 comituri cu ce atinge fiecare MR:
!2935 și !2951 se suprapun pe `src/gst/gstpipewiresrc.c`; **!2950 și !2954 nu se suprapun deloc**.
Deci doar două aveau ce verifica — și amândouă au fost verificate pe hardware, nu deduse.

**!2935, `masoara.sh`, pool 16, două repetări:**

| hold | 15 aug (`adfb948e`) | 22 aug (`f03a55d7`) |
|---|---|---|
| 1–15 | 64 / 64 | 64 64 / 64 64 |
| **16** | **16** / **38** | **16 16** / **38 38** |
| **20** | **16** / **37** | **16 16** / **37 37** |

**!2951, `matrice.py A` / `rescale.py`:**

| | cadre | pauze > 200 ms |
|---|---|---|
| 18 aug, stock | 92 | 3 — 716, 714, 712 ms |
| 18 aug, + !2951 | **119** | **0** |
| 22 aug, stock | 92 | 3 — 715, 714, 719 ms |
| 22 aug, + !2951 | **119** | **0** |

Identice cifră cu cifră la ambele. Rândurile de control din aceeași rulare (hold=1 → 78 cadre,
hold=4 → 4 cadre) nu diferă între variante, deci !2951 nu atinge ce măsoară !2935.

**Un defect al bancului, prins de propria lui gardă.** Prima rulare a lui `masoara.sh` s-a oprit
singură: *„incarcat md5=493fd8dfa1d3, asteptam f85878faff8e"*. `493fd8dfa1d3` e plugin-ul GStreamer
**de sistem**, nu al nostru. Cauza: `gst-plugin-scanner` crapă cu o aserțiune în driverul Intel
VA-API (`i965_drv_video.c:4653`) și, când crapă la momentul nepotrivit, plugin-ul nostru nu ajunge
în registru. Verificat că e intermitent — 8 rulări cu registru proaspăt au dat **8/8 corect** — și
că niciun pachet GStreamer sau VA-API nu s-a schimbat de la ultima rulare. Reluată după ștergerea
registrelor, a trecut. Fără gardă, prima rulare ar fi comparat plugin-ul de sistem cu el însuși și
ar fi „dovedit" că patch-ul nu schimbă nimic.

**Împinse**, cu acordul lui vik — exact ramurile măsurate, aduse de pe Lenovo prin ssh, nu
reconstruite pe MacBook. Verificat înainte, pentru fiecare, că diff-ul rebazat e **identic octet cu
octet** cu ce era în MR și că stă exact pe `f03a55d`:

| MR | vechi → nou | diff |
|---|---|---|
| !2935 | `6fe4eaca2` → `83cdc11f5` | neschimbat |
| !2950 | `14619fffa` → `11756ee0f` | neschimbat |
| !2951 | `1da2d9604` → `a39b6f20e` | neschimbat |
| !2954 | `23f742e59` → `f5589a4ed` | neschimbat |

Jetonul a rămas în keyring — push pe HTTPS prin `git-credential-forge`, nicăieri într-un fișier sau
într-o linie de comandă. După push: `has_conflicts=false` la toate patru, CI pornit, comentariile
**neschimbate** ca număr, 👍-ul lui rmader păstrat pe !2954.

Raportul complet: `pipewire-5363/results/REBAZARE-22aug.md`.

### 3.2s 🔵 22 august, seara — CI verde pe toate patru, și comitul non-fatal remăsurat

**CI: toate patru verzi.** !2935 a picat prima dată, dar nu din cauza noastră — jobul
`build_on_debian: [armhf]` a murit cu *„Job failed (system failure): container … does not exist in
database"*, `step_script` a durat 2 secunde și n-a existat niciun `meson-logs` de încărcat.
Containerul Docker a dispărut de sub runner. Repornit jobul, a trecut. `!2935 success`,
`!2950 success`, `!2951 success`, `!2954 success`.

**11.1 pregătit, nimic trimis.** Tabelul de pe `failctrl` era din 21 august, pe master-ul vechi. Un
MR nou pleacă cu cifre de azi, deci l-am refăcut pe `f03a55d7f`.

Comitul non-fatal se aplică **singur pe master**, fără cel din !2954: `133c5b933`, 1 fișier, +10/-10.

Cele patru variante de plugin, reconstruite — toate cu md5 diferit de setul din 21 august, ceea ce e
dovada că baza chiar s-a schimbat:

| variantă | md5 21 aug | md5 22 aug |
|---|---|---|
| master | `61aafafce9a9` | `053a3ec68e65` |
| cauza | `161c3867909f` | `1fd9fd7afa80` |
| efect | `88b06ef903b8` | `0ea90e581cab` |
| ambele | `b25de7404f9b` | `ce0d67028b69` |

Tabelul cu șapte brațe se reproduce **rând cu rând** identic: rândul 3 (`cauza` singur, fail=1) dă
tot `TARGET NOT FOUND`, deci comitul non-fatal are cauză proprie; rândul 5 e controlul negativ pe
același dispozitiv; rândurile 6 și 7 repetă 1 și 2.

**A doua capcană a bancului, din aceeași familie ca prima.** Prima construcție a variantelor a ieșit
cu md5-uri **identice cu cele din 21 august** — imposibil dacă baza s-a mutat cu 11 comituri.
`fa-variante2.py` face `git checkout <sha> -- v4l2-utils.c`, ceea ce **pune fișierul și în index**,
iar următorul `git checkout --detach origin/master` eșuează tăcut cu *„Your local changes would be
overwritten"*; scriptul rebuild-uiește apoi din arborele vechi. `git checkout -- .` nu repară,
`git reset --hard` da. Notat în memorie lângă cealaltă.

Mașina pusă la loc: `failctrl` descărcat, `uvcvideo` înapoi pe `/dev/video0`, niciun daemon rămas,
`wt-ctrl` curat.

**Trimis ca !2963**, cu acordul lui vik: `spa: v4l2: keep reading the other controls when one
cannot be read`, un comit `133c5b933`, `mergeable`, fără conflicte, pe ramura din fork
`v4l2-nonfatal-control-read`.

**Înainte de a-l deschide am închis golul din argument.** Îl măsurasem doar pe `failctrl`, un driver
scris de mine, iar `vivid` nu poate produce cazul — deci întrebarea corectă era: se întâmplă pe o
cameră reală? Citit `uvc_query_ctrl()` din `drivers/media/usb/uvc/uvc_video.c`: traduce codul de
eroare al camerei în errno, iar **opt din cele nouă coduri din specificația UVC nimeresc drumul
fatal**:

| eroare UVC | errno | fatal azi |
|---|---|---|
| 1 Not ready | `-EBUSY` | da |
| 2 Wrong state | `-EACCES` | **nu** — singura scutită |
| 3 Power | `-EREMOTE` | da |
| 4 Out of range | `-ERANGE` | da |
| 5/6/7 Invalid unit/control/request | `-EIO` | da |
| 8 Invalid value in range | `-EINVAL` | da |
| STALL, timeout, deconectare | `-EPIPE`, `-ETIMEDOUT`, `-ENODEV` | da |

Comentariul din kernel la 5/6/7: *„firmware-ul nu a implementat corect controlul, sau a fost o
eroare hardware"* — adică exact `-EIO`, errno-ul pe care îl întoarce `failctrl`. Deci o cameră USB
obișnuită care răspunde „nu sunt gata" la un singur control face să dispară **tot nodul** din graf.
Argumentul a intrat în descriere; MR-ul nu mai stă pe un driver de laborator.

Raport: `pipewire-5363/results/NONFATAL-22aug.md`. Descrierea: `results/descrieri/MR-nonfatal.md`,
verificat că e identică cu cea live.

### 3.2t ⚠️ 22 august, seara — B generalizat, măsurat, și infirmat de propria măsurătoare

**Mecanismul propus ține.** În loc de „structura fixă pusă în față" (ce face patch-ul de azi, și ce
nu se poate generaliza), o **listă cu preferatul primul**: `width = { 1296, [320,1296] }`. Testat pe
caps pure: fixarea fără preferință dă 1296x736, un consumator cu preferință proprie primește ce
cere, iar costul e **1 structură** față de **4 la două proprietăți** și 16 la patru. Pe fracții,
lista `{30/1,[1/1,30/1]}` fixează la 30/1 iar intervalul singur la **1/1** — confirmă ce i-am scris
lui pobrn, defectul nu e specific dimensiunii.

**Patch-ul generalizat, scris și compilat:** `gstpipewireformat.c`, +56/-9 peste `f03a55d7f`, două
ajutoare comune folosite în toate cele trei locuri (`handle_int_prop`, `handle_rect_prop`,
`handle_fraction_prop`), fără special-cazare pe `SPA_FORMAT_VIDEO_size`.

**Și apoi măsurătoarea l-a infirmat.** `vivid` intrarea 1 (stepwise 16x16–16384x8640, `CROP_BOUNDS`
720x576), bază cu !2954 fără de care vivid nu e utilizabil, client `pipewiresrc → appsink`:

| daemon | client | dimensiune |
|---|---|---|
| fără C | fără B | 16x16 |
| fără C | **B nou** | 16x16 |
| **cu C** | fără B | **720x576** |
| **cu C** | B vechi | **720x576** |
| **cu C** | **B nou** | **720x576** |
| fără C, repetare | fără B | 16x16 |

**B nu schimbă nimic.** Nici vechiul, nici noul. C singur face toată treaba.

**Cauza, din cod:** `gst_pipewire_src_negotiate()` **nu fixează niciodată** — trimite caps-urile ca
filtru cu `gst_caps_to_format_all()` și **serverul** alege, luând `values[0]`, exact valoarea pe care
o schimbă C. Fixarea pe care B e proiectat s-o influențeze nu are loc pe acest drum.

**Ce înseamnă.** Mesajul comitului `11756ee0` spune *„Two changes, both needed … Verified separately:
with only the first change the application still got the smallest size"*. **Nu se reproduce.** Ori
observația originală venea din pipeline-ul lui Snapshot (`capsfilter + parsebin + multiqueue`), ori
era greșită. Nu s-a stabilit care — e următorul lucru de verificat, cu `masoara-snapshot.sh`, care
cere sesiune grafică.

**Nemăsurat:** `framerate` pe hardware — nici vivid intrarea 1, nici camera UVC nu anunță intervale
de cadre, doar valori discrete. Generalizarea la fracții e dovedită doar la nivel de caps.

**Lămurit în aceeași seară — B contează, dar în altă parte.** `gst_caps_from_format()` are **trei**
apelanți, nu unul: pe drumul de negociere (unde nu contează, tocmai s-a arătat) și de două ori în
`gstpipewiredeviceprovider.c` — **caps-urile pe care le vede o aplicație care enumeră camerele**.

Măsurat cu `devcaps.py`, daemon cu C, variante intercalate (`bnou` primul și ultimul):

| variantă | structuri | dacă aplicația le fixează |
|---|---|---|
| fără B | 82 | **16x16** |
| B vechi (din !2950) | **164** | 720x576 |
| **B nou (listă)** | **82** | **720x576** |

Trei lucruri deodată: B repară un defect real; varianta veche îl repară **dublând** numărul de
structuri (82 → 164, adică 82 × 16 la patru proprietăți); varianta nouă îl repară **fără nicio
creștere**.

Verificat și pe pipeline-ul **real** al lui GNOME Snapshot (`capsfilter + parsebin + multiqueue`),
două repetări: cu C → 720x576 indiferent de B; fără C → 16x16 indiferent de B. Deci pentru
negociere C singur ajunge, iar B repară enumerarea.

**Concluzia:** cele două jumătăți repară **simptome diferite**, cu cauze diferite, și niciuna n-o
acoperă pe cealaltă:

| | ce repară |
|---|---|
| **C** | clientul care nu cere nimic primește cel mai mic cadru |
| **B** | aplicația care enumeră camerele vede doar intervale |

Spargerea lui !2950 nu mai e doar igienă — e corectă pe fond.

**Verificat și pe audio, și NU se confirmă.** ALSA chiar pune o valoare cu sens în `values[0]` al
unui `Range` — `pw-cli enum-params` pe nodul audio arată `Range: 48000, 44100, 192000`, adică rata
preferată a plăcii urmată de limite. Dacă acel `values[0]` ar ajunge în caps, B ar repara un defect
audio de sine stătător. Măsurat pe toate trei variantele, intercalat: **nicio diferență**, toate dau
`rate → 1`. Cauza: caps-urile dispozitivelor audio vin din **șablonul elementului**
(`audio/x-alaw, rate=[1, 384000]`), nu din `EnumFormat`-ul nodului. Deci domeniul dovedit al lui B
rămâne doar furnizorul de dispozitive **video**. Bine că am verificat înainte să scriu altceva în MR.

**Ce trebuie rescris în mesajul comitului `11756ee0`:** propoziția *„the caps conversion keeps that
default as a fixed structure in front of the range so fixation lands on it"* descrie mecanismul care
**nu** funcționează la negociere, iar *„Verified separately: with only the first change the
application still got the smallest size"* e **falsă** așa cum e scrisă. Ambele se înlocuiesc cu
simptomul real: enumerarea dispozitivelor.

**Cele trei texte, scrise și gata** (`results/descrieri/`):

* `MR-A-step.md` — 129 de cuvinte. Valoarea greșită, diff-ul, ce descria de fapt pasul de 1296x736,
  și că nimic n-o impune azi.
* `MR-B-caps.md` — 471. Spune **explicit** că nu e vorba de negociere, ci de
  `gstpipewiredeviceprovider.c`, cu cifrele 82/16x16 vs 82/720x576 și cu 164 pentru varianta veche.
  Explică de ce lista în loc de structura duplicată, și declară două lucruri nemăsurate: calea
  fracțiilor (niciun dispozitiv de aici nu anunță interval de cadre) și că **B singur nu schimbă
  nimic pentru o sursă v4l2 azi**, pentru că acolo `values[0]` e chiar minimul.
* `NOTA-C-2950.md` — 284. Un comentariu nou, scurt, care spune ce a plecat din MR și pune **o
  singură întrebare** în loc să repete argumentul: e cel mai mic cadru un implicit pe care l-ar
  apăra până există o regulă centrală, iar dacă nu, ce ar pune în loc între timp.

**Nimic trimis.** Toate trei presupun `--force-with-lease` pe !2950, deci rămâne condiția: după ce
revine pobrn la fir.

Raport: `pipewire-5363/results/B-GENERALIZAT-22aug.md`. Uneltele:
`pipewire-5363/patches/B-generalizat/` — patch-ul însuși a fost șters pe 24 august, e în master ca
`acea30afa`.

### 3.2u 🟢 22 august — cele șapte MR-uri verificate pe MacBookPro14,1, de la zero

Patch-urile luate **direct din capetele MR-urilor de pe server**, nu din copii locale. PipeWire
master `f03a55d7f` și WirePlumber master `8cf44a43`, clonate proaspăt. Banc propriu pe socketul
`pw-verif`; sesiunea reală neatinsă.

**Trei dispozitive, fiecare pentru altceva:** facetimehd (`/dev/video0`, stepwise 320x240–1296x736
pas 8/1, `VIDIOC_G_SELECTION` **eșuează**), vivid (`/dev/video1`, 4 intrări, singurul driver cu
control-tablou), failctrl (`/dev/video5`, construit pentru kernelul de aici, injecția verificată).

**Compilare** cu ALSA, libcamera, v4l2 și GStreamer pornite — 1208 ținte, master în 3m06. Toate
șapte separat: **0 avertismente**. Toate șapte împreună: 4 fișiere, +166/-28, niciun conflict,
**0 avertismente**.

**!2950 și !2964 — ortogonale.** Alegerea de dimensiune din `EnumFormat`:

| | implicit | pas |
|---|---|---|
| master | 320x240 | **1296x736** |
| doar !2950 | **1296x736** | 1296x736 |
| doar !2964 | 320x240 | **8x1** |
| ambele | **1296x736** | **8x1** |

**!2965** — `GstDeviceMonitor` pe camera reală, cu !2950 prezent: fixarea trece de la **320x240** la
**1296x736**, cu **4 structuri în ambele cazuri**. Al doilea dispozitiv pe care se confirmă.

**!2954 și !2963 — cauza și efectul, separate pe hardware.** Pe master, vivid și failctrl **nu apar
deloc în graf**:

| | facetimehd | vivid | failctrl |
|---|---|---|---|
| master | 8 | absent | absent |
| doar !2954 | 8 | **55** | **absent** |
| doar !2963 | 8 | **56** | **6** |
| !2954 + !2963 | 8 | **55** | **6** |

!2954 singur nu ajută failctrl — rândul 3 din tabelul de pe 21 august, reprodus pe alt calculator.
Iar diferența de exact o proprietate pe vivid e chiar `String "S32 2 Element Array"`: cu !2963
singur e expus ca scalar fals, cu !2954 e corect absent.

**!2935** — `repro.py` pe camera reală, pool de 4, două repetări: la hold 1 și 3 identice (85), la
hold 4/5/6 master dă **exact 4 cadre** apoi tace, iar cu patch-ul 71/72/74 — ~84% din debitul liber.
*„Capture stops at exactly the pool size every time"*, confirmat literal.

**!2951** — `rescale.py`, trei redimensionări: master 90–91 cadre cu **3 pauze de ~1,3 s**, cu
patch-ul **205 cadre, 0 pauze**, sursa rămânând `640x480` tot timpul.

**Concluzia: toate șapte compilează și toate șapte fac exact ce spun**, fiecare cu observabilul lui
și cu control negativ unde există. Niciunul nu are efect în afara a ce declară.

**Cele două goluri, reluate cu `v4l2loopback` instalat.**

*Brațul cu I420 din !2935 — închis.* `v4l2loopback` cu `exclusive_caps=0`, alimentat de
`videotestsrc` cu I420, consumat de `pipewiresrc → x264enc(rc-lookahead=40) → fakesink`: **0 cadre
codate pe master, 0 cu patch-ul, 0 la repetarea pe master**. Patch-ul nu schimbă nimic acolo, exact
cum spune descrierea. Și motivul invocat se verifică direct: cu `GST_DEBUG=pipewiresrc:5`,
loopback-ul negociază **3 buffere**, iar pragul e `n_buffers > PRODUCER_HEADROOM` cu
`PRODUCER_HEADROOM = 3` — condiția e falsă, calea de copiere nu se activează. (În descriere scrie
„2 frames, then dead", aici ies 0; setări diferite de encoder, afirmația verificată nu depinde de
număr.)

*Calea fracțiilor din !2965 — rămâne deschisă, dar știm de ce.* `v4l2loopback` fără producător chiar
anunță `Continuous 0.001s - 4294967295.000s`, iar pluginul construiește `framerate: Range
implicit=25/1 min=1/4294967295 max=1000/1` — exact forma căutată. **Dar GStreamer respinge gama
întreagă** cu `range start is not smaller than end for GstFractionRange`, **77 de avertismente
identice în ambele brațe**, deci nu e cauzat de !2965: numitorul `4294967295` nu încape în `gint`.
`framerate` dispare din caps la ambele variante.

**Defect nou, găsit pe drum, pe master — investigat separat.** Pluginul v4l2 pasează o gamă de
fracții pe care GStreamer o refuză, iar `framerate` se pierde tăcut din caps-urile dispozitivului.

*Mecanismul, izolat:* fracțiile SPA au numărător și numitor `uint32`;
`gst_caps_set_simple(..., GST_TYPE_FRACTION_RANGE, ...)` le colectează ca `gint`. `4294967295` devine
**-1**, semnul se inversează, `gst_util_fraction_compare(1, -1, 1000, 1)` întoarce `1` în loc de `-1`,
GStreamer conchide *„range start is not smaller than end"* și aruncă gama cu un CRITICAL. 77 de
avertismente, câte unul pe structură. Locul: `handle_fraction_prop()`, cod din **2017**
(`7a66af71c`); partea din pluginul v4l2 care inversează intervalul e din 2024 (`669f53946`).

*Și nu e doar `v4l2loopback`.* Căutat în `drivers/media` din `linux-source-7.1`:
**`pci/mgb4/mgb4_vin.c`** — Digiteq Automotive MGB4, driver de **captură din kernel** — declară
`ival->stepwise.max.numerator = 0xFFFFFFFF`, exact aceeași valoare. Și acolo intervalul nici măcar
nu e absurd: `0xFFFFFFFF / 125000000` = **34,4 s** între cadre, adică „cel mai lent cadru admis";
numitorul e cel care nu încape, nu valoarea. Restul driverelor cu interval continuu declară valori
mici și nu sunt afectate.

*Unde ar sta reparația:* în `handle_fraction_prop()`, adică în stratul de conversie — pod-ul e corect
și consumatorii din afara GStreamer n-au nicio problemă. Simpla simplificare a fracției ar repara
`mgb4` (`gcd = 5`, deci `25000000/858993459`, care încape) dar **nu** și `v4l2loopback`, unde
`1/4294967295` e ireductibilă. Trebuie o limitare, nu doar o reducere.

*Nestabilit:* impactul practic (dacă un client chiar poate transmite de la o astfel de sursă),
dacă versiunea din distribuție e afectată la fel, și dacă vreo cameră UVC reală ajunge acolo.

**A doua trecere prin analiză, cerută de vik**, a confirmat tot — dar prin măsurare, nu deducție:
tipul `uint32_t`, liniile exacte, că `handle_fraction_prop` e singurul loc care construiește gama,
și că respingerea se produce **și pentru `mgb4`**, rulat cu cifrele lui. **O corectură la mine:**
prima dată scrisesem că valoarea lui `mgb4` e „absurdă". Nu e — 34,4 s între cadre e un „cel mai
lent cadru admis" rezonabil; numitorul e cel care nu încape, nu valoarea.

**Dovada directă**, structura `[0]` a caps-urilor pe master: `width=[2,8192], height=[1,8192],
colorimetry=...` — **niciun `framerate`**, față de facetimehd care în aceeași rulare are
`framerate=(fraction)30/1`.

**Patch scris și măsurat** (`patches/fractii/`, 49 de inserări): reduce fracția întâi — exact, și
suficient pentru `mgb4` — și scalează doar dacă tot nu încape, cazul lui `v4l2loopback`.

| | `range start is not smaller` | `dma_drm` | `framerate` în caps |
|---|---|---|---|
| master | **77** | 15 | **absent** |
| cu patch | **0** | 15 | `[ 1/2147483647, 1000/1 ]` |
| master, repetare | **77** | 15 | absent |

Prima versiune scotea `[ 0/1, ... ]`, dar `0/1` înseamnă „framerate variabil" în GStreamer, deci a
doua ridică numărătorul la 1.

**Impactul, măsurat — și mai mic decât părea.** Transmisia **nu** e afectată: 120 de cadre pe
master, 120 cu patch-ul, caps identice — negocierea nu trece prin caps-urile dispozitivului. Sub
`G_DEBUG=fatal-criticals` aplicația moare (cod 134) și pe master abortul e chiar la defectul nostru,
primul critical din drum — dar **patch-ul n-o salvează**: dispare acela și abortează imediat pe
`gst_video_dma_drm_format_from_gst_format`, un al doilea critical preexistent, fără legătură.

Ce rămâne ca impact real: **77 de CRITICAL-uri la fiecare enumerare** și `framerate` lipsă din
caps-urile pe care le vede orice aplicație care întreabă ce poate camera.

**Nemăsurat:** dacă 1.6.8 din distribuție e afectat la fel; cazul `mgb4` e din citirea codului, nu
din rulare (nu am placa); al doilea critical n-a fost investigat.

**Trimis ca !2966**, `gst: clamp a fraction that does not fit a GstFraction` — `877416f36`, un
comit, 1 fișier, +55/-5, `mergeable`.

**Unde trebuia trimis, verificat înainte:** fișierul e `src/gst/gstpipewireformat.c` din depozitul
**PipeWire**, livrat ca `gstreamer1.0-pipewire`. Kernelul e în regulă — `struct v4l2_fract` chiar are
câmpuri `__u32`, deci `0xFFFFFFFF` e o valoare legală; `GstFraction` e `gint` prin proiectare și nu
se schimbă. PipeWire e cel care convertește perechea fără să verifice, deci acolo stă reparația.

**Și, verificând, am găsit ceva despre propriul nostru !2965.** Ajutorul pe care îl introduce,
`set_pref_fraction_range()`, pasează `min->num, min->denom, max->num, max->denom` — toate `uint32` —
direct către `gst_caps_set_simple(GST_TYPE_FRACTION_RANGE, ...)`. **Duce defectul mai departe**, la
fel. Cele două se și ciocnesc textual, în ambele direcții (testat). Deci !2966 trebuie luat primul,
iar !2965 rebazat peste el. Scris în descrierile **amândurora** — la !2965 prin editarea descrierii,
fără postare nouă (`note=0` și după).

Descrierea lui !2966 spune deschis și ce **nu** face: transmisia nu e afectată, iar sub
`fatal-criticals` nu salvează aplicația, pentru că imediat în spate e alt critical. Și că lucrurile
despre `mgb4` vin din citirea driverului, nu din rularea lui.

**Și apoi vik a spus stop, pe bună dreptate: „deja simt ca ne invartim… hotaraste tu, fixezi cauza
nu efectul?"** Avea dreptate. Spusesem în aceeași descriere și că se ciocnesc textual, și că unul
trebuie rebazat pe celălalt — adică descrisesem o problemă fără s-o rezolv.

**Decizia: le-am unit.** !2965 și !2966 nu sunt cauză și efect — sunt **două defecte ale aceleiași
funcții**, conversia unei alegeri SPA în caps GStreamer. Unul pierde valoarea preferată, celălalt
trunchiază o valoare care nu încape. Rescriu aceleași linii, iar ajutorul din !2965 poartă defectul
lui !2966. Separate se blochează reciproc.

Greșeala mea a fost că am aplicat „sparge lucrurile" ca obicei, nu ca judecată. Regula pe care o
urmasem toată ziua — separă reparațiile de deciziile de politică — nu se aplica aici: amândouă sunt
reparații, în aceeași funcție.

**!2965 rescris**, două comituri în ordinea care funcționează: limitarea întâi, valoarea preferată
peste ea, cu ajutorul folosind conversia limitată. `acea30afa`, 1 fișier, +111/-11, fiecare comit
compilează separat cu 0 avertismente. Titlu nou: *„gst: two defects in the conversion from a SPA
choice to GstCaps"*. **!2966 închis**, cu o notă care spune de ce.

Măsurat, structura `[0]` a caps-urilor, integral:

```
master        facetimehd    width=(int)[ 320, 1296 ]      framerate=(fraction)30/1
              v4l2loopback  width=(int)[ 2, 8192 ]        <- niciun framerate
cu amandoua   facetimehd    width=(int){ 1296, [ 320, 1296 ] }
              v4l2loopback  width=(int){ 8192, [ 2, 8192 ] },
                            framerate=(fraction){ 25/1, [ 1/2147483647, 1000/1 ] }
```

77 de CRITICAL-uri → **0**, structuri neschimbate, iar valoarea preferată apare prima peste tot.

**La a doua întrebare a lui vik — e nevoie de Lenovo?** Nu. MacBook-ul are tot: facetimehd, vivid,
v4l2loopback, failctrl. Lenovo-ul adaugă doar o cameră UVC cu dimensiuni discrete, care e un control
de neregresie, nu ceva ce lipsește pentru identificare.

Raport: `pipewire-5363/results/DEFECT-FRACTII-22aug.md`. Patch și probe: `patches/fractii/`.

**Prima reacție din afară:** rmader a dat 👍 pe **!2950 și !2964** la 16:45–16:46, adică la douăzeci
de minute după restructurare și după nota postată. Are deja 👍 și pe !2954 din 19 august.

Raport: `pipewire-5363/results/VERIFICARE-MACBOOK-22aug.md`.

### 3.2v 🟢 22 august, noaptea — autoreview la toate cele șapte MR-uri, luate live

Cerut de vik: „le iei direct LIVE unde le vad toti si pe urma te apuci sa testezi toate". Patch-urile
aduse **din capetele MR-urilor de pe server**, nu din copii locale.

**O confuzie de-a mea, lămurită:** scrisesem „toate șapte | 8 comituri" și se citea ca opt PR-uri.
Sunt **7 MR-uri și 8 comituri**, pentru că !2965 are două. !2966 e închis.

**Patru dispozitive**, fiecare pentru altceva: facetimehd (camera reală), `v4l2loopback` (singura
sursă cu interval de cadre), `vivid` (singurul driver cu control-tablou), `failctrl` (scris pentru
controlul volatil care eșuează).

**Compilare:** toate șapte separat, 0 avertismente. Toate opt comiturile împreună: 4 fișiere,
+221/-30, niciun conflict, 0 avertismente.

**Fac ce spun — toate șapte:**

* **!2950 / !2964** ortogonale: implicit `320x240 → 1296x736` doar cu primul, pas
  `1296x736 → 8x1` doar cu al doilea, ambele cu amândouă.
* **!2965**: 77 criticals → 0, framerate revine în caps, valoarea preferată apare prima. **Și
  confirmă avertismentul din propria descriere** — singur nu schimbă dimensiunea facetimehd, fiindcă
  pe master `values[0]` chiar e minimul.
* **!2954 / !2963**: pe master vivid și failctrl **nu apar deloc** în graf. !2954 singur aduce vivid
  (55 prop.) dar **nu** failctrl; !2963 singur le aduce pe amândouă (56 / 6); împreună 55 / 6. Cele
  două proprietăți diferență e chiar `String "S32 2 Element Array"`.
* **!2935**: hold 1 și 3 identice (85), la hold 4 și 5 master dă **exact 4 cadre** apoi tace, cu
  patch-ul 71 și 73.
* **!2951**: 90 de cadre cu **3 pauze de ~1,3 s** → 205 cadre, **0 pauze**, sursa rămânând 640x480.

**Nemăsurat:** calea fracțiilor cu o preferință venită de la driver (nu există aici); cazul `mgb4`
din !2965 (din citirea codului, n-am placa); brațul I420 din !2935 (verificat separat mai devreme).

Raport: `pipewire-5363/results/AUTOREVIEW-7MR-22aug.md`.

### 3.2l 🟢 `verifica-bancul.sh` — răspunsul la „e bancul ok?", măsurat

Întrebarea a venit a 11-a oară, deci am făcut din ea un script: `~/pw-test/verifica-bancul.sh`,
opt verificări, ieșire 0/1. Verifică build-urile la zi (`ninja -n`), arborii git curați, ramurile
care există **doar local** (criteriul e comitul, nu numele — altfel rândul reclamă mereu și nu-l
mai citește nimeni), daemonii de banc rămași în urmă (căutați după executabil, **niciodată** cu
`pgrep -f`, care s-a potrivit de șase ori cu propria mea linie de comandă), modulele de test
încărcate, camerele prezente, dacă directorul suprascris `spa-ctrl` conține plugin-ul curat sau o
variantă de probă, și amprentele artefactelor principale.

La prima rulare a prins imediat capcana rămasă: `spa-ctrl` avea încă varianta **patch-uită**, deci
orice rulare ulterioară cu `PWSPA` ar fi folosit-o în tăcere. Repus cel curat, sonda depășită
(`vivid-ab.sh`, cea fără verificare de identitate) ștearsă. A doua rulare: totul verde.

Pe MacBook: `facetimehd` din DKMS (0.7.0.1, instalat pentru 7.1.7 și 7.1.8), cameră normală,
niciun proces de test rămas, 113 MB de capturi brute șterse din `~/.cache/facetimehd-fix/tmp`.
Tot aici, încă o sondă care nu putea reuși: verificarea provenienței modulului dădea „n/a" fiindcă
`modinfo` nu e în `PATH`-ul unei sesiuni neinteractive — nu fiindcă ar fi fost ceva în neregulă.

Raport complet: `pipewire-5363/results/VIVID-CAUZA-17aug.md`. Draft de răspuns, **nepostat**:
`results/NOTA-986-raspuns.md`. Patch-ul rămâne **local**, pe `wt-ctrl:v4l2-payload`.

### 3.3m 🟡 4–5 septembrie — imaginea întunecată: cauza găsită, trei patch-uri **netrimise**

> **Stare la 24 oct:** #343 și #344 acceptate pe 5 oct; al treilea rămâne aruncat. Secțiunea e închisă.
>
> **Stare la 13 sep:** din cele trei, unitățile ratei au plecat ca **#343** (6 sep), coborârea ratei
> de AE ca **#344** (7 sep), iar plafonul de câștig a fost **aruncat** (strică lizibilitatea, JURNAL
> §6). Rămân deschise de aici doar bifa pentru **#340** și dungajul/tenta.

**Problema.** Pe întuneric, camera dădea luminozitate medie **2,2 din 255** — practic negru.

**Cauza, în lanț:**

1. `fthd_isp.c` trimite `frametime * 256` la `FRAME_RATE_MIN/MAX_SET`. `frametime` e intervalul
   dintre cadre **în milisecunde**; firmware-ul așteaptă **cadre pe secundă × 256**.
2. Deci cere 40 fps în loc de 25 → se plafonează la 30, iar reglajul de rată de cadre e **inert și
   inversat** (cerând 50 fps se obțin 20).
3. `min == max` ⇒ AE nu poate încetini ⇒ expunerea maximă e blocată la 33 ms
   (`integ_max = 1000/fps`, măsurat: 33/50/66/100/199/399/997).
4. AE-ul poate folosi doar câștig, iar plafonul de câștig e 4096 (implicitul firmware-ului, pe care
   driverul nu-l atinge niciodată). Câmpul e pe 16 biți; interval util 256–65535.

**Cele trei patch-uri**, în `~/.cache/pipewire-5363/fthd-live-4sep`, pe `master` (`5c34206`):
(11 oct: clona a fost ștearsă. Versiunile ei — `frame-rate-units` `d05ec83`, `exposure-auto-priority` `fa2c54e`, `ae-gain-cap` `3dca740` — sunt în `pipewire-5363/fthd-masuratori/arhiva-curatenie-11oct/toate-autonome.bundle`; pe fork primele două au fost rescrise ulterior.)

| ramură | ce e |
|---|---|
| `frame-rate-units` | bug curat: `256000 / frametime` în loc de `frametime * 256` |
| `exposure-auto-priority` | `V4L2_CID_EXPOSURE_AUTO_PRIORITY` + `V4L2_CID_EXPOSURE_AUTO`, **implicit 0** |
| `ae-gain-cap` | `FTHD_AE_GAIN_CAP 32768` trimis la pornirea canalului |

**Dovezi.** Rată cerută vs livrată, 6 predicții scrise înainte, 6 nimerite (50→20, 45→22, 40→25,
≤33→30); după reparație 30/25/15/10/5 → 30,09/25,11/15,20/10,03/5,01. Luminozitate în aceeași
cameră: master 2,2 (de două ori) → cu patch-uri 40,8/38,5. Conformitate: **6 eșecuri și 8176
rapoarte de corupere pe master curat, identic cu patch-urile** — zero regresii, verificat cu control.

**Ce NU e verificat, de scris în PR:** plafonul de câștig e o cifră măsurată **doar pe senzorul
nostru** (MacBookPro14,1, 1296x736; „1771” scris aici era nedovedit, vezi JURNAL §9, 14 sep); driverul suportă și 1675 (MacBook 12", 848x588). Risc mărginit (plafonul leagă doar când AE
n-are lumină), dar nemăsurat.

**Corectat prin măsurătoare, după ce afirmasem contrariul:** pragul de încetinire **leagă și la
lumină bună** — camera merge la 15 fps și acolo, cu zgomot mai mic (4,73 față de 7,10) și aceeași
luminozitate. Deci e un compromis fluiditate/calitate, nu un câștig gratuit; de-aia implicitul e 0.

**Două lucruri dovedite că NU sunt de la noi:**
- **Blocarea din Snapshot** (prima filmare merge, a doua după redeschidere se oprește) apare identic
  pe un driver verificat numeric echivalent cu master. Familia lui #331, spațiu utilizator.
- **Blocarea mașinii** apare și cu reparația de PLL activă și funcțională ⇒ **încadrarea din #340 e
  prea tare și trebuie corectată**. Fereastra fatală e `fthd_hw.c:414–446`, programarea PHY-ului DDR;
  se execută numai la încărcarea modulului.

**Instalat pe mașină:** DKMS `facetimehd/0.7.2+vik-20260905` (sursa de ieri + cele trei patch-uri),
ambele kernele. Preferința lui Vik — controlul aprins — stă **în afara driverului**, în
`/etc/udev/rules.d/99-facetimehd-expunere.rules`.

**De făcut:**
- [x] rescris descrierile celor trei pe structura Problem/Reproduction/Changes/Fix/Impact
- [x] trimis, **câte o aprobare separată pe fiecare** — #343, #344; al treilea aruncat
- [x] corectat încadrarea din #340 — **abia pe 13 sep**, descrierea editată, fără comentariu nou
- [x] investigat dungajul vertical și tenta — **închis pe 20 sep**. Tenta: lipsa calibrării, reparată prin
      [#348](https://github.com/patjak/facetimehd/pull/348). Dungile: **nu sunt un tipar de senzor** — tiparul
      real al camerei e de 0,08–0,29 unități de luma (dovedit pe două montaje fără legătură, corelație +0,85),
      adică sub pragul vizibil. Detalii: `pipewire-5363/fthd-masuratori/rezultate/dungi-cadre-negre-20sep/`

Jurnal: `pipewire-5363/fthd-masuratori/rezultate/JURNAL-3sep-review-si-decupare.md`, §47–56.

### 3.3n 🟡 De reluat, în ordine (5 septembrie)

> **Stare la 20 sep:** punctul 3 e **făcut** — testul de calibrare din 19 sep (rezultatul în [0.1](#01-rapoarte-trimise-upstream--tablou)
> și în `pipewire-5363/fthd-masuratori/rezultate/calibrare-1571-19sep/`), iar patch-ul `0x248` și nota de wiki
> sunt gata local, netrimise. **Toate cele cinci puncte sunt închise.** *(24 oct: `0x248` trimis ca #348 pe 20 sep,
> acceptat pe 26 sep; nota de wiki publicată pe 20 sep.)*
>
> **Stare la 18 sep:** punctul 3 (calibrarea `1571`) se face în weekendul 19–20 sep, la lumina zilei, cu
> Lenovo alături ca referință — `pipewire-5363/fthd-masuratori/descrieri/PLAN-test-calibrare-1571.md`.
> Restul lucrului de weekend (joburile CI, A/B audio, ramura 1.6) e în `PLAN-weekend-19-20sep.md`, același director.
>
> **Stare la 13 sep:** 1 ✅ (#343, #344, al treilea aruncat); 2 ✅ (cauza găsită în aceeași zi, reparată
> de !2935, acceptat pe 7 sep); 4 ✅ (corectura descrierii #340 a rămas fără obiect: descrierea a fost **rescrisă** la republicarea din 17 sep
> și spune acum explicit că patch-ul nu stabilește că blocările sunt rezolvate — verificat pe 20 sep); 5 ✅ (harta publicată pe 13 sep ca pagina
> [Firmware](https://github.com/patjak/facetimehd/wiki/Firmware) din wiki, care exista ca link fără pagină); **rămâne deschis 3.**
>
> **3, 14 sep:** driverul rulează fără calibrarea senzorului (id `0005 0248`, pe care nu-l are în tabel); fișierul `1571_01XX.dat` a fost găsit și extras din driverul Windows Boot Camp. **Testul A/B e planificat pentru 14 sep** — plan în `pipewire-5363/fthd-masuratori/descrieri/PLAN-test-calibrare-1571.md`, context în `pipewire-5363/JURNAL.md` §3.10.

1. **Cele trei patch-uri de expunere** ([3.3m](#33m--45-septembrie--imaginea-întunecată-cauza-găsită-trei-patch-uri-netrimise)):
   reverificate, descrieri rescrise pe Problem/Reproduction/Changes/Fix/Impact, **aprobare separată
   pe fiecare** înainte de trimitere.
2. **Blocarea din Snapshot — ipoteza lui Vik: e adusă de noi, din alt proiect.**
   ⚠️ Ce am afirmat („nu e de la noi") e **prea tare**: controlul a fost doar pe driver — un modul
   verificat numeric echivalent cu `master` se blochează identic. **Partea de PipeWire n-a fost
   controlată**, iar acolo avem `!2954`, `!2964`, `!2965` acceptate pe 24 august.
   Prima întrebare de răspuns: **conține `pipewire 1.6.8-1` din Debian comiturile noastre?**
   Arborele local `~/.cache/pipewire-5363/src` e `1.6.8-1` din `apt-get source` **plus** patch-urile
   noastre de banc, deci nu răspunde la întrebare. Se verifică în depozitul upstream: în ce tag au
   intrat cele trei MR-uri. Dacă sunt în 1.6.8, controlul corect e o versiune **fără** ele.
3. **Dungajul vertical și tenta verzuie** — grupul `AWB` are 46 de comenzi, driverul folosește 2
   (`descrieri/FIRMWARE-harta.md`). Aceeași metodă ca la expunere.
4. **`#340` — încadrarea corectată**: blocarea mașinii apare și cu reparația de PLL activă. ✅ 13 sep.
5. **Harta firmware-ului, trimisă lui `patjak`?** `descrieri/FIRMWARE-harta.md` — 409 comenzi
   declarate, 43 folosite, nimeni nu are documentul ăsta, iar el a spus pe `#328` că nu știe dacă
   driverul ține de `media` sau `staging`. Candidat real, dar **discuție separată** de cele trei
   patch-uri: una pe rând.

### 3.4 ✅ Ce s-a închis din versiunea veche a acestei secțiuni

- ~~patch local `FTHD_BUFFERS` 4→8~~ — **retras**, trata simptomul ([secțiunea 3.1](#31-cauza-rădăcină-așa-cum-e-ea))
- ~~*fosta* secțiune 3.3, persistența patch-ului 4→8 în scriptul de setup~~ — **fără obiect**, patch-ul nu
  mai există *(numerele se refereau la structura veche a secțiunii; azi [secțiunea 3.3](#33--driver--nouă-pr-uri-deschise-la-patjakfacetimehd-cinci-integrate) e altceva)*
- ~~*fosta* secțiune 3.4, PR upstream `patjak/facetimehd` cu 4→8~~ — **nu s-a trimis și nu se mai trimite**;
  în locul lui au plecat cele șase de mai sus
- ~~„fix-ul propus e de o linie (`SPA_MIN(8u, …)`)"~~ — **infirmat** de analiza de cauză rădăcină

### 3.5 Ce înseamnă asta practic — încă nimic, pe mașina asta

**Atenție la o confuzie ușor de făcut:** !2933, !2941 și !2934 sunt în **master**-ul PipeWire, iar
Debian testing are `1.6.8-1`. Până când Debian livrează o versiune care le conține, pe mașina asta
nu s-a schimbat nimic. La fel pentru cele șase PR-uri de driver — sunt instalate local, dar nu sunt
încă upstream.

Workaround-ul rămâne valabil: `guvcview` sau camera din Chrome, ambele merg V4L2 direct și ocolesc
PipeWire.

## 4. 🟢 Termic & sacadare

**Simptom:** micro-înțepeniri când sunt deschise Chrome și Firefox simultan; nu apărea în mai (vreme răcoroasă).

### 4.1 Diagnostic pe date live (19 iul: 45 min @5 s + 3 h @10 s, PSI/termice/frecvențe/ventilator)

1. **Cauza principală: saturarea CPU-ului (2C/4T) în rafale.** PSI-CPU ≥10% în **8,4% din timp**, vârfuri
   36-54% (procesele stau la coadă după CPU = exact senzația de înțepenit), load până la 6,5; GPU-ul
   (Iris 640) țintuit la 1000 MHz în aceleași momente. **Chrome = primul consumator în ~80% din
   eșantioane, constant ~10-13% CPU și în idle** — un tab lucrează permanent în fundal.
2. **Agravant termic (legătura cu vremea):** ventilator la ≥7000 RPM ~85% din timp chiar la 60°C
   pachet = **evacuare proastă a căldurii** (praf/pastă uscată), nu control prost. Singurul episod real
   de throttling (+115 evenimente, 89-95°C, 11:47-11:49) a început cu ventilatorul prins jos
   (~3900 RPM) după o perioadă liniștită — lag-ul SMC documentat în README. Pe vreme rece marja acoperă
   rafalele — de-aia „nu se întâmpla acum 2 luni".
3. **Exonerate pe date:** memoria (PSI-mem ~0 permanent, max 4%; swap 2,7 GB dar NVMe absoarbe fără
   stall-uri; avail min 694 MB), thermald (corect, powerclamp 0 intervenții), turbo (3,6 GHz susținut).

**Stare instantanee 27 iul 17:30** (idle, 22 min uptime): pachet **62°C**, ventilator 3497 RPM,
`fan1_min=3500`, `fan1_max=7200`, `fan1_manual=0`, throttle counters **0**, PSI-cpu avg300 = 0,71%,
PSI-mem = 0. Consistent: fără sarcină nu e nicio problemă.

### 4.2 De făcut

- [ ] **P1 — curățare fizică ventilator + radiator** (eventual repastare). **Măsura principală.**
      *(13 sep: o face Vik când are timp și anunță; atunci se măsoară înainte/după.)* Note:
      - capacul A1708 = șuruburi **pentalobe P5**; înăuntru **T5**;
      - deconectezi flexul bateriei **înainte** de a atinge radiatorul;
      - **PTM7950** e alegerea corectă pentru un die expus (fără pump-out), superioară pastelor clasice;
      - ⚠️ A1708 are **bateria lipită**; la manipularea heatsink-ului e ușor să atingi cablul antenei;
      - repastarea unui die expus cere aplicare uniformă, fără presiune pe colțuri;
      - estimarea „idle 60 → 48-52°C" e plauzibilă dar e o promisiune, nu o măsurătoare.

      **Măsurarea efectului** (contoarele se resetează la fiecare boot → compară pe interval egal, în
      aceleași condiții: aceleași tab-uri, aceeași oră):
      ```
      /sys/devices/system/cpu/cpu0/thermal_throttle/package_throttle_count
      /sys/devices/system/cpu/cpu0/thermal_throttle/package_throttle_total_time_ms
      ```
      plus temperatura de idle din `hwmon` (`Package id 0`) și RPM-ul mediu.
- [ ] **P2 — identificat tab-ul Chrome permanent activ**: `Shift+Esc` în Chrome → Task Manager →
      sortare după CPU. Ținta: procesul de ~10-13% constant în idle. ± uBlock Origin.

### 4.3 🟡 P5 — daemon de ventilator: designul corect

Ideea de anticipare pe *dT/dt* e legitimă. Implementarea propusă în documentele de analiză era
**nefuncțională și periculoasă** (E3). Design corect:

| Aspect | Varianta greșită | Corect |
|---|---|---|
| sursa de temperatură | `thermal_zone0` = **BAT0** (bateria, 36,3°C) | `hwmon` cu `name == coretemp`, eticheta `Package id 0`, **rezolvat după nume** (numerotarea `hwmonN` nu e stabilă între boot-uri) — sau `thermal_zone1` (`x86_pkg_temp`) |
| mecanism | `fan1_manual=1` + `fan1_output` | **`fan1_min` dinamic**, cu `fan1_manual=0` — ridici *podeaua*, SMC-ul păstrează rampa automată și siguranța |
| plafon | 6200 RPM | `fan1_max` = **7200** (valoarea reală citită din applesmc) |
| perioadă | 500 ms | ≥2 s (citirile applesmc sunt lente și serializate; polling agresiv costă CPU exact când n-ai) |
| eșec | ventilator blocat pe ultima valoare | `ExecStopPost=` care restaurează `fan1_min=3500`; `Restart=on-failure` |
| histerezis | absent (oscilează în jurul pragului) | prag de urcare ≠ prag de coborâre + temporizare de revenire |

**Așteptări realiste:** datele de 3 h arată ventilatorul deja la maxim ~85% din timp — deci daemonul
**nu poate câștiga nimic** în acele 85%. Ajută exclusiv scenariul „rafală care prinde ventilatorul jos
după o perioadă liniștită" (fix episodul de la 11:47). Câștig mic; de făcut **după** curățare, când
podeaua termică scade și scenariul devine relativ mai frecvent.

### 4.4 🟡 Politica Chrome — JSON valid pe Chrome 150

Revalidat pe binarul instalat **8 august**, versiunea **151.0.7922.108** (era 150.0.7871.186 —
verdictul e neschimbat pe versiunea nouă):
`HighEfficiencyModeEnabled` ✅, `MemorySaverModeSavings` ✅, `TabDiscardingExceptions` ✅,
`BackgroundModeEnabled` ✅ — dar `TabFreezingEnabled` ❌ **ABSENT** și `BackgroundTracingAllowed` ❌
**ABSENT** (ar fi ignorate în tăcere — vezi E8).

În `/etc/opt/chrome/policies/managed/`:

```json
{
  "HighEfficiencyModeEnabled": true,
  "MemorySaverModeSavings": 2,
  "TabDiscardingExceptions": ["domeniu-de-pastrat-activ.ro"]
}
```

⚠️ **Politica nu e aplicată** *(verificat 8 aug: `/etc/opt/chrome/policies/managed/` nu există)* —
deci ce urmează e o propunere, nu o stare a sistemului.

Am validat **numele** cheilor, nu și **valoarea** enum-ului `MemorySaverModeSavings` (0/1/2) — se
confirmă imediat în `chrome://policy` după aplicare (acolo se vede dacă o cheie a fost acceptată sau ignorată).

⚠️ **Limitare:** Memory Saver descarcă tab-uri **inactive**. Vinovatul măsurat e un tab **activ în
fundal** (10-13% CPU permanent), pe care politica nu-l atinge. Util ca igienă generală, **nu** ca fix
pentru sacadare. Fix-ul real rămâne identificarea tab-ului ([secțiunea 4.2](#42-de-făcut)).

### 4.5 ❌ Ce nu se face (respins pe datele de 3 h)

Plafonare turbo (throttling ~1% din timp), zswap (zero presiune de memorie), modificări thermald
(powerclamp: 0 intervenții).

---

## 5. 🟡 Suspend & s2idle

### 5.1 Context

S3 e blocat intenționat (toate sleep target-urile `masked`, ETAPA 5e) pentru că nu se trezea fiabil pe
NVMe+EFI Apple. Dar există o cerere reală de utilizare:

```
26 iul 23:30:46  systemd-logind: Suspend key pressed short.
26 iul 23:30:46  systemd-logind: suspend requested from client PID 1884 ('gsd-media-keys')
26 iul 23:30:46  systemd-logind: The system will suspend now!
26 iul 23:30:46  systemd-logind: Unit suspend.target is masked, refusing operation.
```

Won't-fix-ul rămâne tehnic corect pentru **S3**, dar **s2idle** e altceva și merită un experiment controlat.

### 5.2 Stare verificată (27 iul)

```
/sys/power/mem_sleep   →  s2idle [deep]      ← s2idle e disponibil, deep e selectat
/sys/power/state       →  freeze mem disk
masked: sleep.target, suspend.target, hibernate.target, suspend-then-hibernate.target
cmdline: … acpi_backlight=native mem_sleep_default=deep nvme.noacpi=1 i915.enable_dc=0
          nvme_core.default_ps_max_latency_us=0 reboot=pci
```

Doi dintre parametrii „de adăugat" propuși în analize (`i915.enable_dc=0`,
`nvme_core.default_ps_max_latency_us=0`) **sunt deja în cmdline**. `s2idle.target` **nu există** (E7) —
selecția s2idle se face din `mem_sleep_default=s2idle` sau scriind în `/sys/power/mem_sleep`.

### 5.3 🟡 Protocol de experiment (dacă vrei să încerci — P4)

- [ ] 1. **Cel mai ieftin test, fără GRUB, fără unmask:** `echo s2idle | sudo tee /sys/power/mem_sleep`,
         apoi — pentru că `systemctl suspend` ar fi refuzat (target masked) — testul real e
         `sudo sh -c 'echo freeze > /sys/power/state'` **din consolă**, cu nimic important deschis și cu
         jurnal persistent activ.
- [ ] 2. Dacă revine curat de 3-4 ori la rând (inclusiv după **10+ minute** în freeze, nu doar 5 secunde)
         → atunci merită `mem_sleep_default=s2idle` în GRUB + `unmask sleep.target suspend.target`.
- [ ] 3. **Rollback notat ÎNAINTE de test:** re-`systemctl mask …` + scoaterea parametrului din GRUB.
- [ ] 4. **De verificat la fiecare trezire:** ecran, tastatură (`applespi`), touchpad, WiFi (`brcmfmac` —
         cel mai probabil să nu revină), sunet, cameră. Și `journalctl -b -p err` după.

**Așteptare onestă:** s2idle e mai puțin dependent de firmware decât S3, deci are șanse reale. Dar pe
hardware Apple `brcmfmac` + `applespi` sunt exact componentele fragile la resume, iar cipul WiFi are deja
o problemă de sincronizare documentată ([secțiunea 2](#2--wifi-bcm4350--desincronizare-ring-msgbuf)). Probabilitate de succes: rezonabilă, nu garantată.
Beneficiul practic e mic (laptopul e mereu pe AC; lid-close ține sistemul pornit cu ecranul blocat; iar
pornirea nedorită la capac e deja rezolvată — [secțiunea 7](#7--rezolvate-arhivă-tehnică)). De aceea **P4, nu P1**.

Elementele respinse din planurile de suspend (reset PCI pe discul de sistem, scriere 0 în RAPL,
`unmask s2idle.target`): vezi **E1, E2, E7** în Anexa C.

---

## 6. 🔴 Zgomot de log

### 6.1 DMAR — și de ce „fix-ul care păstrează IOMMU" nu există

Pe boot-ul curent: exact 3 mesaje `DMAR: Failed to find handle for ACPI object …`. Sursa lor sunt
intrările **ANDD** din tabela DMAR livrată de Apple:

```
DMAR: ANDD device: 1 name: \_SB.PCI0.I2C0     ← nu se rezolvă
DMAR: ANDD device: 3 name: \_SB.PCI0.I2C2     ← nu se rezolvă
DMAR: ANDD device: 8 name: \_SB.PCI0.SPI1     ← SE rezolvă (de-asta sunt 3 erori, nu 4)
DMAR: ANDD device: 9 name: \_SB.PCI0.UA00     ← nu se rezolvă
```

- ❌ `intel_iommu=on,igfx_off` **nu ajută** (E9): `igfx_off` scoate din translație **doar iGPU-ul** —
  n-are nicio legătură cu I2C/UART. Mesajele ar rămâne identice.
- ❌ `intel_iommu=off` — interzis ([secțiunea 2.4](#24-mitigări-deja-aplicate-8-iul-live--etapa-5g-în-script)).
- ❌ Override de tabelă DMAR din initramfs (`CONFIG_ACPI_TABLE_UPGRADE`) — teoretic posibil, dar DMAR e
  consumată foarte devreme la boot; o tabelă greșit reconstruită poate dezactiva IOMMU sau împiedica
  boot-ul. **Risc real pentru 3 linii cosmetice.**

**Verdict: won't-fix.**

### 6.2 Restul limitărilor hardware — won't-fix (referință)

| Item | De ce nu se poate |
|---|---|
| **Suspend S3 / hibernare** | S3 nu se trezește fiabil pe NVMe+EFI Apple → blocat via `systemctl mask` (ETAPA 5e). Hibernarea ar moșteni aceleași probleme de resume. Pentru s2idle vezi [secțiunea 5](#5--suspend--s2idle) |
| **Broadcom WiFi/BT la repornire** | Cipul rămâne mut la prima comandă (`Reset failed -110`) la ~1 boot din 7. **Repornirea caldă nu e cauza** — efectul din iulie nu s-a repetat pe date noi, vezi [secțiunea 1.3](#13-teoria-warm-reboot--măsurată-nu-presupusă-27-iul) (28 din 209 boot-uri fără patch, 9 din 49 cu patch) |
| **Firmware Apple BCM4350 (WiFi/BT)** | Fișierele nu există public și nici în macOS pt. Mac-urile non-T2: calibrarea stă în OTP-ul cipului (citit deja de `brcmfmac`), datele regulatorii în firmware-ul Apple „bmac" (split-MAC, incompatibil). Investigat 8 iul 2026 — mesajele „failed to load …MacBookPro14,1.*" rămân cosmetice |
| **facetimehd PLL lock** | `Failed to lock S2 PLL` — bug upstream `patjak/facetimehd`; camera merge pe PLL alternativ |
| **ASPM PCIe** | `can't disable ASPM` — Apple BIOS restricționează; `pcie_aspm=off` ar avea alte efecte |
| **Apple ACPI / SGX noise** | `AE_ALREADY_EXISTS`, `_OSC/_PDC AE_NOT_FOUND`, SSDT duplicate, SGX disabled — Apple nu implementează metode ACPI standard / dezactivează SGX. Pur cosmetic |

---

## 7. ✅ Rezolvate (arhivă tehnică)

Probleme închise. Păstrate cu detaliul tehnic care contează, ca să nu fie re-deschise sau re-diagnosticate.

⚠️ **Excepție: [secțiunea 7.9](#79-️-sursele-sunetului-la-fiecare-upgrade-de-kernel) nu e o problemă închisă.** E o capcană recurentă, care se manifestă doar la
upgrade de kernel; stă aici pentru că acolo o cauți, nu în lista de probleme active.

### 7.1 NVRAM `AutoBoot` — pornire nedorită la ridicarea capacului (PASUL 17 din optimize)

**Test fizic TRECUT** (19 iul, boot 16:39): cu `AutoBoot=%00` laptopul rămâne oprit la ridicarea
capacului; pornește doar din buton; valoarea supraviețuiește power-cycle-ului (`07 00 00 80 00` la
recitire după shutdown).

Mecanismul, integral verificat:
- pe Intel **fără T2**, comutatorul citit de SMC e variabila **binară** `AutoBoot` (`%00` = oprit,
  `%03` = pornit) — echivalentul `nvram AutoBoot=%00` din macOS;
- `auto-boot` **ASCII** (`false`/`true`) e varianta **T1/T2**: pe A1708 persistă în NVRAM dar e
  **inertă**. Prima încercare a eșuat exact din cauza asta, deși valoarea persista;
- `efivarfs` acceptă la scriere doar biții standard UEFI — masca `07 00 00 00`. Firmware-ul Apple
  raportează la **citire** `07 00 00 80` (bitul lui propriu), iar `efivarfs_file_write()` respinge cu
  `-EINVAL` orice bit din afara `EFI_VARIABLE_MASK`;
- variabilele sunt imutabile → `chattr -i` înainte de scriere.

Pasul 17 le scrie acum pe amândouă (binară + ASCII).

### 7.2 Kernel — de la 7.0.x la 7.1.6, prin `apt` normal

7.1.1/7.1.2 testate din experimental (22 iun → 11 iul, audit complet verde, zero regresii); `7.1.3-1` a
intrat în forky și meta `linux-image-amd64` s-a reconciliat curat (`7.1.3-1` > `7.1.2-1~exp1`);
kernelurile vechi (7.0.13, 7.1.2~exp1) purjate complet (dpkg + `/boot` + `/lib/modules` + `/usr/src`).
Verificat cap-coadă 11–12 iul: DKMS recompilate + semnate, 0 UBSAN/oops/DMAR-fault, toate driverele
încărcate, accelerare 3D (GBM pe i915) + VA-API (iHD) funcționale. De-acum kernelul vine prin
`apt dist-upgrade` normal.

**Actualizat 8 august: sistemul e pe `7.1.6+deb14-amd64`.** Nu mai e „single-kernel" — `7.1.3` a fost
păstrat deliberat ca rezervă, cu DKMS construit pentru amândouă (`facetimehd` și
`snd_hda_macbookpro`, verificat 8 aug). Upgrade-ul 7.1.3 → 7.1.6 a fost verificat cap-coadă pe
cameră: toate variantele de driver compilează fără warning, `v4l2-compliance` dă **exact** aceleași
50/7 ca pe 7.1.3, captura merge de la 320x240 la 1296x736.

⚠️ **După ce înlocuiești un modul DKMS de mână, verifică `dkms status` pentru *fiecare* kernel pe
care l-ai putea porni.** Un modul se construiește doar pentru kernelele pentru care a fost instalat.
Pe 12 septembrie, după trecerea driverului camerei pe `0.7.2`, el exista doar pentru `7.1.13` — deci
kernelul de rezervă `7.1.12` ar fi pornit **fără cameră**, și s-ar fi văzut abia când ai fi avut
nevoie de el. Reparat cu `sudo dkms install -m facetimehd -v 0.7.2 -k 7.1.12+deb14-amd64`.

⚠️ **La fiecare upgrade de kernel, build-ul DKMS al audio-ului descarcă sursele de pe kernel.org**; pică pentru
`-rc` și cât timp kernel.org nu răspunde. Vezi [secțiunea 7.9](#79-️-sursele-sunetului-la-fiecare-upgrade-de-kernel).

### 7.3 Curățenie repo experimental — **deja făcută** (reverificat 8 aug)

`/etc/apt/sources.list.d/` = `debian.sources`, `github-cli.list`, `google-chrome.sources`,
`vscode.sources`; `/etc/apt/preferences.d/` = **gol**. Niciun fișier `experimental*`. Nimic de făcut.

### 7.4 wireplumber #972 — rezolvat upstream (confirmat 19 iul)

Raportat 12 iul (<https://gitlab.freedesktop.org/pipewire/wireplumber/-/work_items/972>): **ambele**
hook-uri de linking crăpau cu erori Lua pentru stream-uri fără `media.type`. Fix: **MR 861** (Julian
Bouzas, „Fixes #972" — `cutils.getMediaType()` cu fallback „Unknown"), analizat și confirmat corect,
acum în master. Ajunge la noi odată cu un wireplumber **> 0.5.15** în Debian testing (azi: 0.5.15-1,
Installed = Candidate). Nimic de făcut local.
*(Textele `ISSUE_wireplumber_media_type.md` și `REPLY_wireplumber_972_mr861.md` au fost scoase din repo
după rezolvare — rămân în git history, commit `10e6c1d`.)*

### 7.5 Luminozitate „fantomă" (12 iul)

Ecranul se închidea/deschidea singur deși era setat la maxim: senzor ALS (`acpi-als`) +
iio-sensor-proxy + GNOME „Automatic Screen Brightness". Percepția de culori calde/reci era tot
backlight-ul (A1708 n-are True Tone). Fix: **ETAPA 5h** (ambient-enabled off + idle-dim off). Comenzi de
toggle manual în README.
*(Notă: senzorul apare în Linux doar ca `ACPI0008` / driver generic `acpi-als` — identificarea lui ca
„Intersil ISL29023" circulă prin documentații, dar **nu e verificabilă** de aici.)*

### 7.6 Audio rupt pe 7.0.10

Regresie **in-tree** în parser-ul HDA (UBSAN array-index-out-of-bounds → card nereg.), **exclusiv** pe
7.0.10. Reparat upstream în **7.0.12** (0 UBSAN); 7.0.10 dezinstalat. Driverul davidjo n-a avut nevoie
de patch (bug 100% in-tree). Codec confirmat live: `Cirrus Logic CS8409/CS42L83`. Analiza completă +
stack trace: git history.

### 7.7 Bluetooth „nu merge deloc" — soft-block rfkill persistat

`systemd-rfkill` restaura la fiecare boot un rfkill soft-block salvat (de la un disable/enable din GUI).
Dovedit **A/B** că `AutoEnable=true` singur **NU**-l învinge — restaurarea vine înaintea power-on-ului.
Fix: oneshot `bluetooth-rfkill-unblock.service` (unblock ordonat între `systemd-rfkill` și `bluetooth`)
+ `AutoEnable=true`. **ETAPA 5f** + `rfkill` în deps.
*(Fișierul de stare real: `/var/lib/systemd/rfkill/pci-0000:00:1e.0-platform-dw-apb-uart.2:bluetooth` —
nu `platform-applespi:bluetooth`, cum apare prin unele documentații.)*
**Alta** e problema din [secțiunea 1](#1--bluetooth-bcm4350c0--init-eșuat-la-14-din-boot-uri) (`-110` la init) — nu confunda cele două.

### 7.8 Restul

- **Fan floor `fan1_min=3500`** — udev scria ATTR înainte ca `applesmc` să expună atributul (race) →
  înlocuit cu oneshot `macbook-fan-floor.service` care așteaptă atributul. Verificat la reboot.
- **RAPL 22 W / 30 W** — Apple lasă PL1 la 100 W. Race rezolvat după **4 iterații** (`.path` cu inotify
  nu e fiabil pe sysfs; final: regulă udev + reinit thermald, ordonat față de thermald), validat 8/8
  boot-uri. Azi: `constraint_0_name=long_term` = 22 W, `constraint_1_name=short_term` = 30 W.
- **Reboot hang** — `reboot=pci` în GRUB (ETAPA 5a), testat.
- **Suspend hang S3** — toate sleep target-urile `masked` (ETAPA 5e), 4/4 confirmat.
- **`udevadm settle` hang pe 7.0.10** — bound `--timeout=5` (ETAPA 8b); era efect al bug-ului audio.
- **BT „down" după upgrade 7.0.10** — era stare Broadcom după repornire, **nu** kernel (vezi [secțiunea 1](#1--bluetooth-bcm4350c0--init-eșuat-la-14-din-boot-uri)).

### 7.9 ⚠️ Sursele sunetului la fiecare upgrade de kernel

> **Rescrisă pe 23 noiembrie 2026, precizată pe 24 noiembrie.** Varianta veche spunea că kernel.org dă 404 pentru seriile
> EOL. Era greșit: seriile EOL se servesc în continuare. Cauza probabilă a 404-ului din 4 iulie e pana kernel.org din 3–4
> iulie, când `v6.x` și `v7.x` nu răspundeau ([#195](https://github.com/davidjo/snd_hda_macbookpro/issues/195),
> [#196](https://github.com/davidjo/snd_hda_macbookpro/issues/196)); log-ul nostru de build e din 4 iulie, din timpul penei.
> Pana ne-o semnalase chiar davidjo pe #187, la două ore după comentariul nostru. Pe 23 noiembrie, kernel.org dă 200
> pentru 7.0, 7.0.13, 7.1, 7.2, 6.13, 6.11, 6.1 și 5.4, și 404 doar pentru `linux-7.4-rc4.tar.xz` din directorul de release.
> Kernelurile `-rc` există acolo doar ca snapshot git
> (`git.kernel.org/torvalds/t/linux-7.4-rc4.tar.gz`: 200), din care instalatorul nu descarcă. Primul control, cu
> `linux-7.4-rc5`, nu dovedea nimic: rc5 nu era încă lansat (ultimul e rc4, 22 noiembrie). Corectura e publicată pe [#187](https://github.com/davidjo/snd_hda_macbookpro/issues/187#issuecomment-7105924092)
> și în comentariul nostru de pe [#189](https://github.com/davidjo/snd_hda_macbookpro/pull/189#issuecomment-4881034632).

`install.cirrus.driver.sh` din `snd_hda_macbookpro` are nevoie de sursele `sound/hda` ale kernelului. Codul din upstream
`master`, pe care îl instalează setup-ul și care rulează pe MacBook din 23 noiembrie, le descarcă de pe kernel.org: întâi
`linux-<versiunea întreagă>.tar.xz`, apoi `linux-<X.Y>.tar.xz`. Descărcarea eșuează pentru kernelurile `-rc` și cât timp
kernel.org nu răspunde. Pachetul de kernel rămâne atunci configurat pe jumătate (`iF`, fără initramfs și fără intrare GRUB);
`sudo dpkg --configure -a` reia build-ul și restul instalării.

[PR #189](https://github.com/davidjo/snd_hda_macbookpro/pull/189), scris de aici, face scriptul să folosească întâi sursa
locală, pachetul Debian `linux-source-<X.Y>`. E deschis din 14 iunie, `mergeable`. Până se acceptă, `linux-source` nu e
folosit; din 24 noiembrie etapa 1 nici nu-l mai instalează. Până pe 23 noiembrie, pe MacBook rula codul din acest PR,
iar regula „instalează `linux-source-<X.Y>` înainte de upgrade” era necesară doar pentru el. [Issue #187](https://github.com/davidjo/snd_hda_macbookpro/issues/187) e închis de
Viorel din 6 octombrie.

`facetimehd` nu e afectat (nu descarcă nimic).

## 8. 🟡 Opriri spontane — cauză nedeterminată

> **Secțiune nouă, 8 august 2026.** Problema exista din 26 iulie și **nu figura în acest fișier**,
> deși e singura de aici fără niciun diagnostic. Investigația completă, cu jurnale și cronologie,
> e în `pipewire-5363/documente-locale/ISSUE_opriri_spontane.md` — **numai local pe laptop**,
> fiindcă e specifică acestei mașini și conține extrase brute de jurnal. *(Mutat acolo pe 12
> septembrie, din rădăcina proiectului; directorul acela e sub git local, fără remote.)*

> **Recidivă pe 24 septembrie 2026, ora 11:48:34 — și de data asta avem punctul de moarte.**
> Netconsole (MacBook → Lenovo) a dus mai departe decât a apucat discul: jurnalul local se oprește la
> 11:48:32.180, log-ul primit merge până la 11:48:34.690. Ultima linie: `facetimehd: Virtual VTT
> enabled`. Pe o pornire sănătoasă urmează în ~20 ms `S2 DRAM memory address`, `Rewrite DDR mode
> registers succeeded`, `Full memory verification succeeded` — **deci a murit în bringup-ul DDR40**,
> după `Failed to lock S2 PLL` și `DDR40 PHY PLL locked on safe settings`. Modulul care se încărca era
> cel **stock 0.7.2 din DKMS**, nu un build de probă. Expunere măsurată: 15 încărcări de modul în ziua
> aia, o moarte. Detalii în JURNAL §38.

**Cinci opriri abrupte între 26 iulie și 5 august**, fără ca laptopul să fie oprit de utilizator și
**fără nicio urmă în jurnal** — journald se oprește odată cu mașina, deci ultimul lucru scris e o
intrare normală.

**Eliminate, cu dovada:** termic (66 °C sub încărcare, prag 100 °C, zero throttling în boot-urile
care au murit), suspendare (ținte `masked`, zero `PM: suspend` în tot istoricul — reverificat 8 aug),
**kernel panic** (`kernel.panic=10` ar fi repornit în 10 s; pauzele reale până la boot-ul următor au
fost **92 s** și **98 s** — deci nu a intrat în panic), disc (zero erori NVMe/EXT4), DMA/IOMMU,
MCE/RAM, și WiFi ca declanșator direct (ultimele evenimente sunt cu ore înainte de fiecare cădere).

**De ce nu se prinde nimic:** `iTCO_wdt: device disabled by hardware/BIOS` — firmware-ul Apple
dezactivează watchdog-ul hardware. `/sys/fs/pstore` e gol, netconsole nu e configurat. Mașina nu are
în acest moment **niciun** mecanism prin care să lase o urmă când moare.

**Cele două ipoteze rămase**, pe care jurnalele nu le pot separa:

1. **blocaj complet al kernelului** — nimic nu mai rulează, deci nimic nu mai scrie; ar fi urmat de
   apăsarea butonului după ~90 s, ceea ce se potrivește cu pauzele măsurate;
2. **întrerupere de alimentare la nivel SMC/firmware** — la fel de tăcută pentru sistemul de operare.

⚠️ Alimentarea **nu e eliminată** — e eliminată doar *pe intervalul măsurat* (tensiunea bateriei
perfect plată, 12,399–12,401 V, până cu 7 minute înainte). Indiciu slab pentru (2): după o cădere,
bateria pierduse ~1,3 Wh și se încărca la 12,2 W, deci sistemul trăgea din baterie sub încărcare —
alimentatorul de 61 W poate să nu acopere vârful. Bateria e la **62% sănătate, 1436 de cicluri**.

Kernelul e `tainted` de două module out-of-tree (`facetimehd`, `snd_hda_codec_cs8409`). Un blocaj de
driver e plauzibil pentru două dintre căderi, dar **nu explică** cele trei nocturne, cu mașina inactivă.

### 8.1 Instrumentarea (netconsole, panic-on-lockup, test cu blacklist) — scoasă de pe listă, 30 august

> **Actualizare 16–17 sep:** netconsole merge în ambele sensuri — MacBook→Lenovo prin
> `netconsole-macbook.service` (există din august; Lenovo scrie în `/var/log/netconsole/kernel.log`),
> iar din 17 sep și Lenovo→MacBook (receptorul `netconsole-asculta` repornit și activat la autentificare).
> Pe 16 sep au fost instalate și validate pe MacBook `gdb`, `rr`, `valgrind`, `perf`, `bpftrace`,
> `trace-cmd`, cu `kernel.perf_event_paranoid=1` în `/etc/sysctl.d/90-depanare-vik.conf`; `v4l2-tracer`
> era deja instalat. KASAN rămâne doar pe Lenovo — motivul în `pipewire-5363/JURNAL.md` §5.0.

Nimic din familia asta nu s-a confirmat necesar — fenomenul nu s-a mai repetat, deci nu există ce
diagnostic să instrumentăm acum. Nu se urmărește activ. Dacă recidivează, secțiunea 8 de mai sus
tot are diagnosticul complet ca să se reia de acolo.

### 8.2 Stare de fapt

> **Reverificat pe 13 septembrie, cu două instrumente independente** — sfârșitul jurnalului fiecărui
> boot și `/var/log/shutdown-verb.log`, care se confirmă reciproc pe tot intervalul acoperit:
>
> - **7 opriri abrupte între 3 sep 09:07 și 4 sep 20:34** — toate în boot-uri cu **3 până la 98 de
>   încărcări** ale modulului `facetimehd`, adică în seria de teste de reîncărcare, **nu** opriri
>   spontane în sensul de mai sus;
> - **13 opriri ordonate la rând de atunci**, până pe 13 sep.
> - **16 sep, 05:46 — a opta moarte la reîncărcare:** capcana de ieșire a unui test a dat
>   `modprobe facetimehd` (`0.7.2`, nereparat). Cutia neagră arată `Failed to lock S2 PLL`,
>   `DDR40 PHY PLL locked on safe settings`, `STRAP valid`, `Configuring DDR PLLs for 450 MHz`, apoi
>   nimic; jurnalul se oprește la `fthd_hw_deinit`, iar `last -x` spune `crash`. **Fără** reset PCI
>   înainte. Detalii: `pipewire-5363/JURNAL.md` §3.6.
>
> **Ce explică reparația PLL** ([facetimehd #340](https://github.com/patjak/facetimehd/pull/340)):
> blocările la reîncărcarea modulului **după un timeout de firmware** — cu bucla originală 2 din 18,
> cu primul comit al reparației **0 din 120**.
>
> ⚠️ **Ce NU explică:** două dintre cele 7 (`-15`, `-14`, 4 sep seara) au murit **cu bucla reparată**
> la fiecare încărcare, fără niciun timeout de firmware: în `insmod`-ul de după un reset de bus PCI
> al camerei (`echo 1 > /sys/bus/pci/devices/0000:03:00.0/reset`), **în aceeași fereastră DDR40**
> (`fthd_hw.c:411–444` pe master) ca moartea prinsă complet cu bucla originală. Resetul nu omoară determinist
> (un boot a supraviețuit la 64). Care acces omoară: **neexplicat**. După 4 sep resetul a mai fost
> folosit doar de două ori (6 sep), fără moarte, și nicio oprire abruptă — corelație, nu dovadă. O a treia (`-22`) a venit după ~6 ore de
> inactivitate, tot neexplicată. **Știut din 4 sep seara**; descrierea #340 a fost corectată în
> consecință abia pe **13 sep**.
>
> **Nu e dovedit nici că explică cele cinci opriri spontane de mai sus**, dintre care trei noaptea,
> cu mașina inactivă. Tabelul complet, boot cu boot: `pipewire-5363/JURNAL.md` §3.6.
>
> ⚠️ **Driverul implicit actual, `0.7.2`, NU are reparația** — nici master nu o are. Pe 13 sep, a doua
> pornire pe el a ieșit `Failed to lock S2 PLL: 0xc902c902` fără nicio linie de bypass, adică exact
> starea pe care #340 o repară.
>
> ⚠️ **Logger-ul de opriri n-a scris nimic între 30 aug și 4 sep.** Prima versiune scria în
> `/var/log` după ce systemd remontase deja `/` read-only; append-ul eșua în tăcere. Versiunea
> reparată (remontează rw cât scrie) e instalată pe **4 sep, 19:26**. Deci datele de corelare pentru
> Bluetooth (§1.4) încep abia de atunci, nu din 30 august.

**Nicio recidivă din 5 august — reconfirmat 30 august, 25 de zile curate.** Ultimele trei opriri
din documentul original (7-8 aug) aveau toate `systemd-shutdown` în jurnal — ordonate. Verificat
din nou acum: `last -x` arată trei reporniri (24-26 aug) marcate „crash", dar jurnalul lor arată
secvență completă și ordonată (`systemd-reboot.service: Finished`, `Shutting down` curat) — e o
particularitate a lui `last` la perechea reboot-urilor, nu o recidivă reală.

---

## 9. ❌ Ce NU se face — listă consolidată

| Propunere | Motiv | Detaliu |
|---|---|---|
| Reset PCI pe `0000:01:00.0` la resume | **E discul de sistem** — corupere de filesystem | E1 |
| Scriere 0 în `constraint_0_power_limit_uw` | N-are legătură cu NVMe; ar șterge limita de 22 W | E2 |
| `fan1_manual=1` | Scoate SMC-ul din buclă; fără rampă de siguranță dacă daemonul moare | E3 |
| Shim `LD_PRELOAD` pe `VIDIOC_REQBUFS` | Atacă stratul greșit — numărul de buffere curge de sus în jos | E6 |
| `intel_iommu=off` | Transformă DMA blocat în corupere silențioasă de memorie | [secțiunea 2.4](#24-mitigări-deja-aplicate-8-iul-live--etapa-5g-în-script) |
| `intel_iommu=on,igfx_off` pentru mesajele DMAR | `igfx_off` afectează doar iGPU; mesajele vin din ANDD | E9 |
| Override de tabelă DMAR din initramfs | Risc de boot/IOMMU pentru 3 linii de log | [secțiunea 6.1](#61-dmar--și-de-ce-fix-ul-care-păstrează-iommu-nu-există) |
| Extragerea `.hcd` din macOS | Nu rezolvă `-110`; ne-redistribuibil; transportul citat e greșit (USB vs UART) | E11 |
| Plafonare turbo / zswap / modificări thermald | Respinse pe datele de 3 h din 19 iul | [secțiunea 4.5](#45--ce-nu-se-face-respins-pe-datele-de-3-h) |
| DKMS fork pentru `brcmfmac` (ca primă opțiune) | Cost de întreținere mare; upstream e calea corectă | [secțiunea 2.5](#25-opțiuni-deschise) |
| `systemctl unmask s2idle.target` | Ținta nu există în systemd | E7 |
| Politici Chrome `TabFreezingEnabled` / `BackgroundTracingAllowed` | Absente și din Chrome 150, și din **151** (reverificat 8 aug) — ignorate în tăcere | E8 |

---

## 10. Implementate în script (referință — 9 etape)

| # | Ce | Detaliu |
|---|---|---|
| 1-6 | Hardware base | deps (+`rfkill`, `iw`), audio CS8409, cameră FaceTime HD, GRUB/suspend fixes, **Bluetooth unblock+AutoEnable (5f)**, **WiFi: power-save off + `kernel.panic=10` (5g)**, **luminozitate fixă: auto-brightness ALS + idle-dim off (5h)**, VA-API |
| 7 | Touchpad UX | tap-to-click + natural scroll + disable-while-typing |
| 8 | Thermal | thermald + lm-sensors + RAPL PL1=22 W/PL2=30 W + fan floor 3500 RPM (oneshot service, race-safe) |
| 9 | Cosmetic / jurnal | GNOME media-keys (hibernate/playback-repeat) + usb-protection off + `applespi fnmode=1` |

`macbook-debian-optimize.sh`: 17 pași, dintre care **pasul 17** = NVRAM `AutoBoot` ([secțiunea 7.1](#71-nvram-autoboot--pornire-nedorită-la-ridicarea-capacului-pasul-17-din-optimize)).

---

## Anexa A — catalog „log noise" per boot

Pentru fiecare boot apar ~40 mesaje „error/warning". Toate sunt clasificate mai jos — **benigne cu o
singură excepție**, rândul marcat `A!` (Bluetooth `-110`), care apare pe **27 din 195** de boot-uri și
**nu** e zgomot. *(Cifre reverificate 8 august, 196 de boot-uri în jurnal.)*

| Cat | Mesaj jurnal | Frecvență | Cauza reală |
|---|---|---|---|
| C | `ACPI Error: AE_ALREADY_EXISTS, SSDT already loaded` | 19×/boot | Apple SSDT-uri duplicate; kernel ignoră al doilea |
| C | `ACPI Error: Aborting method \_PR.CPU*._OSC/PDC/GCAP/APPT` | ~10×/boot | Apple nu implementează metode ACPI standard |
| C | `ACPI BIOS Error: Could not resolve symbol [\_SB.OSCP]` | 2×/boot | Apple nu expune `_OSC` global |
| B | `DMAR: Failed to find handle … I2C0/I2C2/UA00` | 3×/boot | intrări ANDD Apple nerezolvabile ([secțiunea 6.1](#61-dmar--și-de-ce-fix-ul-care-păstrează-iommu-nu-există)) |
| B | `Bluetooth: hci0: BCM: failed to write update baudrate (-16)` | 168/195 boot-uri | BCM4350 refuză upgrade baud; rămâne 115200, BT OK ([secțiunea 1](#1--bluetooth-bcm4350c0--init-eșuat-la-14-din-boot-uri)) |
| **A!** | `Bluetooth: hci0: BCM: failed to write update baudrate (-110)` + `Reset failed (-110)` | **27/195 boot-uri** | **NU e benign: BT mort tot boot-ul** ([secțiunea 1](#1--bluetooth-bcm4350c0--init-eșuat-la-14-din-boot-uri)) |
| B | `Bluetooth: hci0: BCM: firmware Patch file not found 'brcm/BCM.hcd'` | 168/195 | firmware patch opțional, nu există în Debian |
| B | `brcmfmac: failed to load …MacBookPro14,1.bin/.txt/.clm_blob` | ~8×/boot | caută variante Apple, cade pe generic (WiFi OK; fișierele nu există — [secțiunea 6.2](#62-restul-limitărilor-hardware--wont-fix-referință)) |
| C | `nvme0n2: partition table beyond EOD, truncated` | 1×/boot | al 2-lea namespace al NVMe-ului Apple (proprietar/gol); pe toate kernelele |
| C | `facetimehd: Failed to lock S2 PLL` | 1×/boot | bug upstream driver; camera merge pe PLL alternativ |
| C | `facetimehd: can't disable ASPM` | 1×/boot | Apple BIOS restricționează ASPM |
| C | `facetimehd: module verification failed - tainting kernel` | 1×/boot | DKMS nesemnat în keyring; benign fără Secure Boot. *(Azi modulul **e** semnat cu cheia DKMS — mesajul poate să nu mai apară.)* |
| C | `hci_uart_bcm: Unexpected ACPI gpio_int_idx / No reset resource` | 3×/boot | Apple ACPI lipsuri; fallback OK |
| A | `gsd-media-keys: Failed to grab … hibernate/playback-repeat` | 1×/login | rezolvat ETAPA 9 (keybinding golit) |
| A | `gsd-usb-protection: Failed to fetch USBGuard` | 2×/boot | rezolvat ETAPA 9 (usb-protection off) |
| C | `x86/cpu: SGX disabled or unsupported by BIOS` | 1×/boot | Apple BIOS dezactivează SGX |

**Concluzie:** zero crash/oops/UBSAN la un boot normal (0 din 8 iul încoace). Categoria A e curățată
(ETAPA 9); restul sunt Apple ACPI/firmware quirks inevitabile (C) sau cu trade-off nejustificat (B).
**Două excepții care NU sunt zgomot:** `-110` la Bluetooth ([secțiunea 1](#1--bluetooth-bcm4350c0--init-eșuat-la-14-din-boot-uri)) și `Invalid packet id` la WiFi ([secțiunea 2](#2--wifi-bcm4350--desincronizare-ring-msgbuf)).

---

## Anexa B — comenzi de verificare (read-only) + capcane

Toate cifrele marcate „verificat" vin de aici, rulate **27 iulie 2026**. Nimic nu modifică sistemul.

```bash
# --- termic / ventilator ---
for f in fan1_min fan1_max fan1_output fan1_input fan1_manual; do
  echo "$f = $(cat /sys/devices/platform/applesmc.768/$f)"; done
for z in /sys/class/thermal/thermal_zone*; do echo "$z: $(cat $z/type) = $(cat $z/temp)"; done
grep -H . /sys/class/hwmon/hwmon*/name          # numerotarea NU e stabilă între boot-uri
grep -H . /sys/devices/system/cpu/cpu0/thermal_throttle/*
head -1 /proc/pressure/{cpu,memory,io}

# --- RAPL ---
grep -H . /sys/class/powercap/intel-rapl:0/constraint_*_{name,power_limit_uw}

# --- WiFi: frecvența desincronizării ---
journalctl _TRANSPORT=kernel --since "2026-05-19" -g "Invalid packet id" | grep -c "Invalid packet id"
journalctl _TRANSPORT=kernel --since "2026-07-08 08:00" -g "Invalid packet id" | grep -c "Invalid packet id"
journalctl _TRANSPORT=kernel --since "2026-05-19" -g "Invalid packet id" -o short-iso \
  | grep "Invalid packet" | awk '{print substr($1,1,10)}' | sort | uniq -c

# --- Bluetooth: distribuția eșecurilor pe boot-uri ---
journalctl _TRANSPORT=kernel --since "2026-05-19" -g "update baudrate" | grep -oE '\(-[0-9]+\)' | sort | uniq -c
journalctl _TRANSPORT=kernel --since "2026-05-19" -g "BCM: Reset failed" | grep -c "Reset failed"
journalctl _TRANSPORT=kernel --since "2026-05-19" -g "BCM: chip id"     | grep -c "chip id"
hciconfig -a; bluetoothctl show
readlink -f /sys/class/bluetooth/hci0        # -> …/dw-apb-uart.2/… (transport UART, nu USB)

# --- Bluetooth: corelația eșec vs. durata opririi (secțiunea 1.3) ---
# boot-urile ca JSON (index, boot_id, first_entry, last_entry în µs):
journalctl --list-boots -o json > boots.json
# boot_id-urile cu BT mort:
journalctl _TRANSPORT=kernel --since "2026-05-19" -g "BCM: Reset failed" -o json \
  | python3 -c "import sys,json; print('\n'.join(sorted({json.loads(l)['_BOOT_ID'] for l in sys.stdin})))"
# apoi: gap[i] = (first_entry[i] - last_entry[i-1]) / 1e6  → tabel de contingență la pragul de 45 s

# --- cameră ---
grep -n "FTHD_BUFFERS" /usr/src/facetimehd-0.7.0.1/fthd_drv.h
grep -rn "MAX_BUFFER" /usr/src/facetimehd-0.7.0.1/    # gol -> FTHD_MAX_BUFFER_SIZE nu există
apt-cache policy pipewire wireplumber

# --- suspend ---
cat /sys/power/mem_sleep /sys/power/state /proc/cmdline
systemctl list-unit-files | grep -E "sleep|suspend|hibernate"

# --- DMAR ---
journalctl -k -g "ANDD device"; journalctl -k -g "Failed to find handle"

# --- sursa kernel (verificarea punctului de inserție brcmfmac) ---
tar -tf /usr/src/linux-source-7.1.tar.xz | grep brcmfmac/msgbuf.c    # întâi calea exactă
tar -xf /usr/src/linux-source-7.1.tar.xz linux-source-7.1/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.c
grep -c "brcmf_msgbuf_rx_process"        …/msgbuf.c   # 0    -> funcția propusă nu există
grep -n  "brcmf_msgbuf_process_rx_complete" …/msgbuf.c   # 1147 -> numele real

# --- politici Chrome (validare nume pe binarul instalat) ---
for p in HighEfficiencyModeEnabled MemorySaverModeSavings TabDiscardingExceptions \
         TabFreezingEnabled BackgroundTracingAllowed; do
  strings -a /opt/google/chrome/chrome | grep -qx "$p" && echo "PRESENT $p" || echo "ABSENT  $p"; done

# --- igienă apt ---
ls /etc/apt/sources.list.d/ /etc/apt/preferences.d/
```

**Capcane de reținut:**

1. **`journalctl -k` implică `-b`** — doar boot-ul curent. Orice statistică istorică trebuie făcută cu
   `_TRANSPORT=kernel --since …`. Nota greșită „0 evenimente WiFi din 1 iulie" din versiunile vechi ale
   acestui fișier vine exact de aici.
2. **`journalctl … | grep -c`** numără și liniile de separator dintre boot-uri (`-- Boot … --`) — de aici
   al doilea `grep` cu textul explicit.
3. **`journalctl --list-boots | wc -l`** include linia de antet: N linii = **N−1 boot-uri**
   (la 8 august: 197 linii = 196 de boot-uri).
4. **Verbul de shutdown nu e persistat** — `journald` se oprește înainte de `systemd-shutdown`. Nicio
   linie `Rebooting.`/`Powering off.` în tot jurnalul. De aici nevoia hook-ului din [secțiunea 1.4](#14--de-făcut).
5. **`dkms` nu e în `$PATH`-ul userului** — e la `/usr/sbin/dkms`.
6. **Numerotarea `hwmonN` nu e stabilă între boot-uri** — se rezolvă întotdeauna după `name`.

---

## Anexa C — propuneri respinse, cu dovada (ca să nu fie repropuse)

Analize externe generate pe 26 iul 2026 (fostele `hard_issues_deep_analysis.md`,
`todo_full_technical_breakdown.md`, `unresolved_todo_technical_plan.md`) au propus 11 lucruri greșite,
dintre care **3 ar strica sistemul** dacă s-ar executa. Concluzia lor globală („5 din 5 probleme sunt
100% solvabile") nu se susține pe datele reale.

### C.1 Ar strica sistemul

| # | Propunerea | De ce e greșită (dovadă) |
|---|---|---|
| **E1** | `echo 1 > /sys/bus/pci/devices/0000:01:00.0/reset` la wake — „resetează controllerul PCI NVMe" | `01:00.0` **este** controllerul NVMe pe care stă rootfs-ul: `Apple Inc. S3X NVMe Controller`. Un FLR pe discul de sistem, dintr-un script care rulează *de pe* acel disc = I/O eșuat în mijlocul resume-ului → în cel mai bun caz remount read-only, în cel mai rău corupere de filesystem. **De nu executat niciodată.** |
| **E2** | `echo 0 > /sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw`, comentat „forțează NVMe în PS0" | N-are nicio legătură cu NVMe. E limita RAPL **long_term a CPU-ului**: `constraint_0_name = long_term`, `= 22000000`. Ar șterge exact setarea de 22 W pusă de ETAPA 8 și ar cere o limită de 0 W |
| **E3** | Daemon de ventilator care citește `thermal_zone0` ca temperatură CPU și scrie `fan1_manual=1` | **Două erori.** (a) `thermal_zone0` = **BAT0** (bateria, 36,3°C); CPU-ul e `thermal_zone1 = x86_pkg_temp` (62°C) — praguri de 75°C nu s-ar atinge niciodată, daemonul n-ar face nimic. (b) `fan1_manual=1` **scoate SMC-ul din buclă** (`README.md` avertizează explicit) — dacă daemonul moare, ventilatorul rămâne fixat, fără rampă de siguranță. Plus plafon propus 6200 < `fan1_max` real 7200. Design corect: [secțiunea 4.3](#43--p5--daemon-de-ventilator-designul-corect) |

### C.2 Ar face fix-ul inoperant

| # | Propunerea | Realitatea verificată |
|---|---|---|
| **E4** | Patch `brcmfmac` în `brcmf_msgbuf_rx_process()`, apel `brcmf_msgbuf_pktid_find()` | Niciuna dintre funcții nu există în kernel 7.1 (`grep -c` = 0 în `msgbuf.c`). Numele reale: **`brcmf_msgbuf_process_rx_complete()`** (l. 1147) și **`brcmf_msgbuf_get_pktid()`** (l. 367). Patch-ul nu s-ar aplica. Versiunea corectată: [secțiunea 2.6](#26-patch-defensiv--versiunea-corectă-dacă-se-merge-pe-b-sau-c) |
| **E5** | `dev_kfree_skb_any(skb)` pe un skb cu `nr_frags` corupt | Chiar asta e calea care crapă: `skb_release_data()` iterează `shinfo->nr_frags` și dereferențează fiecare fragment. Eliberarea unui skb cu `nr_frags = 125` **re-declanșează** GPF-ul pe care patch-ul vrea să-l prevină. Trebuie sanitizat **înainte** de eliberare |
| **E6** | Shim `LD_PRELOAD` pe `VIDIOC_REQBUFS` care „forțează PipeWire să aloce 8 buffere" | Atacă stratul greșit. `REQBUFS` e apelat de SPA **cu numărul deja negociat** cu clientul (tot 4). Un shim care umflă `req.count` în kernel nu spune nimănui de deasupra: SPA tot își dimensionează array-ul la 4, Snapshot tot le ține pe toate 4. **Dovadă:** driver nepatch-uit + `min-buffers=5` → **0 cadre** (`mmap_init -ENOMEM`) — numărul curge de sus în jos. În plus **driverul e deja la 8**. Pârghia reală e `min-buffers` pe client |
| **E7** | `systemctl unmask s2idle.target` | `s2idle.target` nu există în systemd. Țintele reale: `sleep`, `suspend`, `hibernate`, `hybrid-sleep`, `suspend-then-hibernate`. Selecția s2idle se face din `mem_sleep_default=s2idle` sau `/sys/power/mem_sleep` |
| **E8** | Politică Chrome cu `TabFreezingEnabled` + `BackgroundTracingAllowed` | Ambele **ABSENTE** din binarul Chrome 150 — ar fi ignorate în tăcere. JSON valid: [secțiunea 4.4](#44--politica-chrome--json-valid-pe-chrome-150) |
| **E9** | `intel_iommu=on,igfx_off` elimină `DMAR: Failed to find handle` păstrând IOMMU | `igfx_off` scoate din translație **doar iGPU-ul**. Mesajele vin din intrările **ANDD** (I2C0/I2C2/UA00) — nicio legătură cu grafica. Ar rămâne identice. [Secțiunea 6.1](#61-dmar--și-de-ce-fix-ul-care-păstrează-iommu-nu-există) |
| **E10** | `PATCH[0]` în `dkms.conf` face patch-ul camerei să supraviețuiască reinstalării | Rezolvă doar jumătate: scriptul recreează **tot** `/usr/src/facetimehd-$VER` prin `cp -r` din clona proaspătă, deci și `dkms.conf` editat și `patches/` dispar. (`PATCH[0]`/`PATCH_MATCH[0]` **sunt** directive DKMS reale — problema e alta.) **Devenit fără obiect 8 aug:** patch-ul pe care trebuia să-l persiste a fost retras, vezi [secțiunea 3.4](#34--ce-s-a-închis-din-versiunea-veche-a-acestei-secțiuni) |
| **E11** | `.hcd`-ul extras din macOS ar rezolva „inclusiv upgrade-ul de baudrate" | **Trei probleme.** (a) Calea citată e `IOBluetoothHostControllerUSBTransport.kext`, dar cipul e pe **UART**, nu USB. (b) `.hcd` e un patch aplicat **după** reset-ul reușit; pe boot-urile cu `-110` secvența moare înainte — nu apare nici `chip id 92`, nici căutarea `.hcd` ([secțiunea 1.2](#12-statistica--reverificată-pe-196-de-boot-uri-19-mai--8-aug)). (c) Eroarea `-16` are cauza în ACPI (`No reset resource`), nu în lipsa patch-ului |

### C.3 Afirmații nesusținute (nu greșite dovedit, dar nici verificabile)

| Afirmație | Observație |
|---|---|
| senzorul ALS e „Intersil ISL29023" | Din Linux se vede doar `ACPI0008` / driverul generic `acpi-als`. Neverificabil — de nu prezentat ca fapt |
| fișierul de stare rfkill = `platform-applespi:bluetooth` | Calea reală: `…/rfkill/pci-0000:00:1e.0-platform-dw-apb-uart.2:bluetooth`. Mecanismul descris e corect, numele nu ([secțiunea 7.7](#77-bluetooth-nu-merge-deloc--soft-block-rfkill-persistat)) |
| „Apple lasă PL1=100 W, **PL2=125 W**" | PL1=100 W e confirmat. PL2=125 W nu apare în nicio măsurătoare proprie |
| plafonul de 16 MB al driverului = `FTHD_MAX_BUFFER_SIZE` | Constanta **nu există** în sursă. Observația rămâne validă ca notă istorică; PR-ul cu 8 buffere pentru care conta nu s-a mai trimis ([secțiunea 3.4](#34--ce-s-a-închis-din-versiunea-veche-a-acestei-secțiuni)) |
| „SMC așteaptă 6-10 s peste 85°C"; „PROCHOT → 1,4 GHz" | Ordinul de mărime al lag-ului e confirmat de README (~20-30 s la sarcină bruscă), dar cifrele exacte nu vin din nicio măsurătoare. Monitorizarea de 3 h a măsurat altceva: ventilator ≥7000 RPM ~85% din timp și **un singur** episod de throttling |
| „100% solvabil" ×5 | Niciuna dintre cele 5 nu e demonstrat 100% solvabilă; 2 din 5 aveau propuneri care nu funcționează (E6) sau nu se aplică (E4) |

### C.4 Ce era corect în acele documente și s-a păstrat aici

NVRAM `AutoBoot` binar vs `auto-boot` ASCII, inclusiv masca `07 00 00 00` vs `07 00 00 80` și respingerea
cu `-EINVAL` ([secțiunea 7.1](#71-nvram-autoboot--pornire-nedorită-la-ridicarea-capacului-pasul-17-din-optimize)) · istoricul RAPL în 4 iterații ([secțiunea 7.8](#78-restul)) · mecanismul race-ului rfkill ([secțiunea 7.7](#77-bluetooth-nu-merge-deloc--soft-block-rfkill-persistat)) ·
aritmetica bufferelor camerei, 1280×720 NV12 ≈ 1,38 MB × 8 ≈ 11 MB (azi fără obiect, [secțiunea 3.4](#34--ce-s-a-închis-din-versiunea-veche-a-acestei-secțiuni)) · regresia audio 7.0.10
([secțiunea 7.6](#76-audio-rupt-pe-7010)) · `PATCH[0]`/`PATCH_MATCH[0]` ca directive DKMS reale (E10) · ghidul de demontare A1708 —
pentalobe P5, T5 înăuntru, bateria deconectată prima, PTM7950 pentru die expus ([secțiunea 4.2](#42-de-făcut)).

## Retestare MR-uri PipeWire/WirePlumber — 2026-10-26T06:09:40.248832+02:00

- [x] Patru MR-uri deschise și16 integrări anterioare verificate live; masterele/ramurile neschimbate.
- [x]48 capturi fizice și12 controale de oprire pe MacBook/Lenovo, identități și restaurare confruntate din brut.
- [x] Conversii GST, sanitizatori, parametru volume și procese i386: comportamentele reparațiilor confirmate.
- [ ] Urmărire !2951; decizia12oct este să nu facem noi rebase automat. La27oct API-ul dă unchecked/has_conflicts:false; need_rebase nu este reconfirmat de această actualizare.
- [ ] Viorel: precizare în descrierea !3078, pe baza filtrului SPA real; codul backportului nu cere schimbare.
- [ ] Observație separată: primul config_load_abspath Lenovo eșuat nu s-a reprodus; nu se pretinde o cauză demonstrată.

[Raport și dovezi](pipewire-5363/rezultate/retestare-mr-pw-wp-20261026-050201/RAPORT.md). Auditul nu a modificat codul propus sau configurația sistemelor și nu a publicat nimic.


## 2026-10-26T07:49:02.456930+02:00 — Teste suplimentare MR-uri PipeWire

- [x] Fiecare dintre cele4 MR-uri verificat separat pe MacBook/Lenovo; reanaliză din brut.
- [ ] Defect separat existent: mute nu afectează PCM în pluginul SPA volume, înainte și după !3079; verificat x86_64/i386. Nu este o regresie a MR-ului.
- [ ] Rebase !2951 și precizarea descrierii !3078 rămân.

[Raport](pipewire-5363/rezultate/teste-suplimentare-mr-20261026-073156/RAPORT.md). Fără modificări ale propunerilor sau publicare.


## 2026-10-26T18:37:40.126035+02:00 — Review-uri Chromium/WebRTC

- [x] Audit live al celor4 CL-uri și al patchset-urilor locale; [raport](pipewire-5363/rezultate/audit-recenzie-live-20261026-181556/RAPORT.md).
- [x] PipeWire !3077,!3078,!3079 integrate, confruntate cu varianta testată.
- [x] Publicate și confirmate live: Chromium8648509PS2; WebRTC511140PS2/511160PS3 cu kron numai pe511160;511141PS2. Cele6 răspunsuri sunt în firele corecte. Vezi auditul upload-urilor de mai jos.
- [ ] Review final și CI upstream; nu se confundă testele trecute cu aprobarea owner-ilor.


## 2026-10-26T19:14:01.840001+02:00 — Matricea de compatibilitate din26oct

- [x] Verificate noile vârfuri și suitele native:48/50/70 PipeWire și66 WirePlumber pe fiecare pereche.
- [x] Patch-urile locale noi se aplică pe main în copii izolate; fără rebase al ramurilor utilizatorului.
- [x] Runnerul matricei: oprirea descendenților cu setsid și marcarea verificării imposibile confirmate în v4; jurnalul gol este respins. Vezi auditul de închidere de mai jos.
- [x] Probele pe lanțul final verificate independent: 36 în Chrome și 24 în harness pe ambele laptopuri; identități și rezultate brute confirmate. Vezi auditul final de mai jos pentru limite și lacunele evaluatorului.


## 2026-10-26T23:08:50.258503+02:00 — Audit final al matricei de compatibilitate

- [x] Datele brute de pe ambele laptopuri:36 probe Chrome și24 harness, toate conforme în domeniul demonstrat; suite native și identități confirmate.
- [x] F1, cazul inițial setsid: corectat în v3 și confirmat pe ambele mașini. Rămâne separat eroarea de citire R1 din reauditul de mai jos.
- [x] F2: identitatea WebRTC lipsă este respinsă în evaluatorul v2; confirmat independent.
- [x] F3, cazul inițial al altei rute: respins în v2. Rămâne separat intrarea duplicată R2 din reauditul de mai jos.
- [x] După corecțiile inițiale: martorii negativi și reevaluarea datelor existente confirmate. Nu există un motiv nou demonstrat să recompilăm CL-urile sau să reluăm toate60 de probe.

[Raport și reproducători](pipewire-5363/rezultate/audit-matrice-finale-20261026-224803/RAPORT.md). Acceptul tehnic nu autorizează publicarea.


## 2026-10-26T23:24:07.155531+02:00 — Reauditul reparațiilor matricei

- [x] Cazurile inițiale F1–F3 remediate; reevaluarea reală confirmă36 Chrome+24 harness, fără probleme.
- [x] R1: procesul viu necitibil produce76/neverificat în v4; confirmat independent pe ambele mașini și în runnere.
- [x] R2: rolurile duplicate sunt respinse în evaluatorul v3; martorul negativ și reevaluarea reală confirmate.
- [x] După R1/R2: controale izolate și reevaluarea datelor existente încheiate;0 probleme pe fiecare mașină, fără recompilări/capturi fizice noi.

[Raport și reproducători](pipewire-5363/rezultate/audit-reparatii-matrice-20261026-231853/RAPORT.md). Fără modificări ale CL-urilor și fără publicare.


## 2026-10-26T23:38:48.709692+02:00 — R1 și R2 închise

- [x] Procesul necitibil dă76/neverificat, pe ambele mașini; pașii normali și cazurile setsid păstrează verdictele corecte.
- [x] Evaluatorul respinge rolul duplicat și toate cele8 cazuri negative; datele reale dau0 probleme pe fiecare mașină.
- [x] Propagarea76 confirmată și cap-coadă în runnerele Chrome/Firefox, cu actori simulați; sursele runnerelor neschimbate.
- [x] Cele6 unelte sunt identice prin hash între mașini; reanaliza36 Chrome+24 harness este neschimbată.
- [ ] Urmărirea review-ului, aprobărilor și CI upstream; cele3 push-uri și răspunsurile sunt publicate și verificate live. R1/R2 sunt închise.

[Raport de închidere](pipewire-5363/rezultate/audit-inchidere-unelte-20261026-233342/RAPORT.md). Limitele matricei sunt păstrate; nimic publicat.


- [x] 2026-10-26T23:50:35.744235+02:00: confirmare independentă a verificărilor511141 pe f9e5f700; [dovezi](pipewire-5363/rezultate/audit-inchidere-unelte-20261026-233342/COMPLETARE-511141.md). Nicio cerință tehnică blocantă suplimentară pentru runda de publicare.


## 2026-10-27T00:02:15.202473+02:00 — Publicări Gerrit confirmate independent

- [x] Cele3 push-uri au actualizat exact cele4 CL-uri auditate, cu commiturile și dependența corecte.
- [x] Cele6 răspunsuri în firele corecte,0 fire nerezolvate și0 drafturi; kron numai pe511160.
- [ ] Aprobări Code-Review/Code-Owners și verificări CI upstream; CL-urile sunt încă NEW, nu integrate.

[Raport și răspunsuri API](pipewire-5363/rezultate/audit-upload-gerrit-20261026-235747/RAPORT.md). Audit numai în citire; nicio acțiune publică efectuată de auditor.

## Compilare H.264 confirmată și probe pornite — 30 octombrie, 02:00 EET

- Compilarea s-a terminat pe 29 octombrie la 22:29: `Build Succeeded`, 2284 de pași în 5 h 59 min. `reluare-oom/BUILD-RESULT.json` consemnează cod 0 și amprente pentru 1128 de artefacte.
- La revenirea din 30 octombrie, vechiul supraveghetor și workerul de teste nu mai rulau; lipsea `reluare-oom/compilare/receipt.json`, iar testele nu începuseră. Cauza dispariției acestor procese nu este confirmată. Nu declarăm supravegherea continuă a acelui interval ca demonstrată.
- Am verificat toate cele 1128 de artefacte și am reluat numai confirmarea incrementală, într-un serviciu utilizator independent de sesiunea terminalului. Rezultat: `ninja: no work to do`, 0 pași, cod 0, curățare confirmată. Amprenta surselor înainte/după rămâne `1e34e7e54be5f3ed0bd4c2218662301f80cf0a866c1587840b9cb0cd118ffb3d`.
- Probele automate H.264/VP8 pe MacBook au început. Primele probe H.264 mode 0 și 1 confirmă transmisie/recepție locală, culori și mișcare. Campania nu este încă declarată încheiată.
- Repetarea pe Lenovo este programată: transfer verificat al runtime-ului (5932 de fișiere), apoi probe locale și Discord, după terminarea sesiunii Discord de pe MacBook. Nu se folosesc camerele fizice. Profilul AppArmor temporar este limitat la cele două executabile de test și se scoate la încheiere; nu se schimbă permisiunile camerei.
- Unități: `discord-h264-finalizare-1030.service`, `discord-h264-lenovo-pregatire-1030.service`; stările și dovezile sunt în `h264/confirmare-30oct-0200/`, `h264/POSTBUILD.json` și `h264/lenovo-30oct/`.
- Nu sunt schimbate patch-urile publicate și nu este publicat nimic. Rămân distincte: testele locale de codec, partajarea sintetică Discord și apelul cu recepție într-un al doilea cont (neefectuat).

## Încheiere probe H.264/Discord — 30 octombrie, 02:20 EET

Compilarea este încheiată (29 oct, 22:29). Confirmarea incrementală nouă: 0 pași, cod 0. Probele de codec: MacBook 8/8 și Lenovo 8/8, inclusiv H.264 mode 0/1 cu codare, recepție locală, decodare și verificarea imaginilor.

Discord: MacBook 4/4 probe scurte; Lenovo 3/4. Încercarea Lenovo `discord-03-h264-final` rămâne nereușită: previzualizare prezentă, conexiune video connecting pe toată observația de 8 s, zero cadre codate. Fără crash. Perechea suplimentară de 40 s trece: referință VP8 343 cadre, H.264 348. Nu pretind că aceasta explică retrospectiv cauza conectării nereușite.

În aceste sesiuni Discord, contoarele RTP de pachete/bytes trimise sunt zero; demonstrația de codare nu este prezentată ca recepție într-un al doilea cont. Apelul cu al doilea cont și desktopul real în noua configurație rămân separate.

Lenovo: 5932 de fișiere runtime verificate înainte/după și la final. Profilul AppArmor temporar este descărcat, fără schimbări ale permisiunilor camerei sau pachete instalate. Serviciile de test sunt terminate, fără browsere de test rămase pe niciuna dintre mașini. Seria scurtă Lenovo rămâne corect cu exit 1.

Raport: `discord-extins-20261029-0743/h264/RAPORT-FINAL-30oct.md`; bilanț brut: `BILANT-FINAL-30oct.json`; sincronizare verificabilă: `discord-extins-20261029-0743/sincronizare-30oct-final/`. Patch-urile publicate sunt neschimbate; nimic publicat.

Sincronizare încheiată: 445 de intrări în pachetul stabil, 0 diferențe pe MacBook și Lenovo. Verificări: `discord-extins-20261029-0743/sincronizare-30oct-final/VERIFICARE-MACBOOK.json` și `VERIFICARE-LENOVO.json`.

## Investigația conectării Discord — 30 octombrie

Am identificat și corectat o lacună a protocolului: cele opt secunde începeau la previzualizare, înaintea conectării video. Noul banc observă ICE/DTLS și măsoară codarea după conectarea efectivă. Controale: 16/16. Probe noi: 8/8 headless și 4/4 cu interfață, pe MacBook și Lenovo, 1273 de cadre codate suplimentar. Componentele și toate cele 5932 de fișiere ale runtime-ului nou sunt verificate înainte/după serii.

Încercarea veche rămâne nereușită: canalul vocal era conectat, canalul partajării a rămas în starea numită DTLS_CONNECTING de aplicație aproximativ 10,55 s, până la oprirea cerută de inspector. Lipsesc statisticile ICE/DTLS pentru acea sesiune; cauza exactă a întârzierii nu este demonstrată retrospectiv. Nu declar episodul rezolvat prin repetări reușite și nu există o modificare a produsului.

Campania Discord completă rămâne deschisă: al doilea cont/receptor, desktop și fereastră prin selector real, FaceTime/UVC pe noua configurație, microfon Lenovo și noua configurație, cameră+ecran/cicluri în aceeași sesiune. Lista exactă este în discord-extins-20261029-0743/RESTANTE.md. Prezența operatorului și autentificarea celui de-al doilea cont sunt întrebate, încă neconfirmate.

Toate cele șase servicii ale noii investigații sunt terminate curat. Fără browsere de test rămase și fără profilul AppArmor temporar încărcat pe Lenovo. Raport: discord-extins-20261029-0743/h264/investigatie-conectare-30oct/RAPORT.md. Nu s-a publicat nimic și patch-urile sunt neschimbate.

## Pregătire cont receptor și selector Share — 30 octombrie, 07:17

La cererea utilizatorului, am deschis pe Lenovo o fereastră nouă a runtime-ului H.264, cu profilul privat separat discord-peer, pentru autentificarea personală într-un al doilea cont. Profilul primar discord nu a fost delogat și nu s-au copiat autentificări. Browser PID la pornire: 54352; unitate: discord-peer-login-1030.service. Nicio cameră, microfon sau captură de desktop nu a fost pornită de această pregătire.

Pe Lenovo rămâne intenționat încărcat profilul AppArmor temporar discord-peer-login-1030 cât fereastra de autentificare este deschisă; se descarcă la închiderea serviciului. Nu este profilul discord-h264-1030 al testelor încheiate anterior.

Portalul MacBook anunță AvailableSourceTypes=7, inclusiv WINDOW. Urmează fotografierea selectorului Chrome și a dialogului GNOME, dacă apare, și verificarea tipurilor cerute efectiv de browser. Nu este încă demonstrat un defect al selectorului. Pași/dovezi: discord-extins-20261029-0743/pregatire-apel-real-30oct/.

## Pauză cerută pentru deplasare — 30 octombrie

Utilizatorul pleacă la muncă, MacBook-ul rămâne pornit și internetul va lipsi circa 15 minute. **Reluarea se face numai după mesajul lui că a ajuns**, nu automat la revenirea internetului. Probele camerei, Mic Test și sunetul filei rămân pregătite, neexecutate în această pauză. Lenovo a fost oprit de utilizator; nu se accesează. Browserul Google Chrome obișnuit rămâne neatins. Stare: discord-extins-20261029-0743/STARE-LA-PLECARE-30oct.json.

Probele de dimineață confirmă captură reală de monitor, captură de filă cu video H.264 și pistă audio (liniște în probe) și captură reală de fereastră Wayland la 812x482, fără redimensionare observată în timpul măsurării. Nu sunt apeluri primite într-un al doilea cont. Încercările neconforme de automatizare/autentificare sunt păstrate.


## Continuare Discord la muncă — 30 octombrie, camera / Mic Test / filă

Utilizatorul a confirmat revenirea la muncă și a cerut reluarea. Am testat numai MacBook; Lenovo este oprit și nu a fost accesat.

- Camera FaceTime pe runtime-ul H.264 nou: 2/2, cu 350 și 335 de cadre suplimentare în previzualizarea Discord și identitatea componentei confirmată.
- Mic Test: 2/2 rulări × 2 cicluri, cu recepție/decodare locală, energie și progres de eșantioane. Nu este apel la alt cont.
- Filă nativă animată + ton: 2/2 probe verificate direct din fluxul original, trei culori, progres H.264 și tăcere după oprirea tonului. Două încercări anterioare care citeau numai pixelii elementului DOM Discord rămân neconforme; în acea citire se vede negru, în timp ce fluxul original observat separat conține culorile corecte. Nu declarăm un defect nou al produsului și nu rescriem datele vechi.
- O sesiune combinată a trecut zece faze: FaceTime + filă, oprire/repornire cameră independentă, trei porniri/opriri ale partajării în aceeași pagină și viewport 1216×720 → 800×600 → 1216×720. Nu este echivalentă cu redimensionarea unei ferestre Wayland prin portal.
- 9 aserțiuni ale observatorului, 12 controale ale evaluatorului filei și 11 controale ale evaluatorului combinat sunt conforme. Toate cele 1128 de artefacte runtime și cele patru bănci folosite după reluare au amprentele așteptate.
- Nivelul intrării audio s-a schimbat de la 0,65 la 0,47 pe parcursul primei campanii; cauza exactă nu este izolată. L-am restaurat la 0,65. Prima campanie păstrează exit 1, trei probe/servicii ulterioare exit 0. La final, camera liberă, fără browsere de test rămase; niveluri audio, dispozitive implicite și permisiuni cameră verificate identice cu începutul.
- Capturile cu operatorul de dimineață sunt clasificate după `displaySurface`, nu numele directorului: monitor real, o filă aleasă într-o probă numită window, o încercare de autentificare neconformă, apoi o fereastră reală 812×482. Titlul exact al ferestrei nu este identificat independent, iar redimensionarea ei nu este demonstrată.

Raport curent: `discord-extins-20261029-0743/continuare-macbook-30oct-0903/RAPORT.md`; toate cele nouă rulări sunt în `BILANT.json` (7 validate și 2 neconforme la criteriul inițial de imagine). `RESTANTE.md` și `BANCURI.md` sunt actualizate. Datele noi sunt numai pe MacBook; sincronizarea așteaptă Lenovo. Rămân apelul/recepția cu al doilea cont, repetarea echivalentă pe Lenovo, redimensionarea ferestrei reale și combinația cameră + monitor/fereastră prin portal. Nu se publică nimic; patch-urile sunt neschimbate.


## Discord — diferența previzualizării lămurită, 30 octombrie, 10:10

Am continuat independent pe MacBook cu două probe țintite, headless și cu fereastră. Fără un element video suplimentar și fără play() manual pe previzualizare: starea naturală este document hidden + video paused + currentTime 0 + pixeli negri. Activarea filei Discord schimbă starea la visible/paused=false, timpul media avansează și apar toate cele trei culori. Ambele protocoale au terminat curat, cu componenta corectă și fără procese rămase. Aceasta explică de ce măsurarea DOM de fundal nu valida imaginea; încercările istorice nu sunt rescrise drept trecute.

Nu mai cer o repetare pentru această diferență. Pentru măsurarea previzualizării, verificăm vizibilitate, paused, timp media și pixeli; observarea fluxului original este o probă distinctă.

Toate cele 1128 de artefacte și banca diagnosticului au fost verificate înainte/după. Intrarea audio a rămas 0,65. Ieșirea este 0,06 la final; nu a fost măsurată la începutul acestei probe, deci nu afirm că este neschimbată și nu o readuc la o valoare istorică. Nu au fost instalate pachete sau schimbate servicii/configurații de sistem.

Raport: discord-extins-20261029-0743/diagnostic-previzualizare-30oct/RAPORT.md. RESTANTE.md și BANCURI.md sunt actualizate; copiile de la 09:34 sunt arhivate pentru verificarea manifestului istoric de 397 de intrări. Lenovo nu a fost accesat; sincronizarea așteaptă revenirea utilizatorului după 17:30. Rămân repetările Lenovo, receptorul cu al doilea cont, redimensionarea ferestrei reale și cameră+monitor/fereastră cu cicluri prin portal. Nicio modificare sau publicare de cod.


## Actualizare upstream live — 30 octombrie 2026, 10:19

Verificare independentă numai prin citire, cu autentificarea existentă pentru Gerrit și GitLab; Bugzilla REST și issue Chromium randat într-un profil temporar separat. Nicio postare, modificare de patchset sau pornire CQ.

- Chromium 8648509: NEW, PS2 a7a01bdfee. Guidou a aprobat pe 28 octombrie, alături de ilnik; Code-Review, Review-Enforcement și Code-Owners sunt îndeplinite. Nu mai lipsește al doilea reviewer. Urmează CQ; nu apare o rulare activă pentru PS2 în mesajele citite.
- WebRTC 511140 și 511141: rămân MERGED, 90148194b9 și a28232fd46, ambele din 28 octombrie.
- WebRTC 511160: NEW, PS4 8af5a513, mergeable, zero fire nerezolvate. Pe 29 octombrie au aprobat jleconte, ilnik și Jan. Code-Owners încă UNSATISFIED: endpoint-ul oficial per fișier arată cinci fișiere din portal/screencast PENDING și îl indică pe kron ca proprietar. El are doar votul retras de pe PS3, nu un vot actual PS4. Aprobarea lui poate acoperi fișierele restante; apoi urmează CQ.
- Issue Chromium 40252886: fără comentarii după #15 al nostru. Mozilla 2085509: UNCONFIRMED, fără modificări după 24 octombrie.
- PipeWire !3078: merged în 1.6, pipeline success. Noutate: PipeWire 1.6.11 a fost publicat pe 29 octombrie și conține commitul 01a9c6ee al MR-ului, verificat explicit prin referințele tag-urilor. Nu extind această concluzie la backporturile GST separate.

Nu există cereri noi de modificare a codului. Detaliile tuturor builderelor LUCI nu au fost auditate; endpoint-urile generale /checks au dat 404 și nu sunt tratate ca eșecuri de test. Nu am accesat Lenovo, pornit camera sau compilat. Profilul temporar al paginii Chromium este șters după ieșirea normală a browserului; browserul obișnuit rămâne neatins.

Raport și răspunsuri brute: `stare-upstream-20261030-1019/RAPORT.md`, `STARE.json`, `raw/`; reconfirmare finală a celor două CL-uri deschise și a fișierelor fără owner în `FINAL-VERIFY.json`. Datele sunt pe MacBook; sincronizarea cu Lenovo rămâne pentru când acesta este disponibil.


## A doua verificare upstream — 30 octombrie 2026, 11:03–11:14

Aprobările, patchset-urile și stările primei treceri se confirmă. Recalculare independentă: 22 de comentarii, 12 fire, zero fire nerezolvate și zero comentarii noi. Chromium rămâne pregătit pentru CQ; 511160 rămâne pe PS4, cu cinci fișiere portal/screencast fără aprobarea de owner, pe care le acoperă kron.

Completare importantă la omisiunea de CI din prima trecere: Buildbucket găsește un tryjob linux_rel reușit pentru 511160 PS4, #98497 / 8666622445725167185, din 29 octombrie. Am citit și ResultDB: 30 de ID-uri distincte PipeWireBufferChecksTest în modules_unittests, toate PASS/expected=true, și 4 PipeWireStreamTest în shared_screencast_stream_test, toate PASS/expected=true. Nu sunt SKIP sau FAIL în cele 34 de rezultate selectate și nu există pagini restante. Aceasta confirmă și în CI înregistrarea testelor mutate cerută de Jan; un tryjob Linux nu înlocuiește CQ complet.

Pentru 511140 PS2 sunt 45 de builduri SUCCESS, pentru 511141 PS2 sunt 44 SUCCESS. Aceste numere sunt builduri, nu teste unitare. Nu au fost reauditate toate cazurile și retry-urile din cele 89 de builduri. Căutarea publică nu găsește builduri pentru Chromium PS2. Nu s-a declanșat nicio rulare: RPC-urile folosite sunt exclusiv SearchBuilds, GetBuild și QueryTestResults.

!3078 în 1.6.11: reconfirmat prin referințele commitului, prin prezența commitului exact între cele 39 din comparația 1.6.10..1.6.11 și direct în sursa tagurilor (max_width/max_height în vechiul cod, step_width/step_height în 1.6.11). Mozilla și issue-ul Chromium rămân fără comentarii noi. Fără compilare, cameră, acces Lenovo sau publicare. Profilul public temporar al browserului de citire este șters.

Raport complet: `reaudit-upstream-20261030-1103/RAPORT.md`; dovezi: FETCH.json, COMPARATIE-GERRIT.json, BILANT-CI.json și raw/. Raportul și manifestul primei treceri au rămas nemodificate. Jurnalele și dovezile noi sunt pe MacBook; sincronizarea cu Lenovo rămâne până la disponibilitatea acestuia.


## Bilanț Discord/share, plan Lenovo și corectura CQ — 30 octombrie, 11:43

Rapoartele detaliate cerute de Viorel sunt în `bilant-discord-si-upstream-20261030-1143/`: RAPORT-DISCORD.md, PLAN-LENOVO.md, CQ-SI-PIPEWIRE.md și punctul de intrare RAPORT.md. INDEX-DOVEZI.json inventariază 77 de dosare de rulare, inclusiv încercările respinse, cu căi absolute și amprente; nu este un total de PASS. Au fost reevaluate nouă rezultate pe date salvate (cele șapte valide noi plus două Mic Test vechi), fără probe media sau acces Lenovo.

Bilanțul separă camera fizică de canvas, codecul local de recepția Discord, fila nativă de monitor/fereastră prin portal și redimensionarea viewport-ului de redimensionarea unei ferestre. Explicația pixelilor negri rămâne confirmată: previzualizarea de fundal era pusă pe pauză; în prim-plan rulează. Sunt păstrate explicit vechile crash-uri codec_settings, încercarea Lenovo connecting, cele două criterii DOM neîndeplinite și încercările de autentificare/profil respinse.

Pregătire rămasă înaintea Lenovo: parametrizarea căii runtime și a etichetei UVC în copiile bancului; pe Mac verificările sunt specifice căii H264Discord și FaceTime. Duratele fazelor se stabilesc înainte de probe după controlul sursei UVC (anterior circa 7,7 fps în YUYV 640x480). Copiile de control demonstrează necesitatea configurației, fără modificarea implementărilor auditate. Planul după 17:30: sincronizare verificată fără profiluri private, UVC/Mic Test/filă/scenariu combinat pe Lenovo; monitor/fereastră cu redimensionare și cameră prin portal pe MacBook; apoi apel/partajare primite în contul B și închidere/restaurare. Nu se presupune o recompilare de browser dacă runtime-ul existent este intact.

Corectură CQ confirmată independent: permisunea de a seta +2 în Gerrit nu garantează acceptarea inițiatorului de către LUCI. Încercarea autorului la 11:35 a fost refuzată ca necommitter. Viorel a precizat că el a postat cererea către recenzenți; nu repet mesajul și nu public nimic. La recitirea finală am găsit CQ+2 dat de ilnik la 11:47:36 EET și pornirea confirmată de LUCI la 11:47:48. La 12:09 erau 49 de builduri, 44 SUCCESS și 5 STARTED; încă nu declar integrarea.

Chromium main a8bcd4467 fixează WebRTC 3178a2873; ascendența confirmă 511140 și 511141, cu obiecte deja existente, fără fetch/rebase. 511160 rămâne PS4 cu cinci fișiere fără aprobare de owner. !3078 este în PipeWire 1.6.11; convertorul GST din 1.6.11 este byte-identic cu 1.6.10 și nu are helperul de preferință. Niciun MR GST spre 1.6 nu este deschis al contului; !2951 rămâne la mentenanți. Nu am testat Discord pe tagul 1.6.11 în această trecere și nu am schimbat surse/configurații sau pornit compilări.

Toate materialele noi sunt pe MacBook; copierea pe Lenovo așteaptă disponibilitatea lui după 17:30. Ultima instrucțiune explicită a utilizatorului: nu se publică nimic, cererea de CQ a fost deja postată de el.


## Continuare audit — Chromium integrat și evaluator Mic Test, 30 octombrie, 13:11–13:20 EET

Verificare live numai prin citire: Chromium 8648509 este MERGED în main la 12:32:08 EET, ca 8936c3eeec7eda100b3730f3184f8d4cf96f19cb, PS3 creat de rebase-ul automat CQ. Aceleași modificări în toate cele șase fișiere ca PS2 auditat; autorul este păstrat. CQ: 49/49 builduri SUCCESS. Rezultatele selectate linux-rel în ResultDB: 15 teste V4L2 distincte, 235 de înregistrări PASS/expected, fără pagini restante; nu sunt 235 de teste diferite și nu s-a auditat fiecare caz din toate buildurile. 511160 rămâne NEW PS4, cu cinci fișiere în așteptarea aprobării de owner; există mesajul lui Viorel către kron din 12:06. Nu se repetă mesajul. Recitire finală Gerrit 13:17. Mozilla fără schimbări; !3078 este în 1.6.11, MR GST nedeschis, !2951 rămâne la mentenanți.

20 de controale izolate ale celor patru evaluatoare: 18 conforme, două lacune demonstrate în verifica-mic.py: acceptă prima fază duplicată în locul ciclului al doilea și acceptă lipsa afterStop/pcs prin all([]). Reproducerile CLI ale uneltei nemodificate ies cu 0 în ambele cazuri; controlul inspector 23 este respins. Patru rulări reale Mic Test, opt cicluri: faze distincte [1,2], timpi ordonați, afterStop prezent, conexiuni consemnate closed. Nu sunt invalidate de aceste două lacune. Cele 77 de runner.json au aceleași amprente. Același evaluator este în 25 de copii locale, 16 de banc/evaluare și 9 arhivate; înaintea refolosirii se corectează/versionează intrarea curentă și consumatorii activi, păstrând arhivele. Auditul nu aplică reparații.

Raport și reproducători: /home/vik/scripts/pipewire-5363/rezultate/continuare-audit-20261030-131159/RAPORT.md; CONTROALE-REZULTAT.json, REPRODUCERE-CLI.json, MIC-DATE-REALE.json, RESULTDB-V4L2.json, COMPARATIE-PS2-LANDING.json. Nu am pornit probe media sau compilări, nu am modificat patch-uri/configurații și nu am publicat nimic. Lenovo nu a fost accesat; probele și sincronizarea continuă când este disponibil după 17:30. Planul anterior se completează cu închiderea celor două lacune Mic Test înaintea refolosirii evaluatorului.


## Audit independent al noutăților — 30 octombrie, 17:38 EET

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-noutati-20261030-172718/RAPORT.md. Verificări proprii GET și SSH numai prin citire. WP 0.5.19 publicat, !934 în tag și în ramurile 0.5/master, toate la 4ab992fa. !895 a avansat după raportul de la 17:18: citire la 17:33, head fixat 099c62423b55 peste 4ab992fa; opt fișiere diferă de head-ul 7f6bde209e, inclusiv alegerea stream-ului implicit. Pentru test se fixează head-ul efectiv, fără a confunda integrarea planificată săptămâna viitoare cu un termen tehnic după care reviziile nu mai pot fi testate.

Clarificare logind: monitorul citește starea UID și seat-urile active, nu sesiunea SSH individuală. Lenovo are UID active, un seat activ, sesiune X11 pe seat0; apeluri libsystemd și loginctl consemnate. SSH-only fără seat activ este alt caz, dedus din cod, nu testat prin închiderea sesiunii grafice. vivid/vimc nu sunt încărcate; pe sysfs apar doar cele două noduri EasyCamera. Nu am încărcat module sau schimbat servicii/configurații. Bancul existent poate da start=0 și pentru un eșec de activare așteptat; rezultatul nu trebuie confundat cu o captură reușită.

Matrice recomandată !895: WP 0.5.19 versus candidat pe același PipeWire, UVC raw/MJPEG, vivid intervale, libcamera/vimc separat dacă se pregătește, sursă implicită/explicită, doi consumatori cu date efective, cicluri și logind separat. Sunt recomandări, nu teste deja efectuate. Cele două lacune Mic Test de la 13:20 sunt încă în cele două copii curente MacBook (hash fcab3051...), datele reale rămân susținute. Restanțele Discord și sincronizarea nu sunt închise de acest audit. P3/P4 rămân în evaluare arhitecturală; nu sunt promovate automat upstream. Nu am reauditat pachetul S3 în această trecere.

Chromium M159 confirmat la commitul integrat; beta 11 nov și stable 8 dec sunt calendar planificat. 511160 rămâne NEW, owner pending, fără mesaj nou de la kron. Nu am publicat nimic și nu am pornit capturi/compilări. Documentele sunt pe MacBook; sincronizarea nu a fost efectuată în această trecere.


## Audit al planului backport / !3066 / WP !895 — 30 octombrie, 18:11 EET

Raport independent: /home/vik/scripts/pipewire-5363/rezultate/audit-plan-backport-3066-20261030-174458/RAPORT.md și PLAN-COMPLETAT.md. 22 colectări GET, toate paginile complete; 35 de note !3066 și discuțiile lor, 23 umane, toate corpurile prezente în documentul autorului. Head Wim 0099fdb2 și master 5009ec694 au baza comună 0bfcada0a, apoi șase versus opt commituri distincte; nu sunt aceeași bază cu un singur fix. WP !895 la citirea 17:46: 2a894621ad38, țintă mobilă de fixat înaintea probei.

GST 4b06d7a86 peste 55a35bf6 se aplică pe 1.6.11 în toate cele trei fișiere. Cei patru candidați 765e628cb, 7a8e49384, 682932a6f, 6734d69c8 au defectele/condițiile în stabil și se aplică; nu au fost compilați sau testați hardware de mine pe stabil. Recomandări: nu gruparea tuturor fixurilor independente într-un singur MR, teste dedicate pe fiecare și combinație. Alți candidați verificați în cod: 6c25924b4 (NULL unref primul cadru keepalive/resend), 718675fc4 (unități PTS), 31b556d6b (latență negativă unsigned); ultimul necesită 718675fc4 și trece numai după el, pe copie izolată. Niciun backport nou nu e declarat gata de publicare din aplicare curată.

48 de probe SPA izolate, pe headere exportate din 1.6.11 și master5009; predicțiile normale trec, două controale cu așteptări deliberat greșite ies cu 1. Pool 4 în [1,8] este valoare legală preferată; min client 8 dă 8, min9 respinge. Pierderea pasului Step∩Range acceptă 641x480 respins inițial. Același loc în cod nu înseamnă același defect sau un singur fix. WebRTC nu poate fi exclus de la durata de viață a bufferului: citește între dequeue/queue și are ramură raw callback, nu copiere universală; nicio corupere WebRTC nouă reprodusă aici. Ramura actuală Wim aplică DELAYED atât reliable, cât și refcounted; vechile rezultate pool4 necesită repetare. Plan: WP singur, Wim fast/on, apoi combinație, clienți vechi/noi și ASan/renegociere/deconectare.

Sursa reală S3 citită de pe Lenovo: /home/vik/tee-refcount-24oct/unelte/tine.c. hold-sec implicit3, check-ms500; pentru istoricul8s sunt necesare comenzile exacte. Logurile istorice S3 nu au fost renumărate aici. Informațiile istorice pot fi furnizate acum, clar etichetate; concluziile despre politica actuală cer probe noi. Nu am scris sau postat un răspuns public. P3/P4 rămân în evaluare, cu clienți vechi/noi și graf mixt audio/video; NO_RATE nu declară singur o politică de lock-rate.

Corectură proprie importantă: prima mea verificare git apply --check era invalidă deoarece directorul de probă se afla sub alt repo Git și patch-urile erau ignorate (Skipped patch, exit0). Ieșirile inițiale sunt arhivate ca invalide. Am prins eroarea cu dependența 31b556d6b și am refăcut toate verificările cu discovery izolat și verbose. Probe de control în CONTROL-DISCOVERY-GIT.json. Aceasta nu este o constatare despre testele autorului. HEAD al clonei auditate rămâne 04d6a2bca, origin/master5009; am folosit hashuri explicite. Nu am modificat ramuri, commituri sau implementări auditate, pornit capturi ori schimbat configurații. Căutarea mea largă rg pe Lenovo a fost oprită după PID-ul propriu, apoi sursa a fost citită exact. Jurnale locale pe MacBook, sincronizarea rămâne separată; !2951 neschimbat.


## A doua trecere — arhitectura bufferelor, 30 octombrie, 18:24

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-arhitectura-buffere-20261030-182407/RAPORT.md; ARHITECTURA.md și RECOMANDARI.md conțin direcția tehnică și verdictul pe fiecare schimbare. !3066 și cercetarea MetaBusy sunt legate prin aceleași buffere, dar proprietatea conținutului, viața GstBuffer/GstMemory/FD, selecția, trezirea și finalizarea GPU sunt obligații distincte. MetaBusy rămâne prototip de cercetare, nu patch gata de trimis; P3/P4 nu sunt promovate prin acest raport.

Recalculare proprie a 12 probe OFF/ON arhivate, 540 de intrări cu amprente neschimbate: șase OFF cu stagnarea urmărită, șase ON fără ea. Patru mostre = trei împrumuturi și o copie. Nu sunt probe noi pe master/cameră/GPU și nu este benchmark. Auditul precedent: 477 de fișiere, zero nepotriviri. Citire GET upstream la 18:29: 23 de note umane !3066, fără note noi; Wim0099 neschimbat, master4cfc avansat numai în pw-dot. Datele și sursele sunt fixate în raw/ și FETCH.json.

Completări ale recomandării: buget pe sloturi fizice distincte plus rezervă de progres; cotele per consumator nu sunt suficiente singure. DELAYED ridică minimul alocării, nu adaugă automat un buffer. Returul fără cadru nou trebuie testat pe toate căile, inclusiv reuse; existența unui if nu dovedește un deadlock nou. Generațiile pool-ului previn confundarea retururilor vechi cu sloturi noi. CPU refs și fences GPU nu sunt echivalente; SPA_META_SyncTimeline este contract existent de investigat, nu dovada integrării lui complete. Calea rapidă trebuie să fie limitată și fără alocări/așteptări blocante în RT; copierea este selectivă și numai din sursă coerentă. Politica pentru video comprimat cu dependențe se păstrează la straturile care cunosc formatul, fără parser de codec introdus în tee.

Backportul GST și candidații mici de stabil rămân lucrări independente cu teste dedicate. Mai întâi WP singur și Wim fast/refcounted pe revizii fixate, apoi combinația; verificarea payloadului și a recuperării după retur are prioritate față de numărarea simplă a cadrelor. Nu am modificat implementări, ramuri, configurații, pornit teste media/compilări, accesat Lenovo sau publicat. Runda este pe MacBook; sincronizarea pe Lenovo nu este declarată efectuată. Recomandările de arhitectură sunt ale auditorului, nu un acord upstream.


## Auditul completărilor — backporturi, S3 și !3066, 30 octombrie seara

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-completari-3066-20261030-185811/RAPORT.md. Citiri proprii GET și arhiva istorică Lenovo prin SSH, fără teste media/compilări/configurații/publicări. Nu am intervenit în campania Lenovo. Am copiat 323 de fișiere ale probei 1.6.9 din septembrie (671.991 octeți), amprente verificate. Recalculare 240 de rânduri: pe fiecare mașină 60 cazuri B cu gardă, daemon viu și EOS; total B 120. Martor A: 24 procese neviu pe fiecare. GDB confirmă pe ambele A în spa_v4l2_use_buffers, C în mmap_read, B exited normally. Nu este test nou al commitului final pe 1.6.11 sau audit complet de proveniență binară a campaniei septembrie. Afirmația „orice client” e prea largă: JURNAL §19.4 consemnase min-buffers=8 ca excepție. 120/120 per mașină din verificator include A și B, nu 120 capturi reparate pe acea mașină.

S3: 15 probe selectate, 30 intrări neschimbate, 239 verificări de conținut recalculate, identități consemnate maps/corelate cu inode/dev și ieșiri verificate. Opțiunile reale există în start: implicitul 3 s din sursă nu descrie acele comenzi. Lenovo: baza 13/17; Wim client fără schimbare 13/17 (3 repetări); Simon fără schimbare 16/17 (2), cu schimbare 0/17 (3). MacBook există și probe de 4 s/9 verificări, deci nu generalizăm 8 s sau raportul 13/17 la toate cazurile. Sunt observații istorice, fără validarea coerenței inițiale sau a headurilor actuale.

Precedente citite live: !3080 are 27 commituri/10 autori, inclusiv Wim; !2721 are două commituri. Nu impun un MR pentru fiecare bug: păstrăm commituri logice și teste per fix, cu MR-uri coerente pe componentă. Perechea V4L2 poate merge împreună; testul parțial poate ajunge la al doilea defect cunoscut. Trei MR-uri (GST, V4L2, pipewiresrc) sunt o organizare rezonabilă; latența poate merge separat dacă întârzie. Nu era o restricție împotriva backporturilor commiturilor lui Wim.

!3066 head f96b45e6 confirmat. Comparația proprie față de 0d994fe9 este identică cu copia autorului și schimbă alocarea bitmask-urilor; S1/S2 trebuie repetate, nu declarate actuale sau închise din diff. Separăm pauza prin epuizare, stagnarea după retur, suprascrierea unui împrumut protejat și nelivrarea unui cadru nou. Arhitectura GPU/bugete este mai largă decât comentariul curent, fără cerința unui protocol nou ca blocaj la backport; renegocierea/retururile rămân direct relevante. Generația poate fi garantată prin lifetime/drain existent, iar finalizarea GPU prin ordonare/fences fără a ține CPU blocat în RT. Planul poate continua cu WP !895, apoi comparațiile fixate, clienți cu/fără schimbarea de retur și backporturi pe 1.6.11. Jurnale locale actualizate; noul raport nu a fost copiat pe Lenovo.


## Audit independent al campaniei de seară — 31 octombrie 2026

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-seara-30oct-20261031-035336/RAPORT.md. Manifestele pachetelor: 800 + 514 + 960 = 2.274 intrări, zero nepotriviri. Recalculări proprii: 68 fișiere mostre WP, 8.087 cadre, 12 perechi cu hash-uri comune/min=1; opt grafuri F1 confirmă link pe 0.5.19 și absența lui pe !895. Codul fixat wp-stream.c confirmă eroarea activării la EnumFormat absent; regresia este susținută și prioritară pentru raportare de către Viorel. Identitățile runtime ale daemonilor WP nu sunt capturate complet în pasul 1; clienții au bibliotecile consemnate. Abaterea FPS c1 nu are cauză demonstrată.

Constatare majoră de raportare P3: afirmația „clientul vechi nu mai pornește deloc” este falsă. Toate cele nouă cazuri cu idle→error revin ulterior error→running și au 6–7 callback-uri process; P3/P34 au nouă și nu trec prin error. Am verificat 18 probe, inclusiv martorul cu WP anterior. Clientul este audio sintetic cu biblioteca 1.0.5 (identitate și versiune confirmate), nu o cameră/browser. Indicatorul grep eroare_nod păstrează prima eroare, nu starea terminală. Poarta poate respinge legitim orice eroare, dar aceasta nu înseamnă nepornire permanentă. Cronologia completă: P3-CRONOLOGIE.json. P4: 12 probe și loguri confirmă două vs o configurare, 0,686–0,691 vs 0,033–0,039 s. Proba audio+video active simultan în același graf NU a fost făcută; P3/P4 rămân în evaluare arhitecturală.

44 probe tee recalculate și identități consemnate verificate: client1.6.2 16/17 schimbări; client1.6.11/master 0/17. Pool4/K1 și pool8/K5 nu au niciun cadru la ambii clienți în cele ~8,5 s de după eliberare; nu declar „definitiv în orice condiții” sau o regulă universală K+3. Simon trace: după încălzire ID0–3, martorii0–7. S1 nu a schimbat pool-ul efectiv, deci rămâne neexercitat. Corectură de etichetă: 33 refcounted, 8 fast, 3 implicit, ZERO reliable explicit. Numerele pool4→4 și cerere2→3 sunt măsurate în refcounted; reliable este deocamdată concluzie din cod.

GST repetat independent pe MacBook, fără recompilare: candidat19/19, martor5/19 (14 eșecuri așteptate). V4L2 pe1.6.11: datele susțin perechea de fixuri în domeniul testat, nu revendic un nou GDB pe fiecare cădere. G1 măsoară caps_fixate, nu o captură Snapshot. 6734d69c8 nu mai are blocarea activării, dar Props încă are controlul scalar fals; poate fi amânat fără a spune că defectul a dispărut complet. unref(NULL) repetat local:0 fără diagnostic. 765e628cb și lanțul de latență rămân funcțional neconcludente/nevalidate.

Defecte de banc demonstrate izolat, fără reparații aplicate: cadre.py salvează eroare Gst dar iese0; ruleaza2.py salvează daemon23/socket absent dar iese0; toate-pas1.sh iese0 cu opt pași23; fragmentul final continuare2.sh dă0 deși after a eșuat și rc_total=2. system-snapshot.py ignoră PermissionError pentru un proces propriu viu și poate da lista goală. Reproduceri în CONTROALE*.json și controale-izolate.py. În datele reale pas2 daemoni/client ies conform; after P3/P4 este consemnat reușit, deci nu invalidez automat rezultatele. Pas1 nu permite certificarea retrospectivă a tuturor codurilor individuale nesalvate. Reparațiile se versionează în bancul activ, fără rescrierea manifestelor istorice; aceleași tipare trebuie verificate în învelișurile înrudite.

Lenovo verificat numai prin citire la04:07: modulele temporare absente, camera liberă, servicii active, portal fără drop-in/mediu temporar, volum0,40. Erorile reale de permisiune /proc rezolvate cu sudo readlink sunt systemd/systemd-executor/sshd, nu procese de test; scanarea finală nu a avut intrări neverificate. Nu am modificat formatul camerei sau pornit capturi/daemoni. Nu am găsit SCHIMBARI-SISTEM.txt în cele două rădăcini încercate; am verificat snapshoturile și starea live. API actual: WP8952a8946, Simonf96b, master4cfc, stabil4287, Wim0099. Jurnale locale actualizate; auditul nou nu este copiat pe Lenovo. Nimic publicat și nicio implementare/ramură/configurație modificată.

Corecturi ale propriilor unelte: două mock-uri inițiale incomplete (set_value și STDOUT) și o cale greșită client.txt în loc de client.json; încercările/versionările sunt păstrate, iar rulările finale au trecut aserțiunile independente. Aceste erori sunt ale auditului, nu ale produselor auditate.


## Audit independent — corecturile bancului și P4 mixt, 31 octombrie 2026

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-p4-mixt-20261031-045923/RAPORT.md. Recalculare independentă a 77 probe mixte (pilot exclus), zero nepotriviri în agregatele verificate; M3 vivid 7/12 cu P4 vs 1/12 fără, Fisher post-hoc 0,0271907, fără concluzie cauzală. Beneficiul M1 se confirmă (2→1 configurări); M2 o configurare și la martor; M4 forțare/restaurare, noua pauză ulterioară rămâne netestată. Numărul handoff-urilor nu dovedește unicitatea sau continuitatea imaginilor: regimul rapid include și reluare 0,108 s față de 0,044 s în exemplul comparat. P4 rămâne în evaluare arhitecturală.

Cele 10 controale furnizate trec în copia izolată. Controale proprii suplimentare: ruleaza2.py acceptă exit23 după TERM cerut și escaladare KILL, fiindcă verifică stopped_by_us fără rezultatul opririi; system-snapshot.py poate ignora PID viu când Path.exists ascunde PermissionError (Python3.14 pe ambele). Sunt lacune de banc, fără incident astfel demonstrat în datele reale: cei doi daemoni ies0 în toate cele44 probe pas2. Controlul wrapperelor istorice este acum salvat complet în noul audit; vechiul audit rămâne neschimbat.

Audio: sursa și dezasamblarea binarului confirmă contor după dequeue reușit/queue, nu toate callbackurile; zerouri până la maxsize, sink nul, fără validare PCM la receptor. Restrâns „audio neafectat în orice scenariu” la indicii efectiv măsurați. Raportul contorului0,21–0,36 nu dovedește singur redare la un sfert de viteză. Ferestrele audio force-set încă folosesc timpul shell; alinierea mono/local este prin evenimente asincrone. Limita≤0,9s nu e demonstrată global.

Verificarea OOM a autorului începea04:40, față de before04:35:12; jurnalul kernel Lenovo citit independent04:34–04:55 (292 linii), zero OOM, deci concluzia pentru campania concretă se confirmă și pe intervalul omis, dar unealta trebuie corectată. Lenovo: module temporare absente, procese test absente/fără intrări necitibile, camera liberă, servicii active, portal fără mediu/drop-in temporar, volum0,40. SCHIMBARI-SISTEM.txt confirmat în /home/vik/webrtc-511160-ps2/, inclusiv intrarea04:55. Nu am deschis camera sau schimbat formatul.

P3:66 loguri istorice recitite, cele9 cazuri actuale error→running se recuperează. Efect favorabil P3 susținut în clientul audio sintetic; „primul callback” este în realitate primul eșantion periodic cu contor pozitiv, nu timestampul exact al callbackului. Manifestele16+1173 și istorice800+514+960 (originalele corect păstrate), plus corecturi4+2+10: fără nepotriviri. Proveniența runtime a noii campanii mixte rămâne mai slabă decât a bancului precedent: funcția provenienta_procese nu este apelată, fără maps/amprente pe daemon/scheduler/client per rulare.

Recomandare: corectarea cazurilor de banc, apoi comparație U/P4 cu ordine prestabilită/randomizată, identități runtime și metadate per cadru, plus semnal PCM determinist verificat la receptor. Nu cer repetarea tuturor77 doar pentru cazuri neobservate în ele. P3/P4 rămân locale; backporturile validate pot avansa independent; regresia WP!895 rămâne separată și prioritară pentru informarea de către Viorel. Nicio implementare/ramură/configurație modificată, nicio captură/compilare nouă și nimic publicat.


## Audit independent — proba P4 țintită și eroarea date, 31 octombrie 2026

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-p4-tintit-20261031-082722/RAPORT.md. Cele37 controale ale autorului trec în copia izolată; F1 din runnerul ruleaza2, F2 scanare și F6 fereastra OOM sunt închise în domeniul controlat. Garda campaniei acceptă acum numai etichete TERM, dar nu poate colecta exitcode-ul daemonului; 168TERM nu demonstrează168exit0. Limita este recunoscută de autor, fără incident real nou demonstrat.

Reanaliză proprie84 probe:78vivid+6UVC, plan complet fără duplicate,4732 înregistrări maps conforme, schedulerU a81646f0 șiP4 7687660c consemnate și comparate cu binarele Lenovo. SursaU neschimbată față de4cfc47112; P4 are cele5linii cunoscute. M3:11/27 vs11/27 pauze499,408–500,001ms, după excluderea primelor11 cu căutarea suprapusă9/24U vs8/22P4. Testul24/24vs24/24 începe la+0,5s și omite cea mai mare parte a pauzei; p=1 nu dovedește echivalență. Corect: asocierea veche nu s-a reprodus și fenomenul există fărăP4; nu cauză exclusă universal/întâmplare demonstrată.

Defect nou în banc:pcm-receptor.c:57 convertește float în uint32 înaintea verificării domeniului. Control propriu cu float-cast-overflow/UBSan:0,25/NaN/Inf/1000 declanșează eroare, martorii0,5/0,75 trec. Nu am dovada schimbării datelor salvate; PCM brut lipsește pentru replay. M1/M3 receptorul consemnează continuitate în video, K1 salt4800 șiK2 27648zerouri confirmate; M2 stricat șiU, contorul decodat după reeșantionare nu numără exact mostrele originale pierdute. UVC/M1U are48274,29/s, +0,5714% peste±0,5%prescris, compatibil cu numărarea bufferelor întregi la margineaW.

Eroarea uutilsdate0.10.0 reprodusă independent pe Lenovo cu ore fixe șiGNUgnudate9.7:fracțiuni mici greșite la%6N/%3N; timpul formatat poate reveni înapoi. V2mixt rerulat izolat:77 rezultate identice, M2UVC0,23 în toate4. 17/186 reprezintă abateri detectate față de intervalele presupuse, nu o numărătoare exhaustivă demonstrată a tuturor coruperilor istorice. Parserul și filtrul original de browser acceptă în control o observație din afara etapei din cauza timestampului greșit. Revalidare necesară pentru corelările temporale din banc-v3-18oct, banc-v3-19oct șiFirefoxLenovo23oct; imaginile/unittests/identitățile nu sunt invalidate automat. Nu am recalculat toate acele campanii istorice în această rundă.

Arhitectura:NO_RATE în spa/node/io.h147–149 înseamnă rată aproximativă, recomandănsec/rate_diff; stream.c676foloseștensec. Nu impune lock-rate prin contract. V4L2 suprascrie ținta, libcamera setează același flag dar fracție goală, netestată aici. P4 rămâne decizie arhitecturală pentru mentenanți; M3 nu mai este dovadă de regresie produsă deP4. Backporturile validate rămân separate.

Integritate:1598campanie+9r2banc+7r2mixt conforme. În vechiul manifest al bancului, READMEoriginal lipsește din arhivă (nepotrivire numai de documentație); sursele și datele schimbate sunt păstrate. Lenovo citit fără intervenții:module temporare absente, procese test absente, servicii active, portal fără override, volum0,40, camera liberă;544linii kernel07:35–08:20 fărăOOM. Jurnalul sistemului include corectura orei. Fără capturi/daemoni/compilări PipeWire noi, configurații/ramuri/commituri modificate sau publicări. Numai compilarea unui control C propriu foarte mic în directorul auditului.


## Audit independent al backportului stabil — 31 octombrie 2026, înaintea publicării

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-backport-stabil-20261031-095154/RAPORT.md. Candidat c4228f9b5 peste 1.6.11 (4287f3151), arbore 3ffe28b7. Sursele sunt neschimbate; șase patch-id identice cu master, adaptarea acea30afa păstrează INT_MAX și forma finală relevantă din master.

Constatare blocantă: candidatul dă 18/19 teste GST cu SDK-ul real 1.22, pe ambele mașini. dmabuf-list presupune DMA_DRM fără condiționarea după funcționalitatea disponibilă. Reprezentarea veche YUY2 + memory:DMABuf funcționează. Este o incompatibilitate nouă a testului, nu o regresie DMA-BUF de producție demonstrată. Autorul trebuie să corecteze testul și să-l repete pe 1.22 și 1.28, pe SHA final; nu recomand ridicarea minimului stabil.

Recomand suplimentar 6c25924b4: unref(NULL) la primul buffer cu keepalive/resend produce CRITICAL pe 1.22 și abort cu critice fatale; 1.28.8 îl tolerează. Blocul exact vechi/candidat și blocul upstream reparat, cu GstBuffer real, confirmă defectul și fixul la prima și a doua înlocuire, repetate și pe Lenovo. Nu am adăugat commitul și nu am făcut o sesiune Snapshot completă cu 1.22.

Probe independente: suita 69/69 pe MacBook; 131 controale V4L2 ASan/UBSan pe fiecare mașină, cu surse exacte și syscalluri simulate; 16 controale lock order (martor blocat 3/3, candidat terminat 3/3); 81 intrări GstCaps și 16 forme audio. Cele 18 probe la limite păstrează explicit două eșecuri FPS preexistente. Testele GST actuale trec 19/19 cu 1.28.8 pe MacBook și 1.28.2 pe Lenovo. Cele 173 rezultate ale repetării izolate Lenovo includ intenționat eșecurile cunoscute, nu sunt 173 cazuri funcționale verzi. Evaluatorul propriu are controale negative pentru date lipsă, eșec, identitate binară și erori sanitizer.

Recomand păstrarea lui 765e628cb (interblocarea este acum reprodusă controlat) și 6734d69c8 (proprietatea payload falsă, fără atribuirea blocării vivid pe 1.6.11). Perechile #2+#3 și #4+#5 rămân împreună. Preferințele afectează și audio. Pasul și fracțiile extreme nu sunt complet reparate: controlul pe puncte găsește 24 de intrări cu pas lărgite, deja pe bază; is_subset singur era insuficient. Reproiectarea SPA, P3 și P4 rămân în afara stabilului.

Reanalizate 120 de cazuri hardware ale autorului, câte 60 pe mașină: loop8, baza cade 10/10 și candidatul termină cu EOS 10/10; loop4, baza termină 8/10 și candidatul 10/10; camera fizică 10/10 în ambele variante. G1 este fixare de caps, nu captură. FaceTime folosește MMAP/EXPBUF în această serie, deci nu reproduce importul din #4. Reanalizate 48 de probe P4 MacBook: pauza M3 pe vivid U 4/10, P4 5/10, pe FaceTime 0/3 pentru fiecare. Clasificatorul reparat trece 14/14 sub sanitizer; dezasamblarea binarului istoric confirmă verificările înaintea conversiei pentru acel executabil.

GET upstream 10:36: headuri neschimbate; zero MR-uri publice spre 1.6 nu exclude lucrări private. WP !895 rămâne prioritar pentru informarea de către Viorel; notele live dau 401 în această rundă. Pe 511160 cele două BUILD.gn sunt deja aprobate de Jleconte; lipsesc ownerii pentru cinci fișiere portal/screencast. Nu am publicat sau modificat implementări, ramuri, commituri ori configurații; nu am pornit capturi și nu am încărcat/scos module. Lenovo avea v4l2loopback încărcat la citirea finală, fără a-i putea atribui originea; l-am lăsat în pace. Acceptul pentru trimitere rămâne condiționat de corectarea testului 1.22.


## Clarificare audit GST — MR-uri și proiect, 31 octombrie 2026

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-stare-gst-20261031-105140/RAPORT.md. Ambele puncte aparțin pluginului GST din PipeWire. Testul dmabuf-list vine din !3077, deja integrat; corecția pentru SDK 1.22 nu este încă într-un MR public deschis. DMA-BUF există în 1.22, dar reprezentarea DMA_DRM este din seria stabilă 1.24. Fixul 6c25924b4 este deja integrat în master prin !2930 (29 iulie); lipsește backportul în 1.6. Citite toate cele 74 de MR-uri publice deschise și diffurile lor, fără erori/overflow, fără modificări ale testului sau liniilor relevante și fără ținte 1.6. Verificat și codul master/1.6 direct prin API. Fără publicare sau modificarea implementării; nicio captură nouă.


## Audit r4 — completări GST și incident rsync, 31 octombrie 2026

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-corecturi-r4-20261031-110458/RAPORT.md. Confirmate independent sursele oficiale 1.24/1.26 (verificare NULL cu CRITICAL) și 1.28.0 (returnare pentru NULL), inclusiv ramurile 1.24/1.26; copiile autorului au hashuri identice. Nu revendic o nouă execuție pe pachetele exacte Ubuntu/Debian 13. Repetarea lockurilor consemnează binarele corecte și rezultatele controlate cunoscute.

Lenovo la 11:07: vivid/v4l2loopback absente; cele 13 intrări greșite din rădăcină absente. Copia corectă are 606/606 intrări conforme pe ambele mașini, același manifest. Lipsa inventarului anterior al rădăcinii nu permite certificarea că rsync/ștergerea nu a pierdut alt fișier acolo; nu invalidez automat datele păstrate ale campaniei.

Documentele autorului nu sunt încă integral corectate: PRIORITATI :11–15 repetă backport pregătit și concluzia retrasă despre FaceTime; RAPORT :21 deduce absența oricărei lucrări din lipsa MR-urilor, :78 revendică pașii general, :161 păstrează lockul neconfirmat deși nota nouă arată reproducerea controlată; PRIORITATI :49 numește eșantionul periodic primul buffer fără a identifica proba audio sintetică. Am arhivat forma citită; nu am modificat aceste documente.

Plan recomandat: corectură separată pe master, caz DMA-BUF vechi permanent plus DMA_DRM condiționat după build, config.h vizibil testului și înregistrare Meson coerentă; apoi 6c25924b4 și verificarea noului SHA în 1.6. Numărul de teste poate crește; nu trebuie forțat la 19. Se poate testa local fără a aștepta integrarea MR-ului master. Candidatul actual este tot c4228f9b5, fără accept final până la corecție. Fără intervenții asupra codului/ramurilor/configurațiilor, capturi sau publicări.


## Audit v2 și proba completă GST 1.22 — 31 octombrie 2026

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-v2-gst122-20261031-113012/RAPORT.md. 56c269258 este exact c4228f9b5 plus backportul 6c25924b4: patch-id identic, autor original și trasabilitate păstrate, surse curate. Patru arhive Debian comune și bibliotecile SDK coincid cu auditul anterior. Repetare independentă: V2 69/69 pe 1.28.8, 68/69 pe 1.22 (numai dmabuf-list); părintele, GST 18/19 pe 1.22. Cele 157 de execuții includ două eșecuri cunoscute, nu sunt 157 verzi.

Recalculate 18 capturi ale autorului: părinte 1.22 nefatal, patru cu CRITICAL și EOS; fatal, patru cu rc134 fără EOS; V2, opt fără CRITICAL și cu EOS; martor 1.28, două conforme. Nu am pornit capturi proprii. Montajul bibliotecilor verificat separat cu gst-inspect/LD_DEBUG: exact pluginurile private și core 1.22. Capturile istorice nu au identitatea maps per proces.

Constatare de banc: noul teste.sh doar consemnează codul clientului și ignoră rezultatele celor trei comenzi Meson GST. Controale izolate: client exit23, timeout124, lipsă EOS, critică neașteptată, versiune eșuată și trei comenzi Meson eșuate lasă verdictul zero, ca martorul valid. Necesită comparație cu predicția pe caz; rc134 este intenționat numai la martorul vechi cu critice fatale, iar V2 trebuie să termine curat. Datele reale sunt conforme și repetarea independentă le susține. grep FAIL dublează sumarul: este un singur test eșuat, nu două. Helperul vechi nu colectează codurile de ieșire ale daemonilor.

Constatările despre documente sunt închise. Arhivele r5 corespund instantaneelor proprii; manifestele 607 și 83 sunt conforme și pe Lenovo. Manifestul părinte include gst122, inclusiv arhivele și rezultatele. Întrebarea 2 trebuie orientată spre handle_video_fields la liniile 556–604, nu blocurile 1020/1039 ale conversiei inverse. configinc nu include automat config.h. Pentru noul test recomand verificarea ambelor lățimi și a features, nu doar numărul doi. Codul corecturii rămâne de formulat/implementat de autor în condițiile proiectului.

Backportul 6c este susținut; stiva finală rămâne în așteptarea corecturii testului, a runnerului și a verificării noului SHA pe ambele mașini. Fără modificări de implementare, ramuri sau configurație, capturi noi ori publicări de către auditor.


## Audit evaluator GST — 31 octombrie 2026

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-evaluator-gst122-20261031-115248/RAPORT.md. Confirmate independent martorul pozitiv și cele 13 negative ale autorului. Nouă abateri suplimentare sunt însă acceptate incorect: critică NULL adăugată, EOS lipsă și critică așteptată lipsă numai în brut; SKIP/TIMEOUT în locul eșecului cunoscut; test înlocuit cu un nume inventat; client duplicat; suită brută eronată cu sumar bun; status FAIL suprascris de OK în sumar. Necesare: corelare brut/sumar, tip și motiv exact pentru excepție, catalog și cardinalitate exacte, fără mascarea contradicțiilor prin dict. Scriptul de control dă zero atât când evaluatorul simulat acceptă tot, cât și când respinge tot; și el trebuie să-și compare rezultatele cu așteptările.

Cele 26 de fișiere brute reale coincid cu auditul precedent, deci rezultatele reale rămân susținute. Nu am pornit capturi noi sau modificat codul autorului.

Constatare pentru testul încă nescris: schimbarea numai a intrării DMA_DRM în YUY2, într-o copie a testului actual, trece pe 1.22 dar pică pe 1.28 la gst_caps_is_subset. Convertorul produce două dimensiuni corecte pe ambele; SDK-ul nou oferă și reprezentarea DMA_DRM. Comportamentul apare și în baza 1.6.11, nu este o regresie nouă a v2. Trebuie stabilite aserțiunile potrivite, fără eliminarea oarbă a verificărilor sau schimbarea convertorului pentru test. Planul de două cazuri rămâne, dar 19/20 sunt predicții, nu rezultate.

Raportul răspunde celor trei etape propuse și explică cele cinci întrebări tehnice. Cu catalogul actual neschimbat în rest, configurația reparată ar avea 19 GST / 69 total fără DMA_DRM și 20 GST / 70 total cu el. Așteptările și versiunile se fixează per build/mașină înainte de execuție, fără a cere 1.28.8 pe Lenovo dacă acolo este 1.28.2.

Incident propriu: primul helper al auditului a omis GST_REGISTRY și a rescris cache-ul utilizatorului. Am consemnat și păstrat fișierul rezultat, apoi am regenerat cache-ul cu unealta sistemului 1.28.8; nu pretind restaurarea exactă a vechiului cache nesalvat. Probele au fost repetate izolat. Fără modificări de configurație, pachete sau servicii și fără publicări.


## Audit evaluator GST v2 și rsync — 31 octombrie 2026

Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-evaluator-v2-20261031-122538/RAPORT.md. Confirmate independent 24/24 controale; evaluatorul acceptă-tot dă 1/24 și scriptul eșuează, respinge-tot dă 23/24 și eșuează. Cele nouă reproduceri proprii din auditul anterior sunt acum respinse. Corecțiile pentru brut, motivul eșecului cunoscut, catalogul GST, duplicatele de client și linia malformată sunt susținute. Datele reale: 26 fișiere neschimbate.

Rămân patru lacune demonstrate: R1 sumarul GST cu FAIL900 este acceptat fiindcă se verifică doar OK (FAIL2 istoric este o excepție de metadate de documentat, nu motiv de ignorare generală); R2 un test non-GST inventat poate înlocui unul din suita de 69 teste; R3 un contor numeric contradictoriu poate fi suprascris prin dict; R4 ștergerea VERDICT.json poate face garda de mutație să creadă că o operație fără efect a schimbat intrările. No-op-ul cu intrările txt identice și evaluator simulat primește 24/24. Nu contest mutațiile reale actuale, care s-au aplicat.

Arhive Lenovo: 2342 fișiere din cinci manifeste, plus legăturile inventariate, zero nepotriviri. Copiile v1 sub numele noi sunt identice cu arhivele originale. SDK-ul nu fusese copiat; lista de 104 căi nu este inventar complet anterior ștergerii. Nu certific absența oricărei pierderi necunoscute în directorul autorului, dar materialele cunoscute ale auditurilor sunt păstrate.

Stiva este încă 56c269258, fără diff. Evaluatorul final trebuie parametrizat pentru catalog/configurație și versiuni per mașină (Lenovo 1.28.2), nu copiate literal constantele istorice MacBook. Corectura testului rămâne separată, cu precizarea F5 deja demonstrată. Fără noi capturi/compilări, schimbări ale implementării/ramurilor/configurațiilor sau publicări. Nu am folosit registrul GStreamer în această rundă.


## Audit evaluator GST v3 și CI !3077 — 31 octombrie 2026

Audit independent. Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-evaluator-v3-ci-20261031-124814/RAPORT.md.

R1–R4 sunt închise independent: 29/29 controale; acceptă-tot 1/29 și respinge-tot 28/29 fac controlul să eșueze; mutația nulă este respinsă de gardă inclusiv cu evaluator simulat care furnizează codurile după etichetă. Cele trei reproduceri originale R1–R3 sunt respinse. Protocolul nou valid trece; FAIL 2 istoric, FAIL 900 și lipsa catalogului sunt respinse. Catalogul69 coincide cu introspecția independentă anterioară. 26/26 fișiere brute sunt neschimbate; cele 889 de fișiere curente selectate din stare-31oct-upstream coincid SHA256 pe Lenovo și MacBook.

CI verificat din zece jurnale originale: Ubuntu are core1.20.3/video1.20.1 și partea GST neactivată; Fedora1.28.8, Debian1.26.2 pe șapte arhitecturi și Alpine1.26.9 execută fiecare19 GST cu DMA_DRM. Niciunul dintre aceste joburi nu acoperă SDK1.22 cu GST activ. Pipeline-ul reușit1775190 este pe83557ed0; testul și configurația CI sunt byte-identice cu18244c974. Pipeline-urile finale sunt skipped/canceled, deci nu pretind un pipeline final complet reușit.

Stiva rămâne56c269258, curată. Corectura testului nu este încă implementată; urmează variantaA și validarea noului SHA. Totalurile69/70 sunt ale configurației backportului, nu universale pentru master; pe fiecare build se fixează catalogul și versiunile efective. Excepțiile istorice nu se reutilizează ca succes pentru testul reparat. Merită acoperire CI explicită pentru minimul1.22 cu componenta GST activată.

Fără capturi sau compilări de produs noi, modificări ale uneltelor/implementării/ramurilor/configurațiilor/serviciilor ori publicare. Registrul GStreamer nu a fost folosit în această rundă.


## A doua verificare și auditul corecturii finale DMA-BUF — 31 octombrie 2026

Audit independent. Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-reluare-final-gst-20261031-150224/RAPORT.md.

Corectez starea din răspunsul meu anterior: la reluarea după întrerupere corectura era deja implementată și testată de autor. Auditul vechi închidea R1–R4; etapa nouă este verificată separat acum. Arhiva veche:4284 fișiere integre; 29/29 controale repetate, R1–R3 originale respinse, garda R4 respinge no-op. CI este reconfruntat cu zece jurnale, fără schimbarea concluziei privind lipsa SDK1.22 cu GST activ.

Corectura master8d8f4a1c0/arborec0190cf6 și backport434b612e4/arborebe570af8 au diff identic, exclusiv două fișiere de teste, și arbori curați pe ambele laptopuri. Repetări proprii directe:78/78 GST pe fiecare laptop (20+19 pe fiecare ramură); bibliotecile identificate prin LD_DEBUG. SDK:525/525 fișiere conforme pe fiecare; cele9 MD5 ale campaniei corespund. Suitele complete sunt verificate din brutul autorului:master71/70,1.6final70/69, pe fiecare laptop, toate OK și conforme catalogului. Manifestul campaniei finale:1250/1250 fișiere conforme pe fiecare.

Evaluatorul final:25/25 controale repetate; acceptă-tot1/25 și respinge-tot24/25 fac controlul să eșueze; no-op respins. Probele proprii pentru a doua alternativă: martorul trece, duplicatul de lățime, înălțimea greșită și FPS greșit sunt respinse, pe fiecare SDK (2 pozitive+6 negative). Fără constatare tehnică blocantă pentru noul diff. Nu afirm retestare universală a camerelor, a tuturor patch-urilor sau a noului WPfix.

Înaintea publicării: mesajele PLACEHOLDER trebuie înlocuite de utilizator; corectura întâi pe master, apoi backport trasabil. Dacă se schimbă numai mesajul, confruntarea arborilor/diff-ului este suficientă pentru păstrarea dovezilor funcționale; nu cer recompilare numai pentru text. Baza/code modificate necesită reevaluare. Nu am modificat implementarea, ramurile sau configurația și nu am pornit camere/servicii/module ori publicat ceva. Probele au registru și cache izolate.


## Audit WP !895 și ultimul tabel de backport — 31 octombrie 2026

Audit independent. Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-wp895-mesaj-final-20261031-151853/RAPORT.md.

Confirmat din brut W3:0/0 fără fix,161/163 cu fix; W4:103/103 față de104/104; W5:0/0 față de113/114, primul consumator218–219 cadre și gol maxim<0,079s. Suitele autorului:96/96 cu fix,95/96 fără, numai noul test eșuat. Repetări proprii pe Lenovo, cu runtime privat fără camere: pozitivul trece; T2 fără driver și T3 fără fix eșuează cu SIGABRT/watchdog. Bibliotecile private WP/PW sunt identificate prin LD_DEBUG; runtime-ul rămâne gol.0113a148 pe Mac și3804b213 pe Lenovo au arbore identic162b24b5; ambele curate. Manifestul autorului135/135 conform pe ambele.

Punct înaintea acceptului necondiționat al fixului WP: orice eroare EnumFormat este ignorată la activare, nu numai cazul absent. Injecția proprie în API, după apelul real, înlocuiește eroarea consumatorului cu permission-denied sau G_IO_ERROR_CANCELLED; ambele sunt logate și testul trece după finish activation. Este probă sintetică a politicii, nu dovadă de ocolire a permisiunilor sau defect de cameră reală. Recomand delimitarea capabilităților absente de erorile enumerării, ori decizie explicită a mentenantului pentru fallback general și test al contractului. Mixinul nu păstrează errno în GError, deci err->code nu poate fi comparat simplu cu ENOENT.

Banc: w3-fix.sh și w5-fix.sh dau0 după toate4 pornirile simulate cu23; build-fix.sh dă0 după ambele compilări Ninja cu23. Datele brute reale rămân susținute; runnerii nu pot da singuri verdict sigur. Pentru reutilizare: propagarea eșecurilor/evaluator strict; pentru arhivă veche, etichetare explicită.

Tabel:6734d69c8 elimină proprietatea falsă pe1.6.11; blocarea vivid era deja reparată de458b8b183.134 la NULLunref cere fatal-criticals. FaceTime cu4 buffere este context istoric; reproducerea actuală pentru MR este loopback. Adăugat conceptual rândul9, corectura testului DMA-BUF. WPfix este separat de backportul PipeWire1.6.

Acceptul pentru corectura GST/stiva1.6 nu e retras. Nu am schimbat implementarea, ramurile, metadatele commiturilor, servicii/configurații sau publicat nimic. Nu am folosit camera. Rapoartele de audit separă observațiile, injecțiile și limitele.


## Audit WP !895 v2 f42d34f4 — 31 octombrie 2026

Audit independent. Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-wp895-v2-20261031-162606/RAPORT.md.

Recomand v2; F1 inchis. Candidatf42d34f48facab3d65c9dfecfe38ab0e593e1f50/arbore863dd789484c01badea5193a76e4a48fbe277325, curat pe ambele laptopuri. Testele sunt identice cuv1. Helperulnode_has_readable_param exista deja laaudio; cand EnumFormat nu e lizibil activeaza fara enumerare; callback-ul original continua sa propage erorile unei enumerari reale. V0 confirma camera r-,client--.

Repetari proprii independente pe fiecare laptop:96/96 suita completa si14 executii tintite cu rezultate asteptate, inclusiv3 T2 negative, v1/v2 siEACCES/CANCELLED, controlul injectorului siabsenta apeluluiEnumFormat la clientulANY. Markerii valideaza iteratorYES, eroarea efectiva inactivare siv2 fara apel pentruANY. Bibliotecile private suntidentificate; runtime gol dupa probe. Nu am folosit camere sau servicii de sistem.

F2 partial:9/9 controale scripturi confirmate;19/19,15/15,10/10 ale evaluatorului confirmate. Totusi evaluatorul accepta suite-testlog gol sau cu un rezultat exit23 daca rc.txt declara96/96. La W3/W5, schimbarea doar a contoarelor.sum in100 (JSONL intact) schimbaNECONFORM inCONFORM. De reparat confruntarea rezultatelor individuale/catelogului si derivarea dinJSONL, nu numai sumare. Datele reale sunt sustinute direct:96 nume+rezultateOK pe fiecare masina; repetarile proprii sunt de asemenea96/96. F2a/b se pot inchide fara capturi noi.

CameraLenovo:W3 ANY0/0 vs121/116; explicit76/74 vs75/75; W5 c1=155/155 vs154/155, c2=0/0 vs79/80; numararile coincid cubrutul. Ritmul~10fps in ambele brate; cauza scaderii fata depranz nestabilita. VerdictulNECONFORM pentrupragul absolut ramane; nu il transform inverde dupa rezultat. Inaceste probe nu apare odegradare consistenta asociata v2.

F3 inchis:tabelulcorectsepara fixarea/captura,contextulFaceTime/probaloopback,proprietateafalsa/blocareavivid,conditiafatal-criticals,randul9siWPseparat. Manifestele687WP si1251PW conforme peambele. Textele corespundv2,linkulreal ramane de completat. Jurnalele Meson originale auInheritedenvironmentcuvalori sensibile:originale local,copii publice cuvalorile deautentificare mascate. Fara publicare sau modificari aleimplementarii/ramurilor/configuratiei. AcceptultehnicGST/1.6ramane.


## Completare audit WP v2: teste Lua sărite și rundă completă — 31 octombrie 2026

Audit independent. Raportul curent: /home/vik/scripts/pipewire-5363/rezultate/audit-wp895-v2-20261031-162606/RAPORT.md.

La verificarea TAP am găsit 11 teste wplua cu SKIP în jurnalele originale și în prima repetare proprie. Meson le numără OK deoarece protocolul este exitcode; 96 ieșiri zero nu înseamnă 96 corpuri executate. Corectez această precizare și pentru mesajul/jurnalul meu anterior. Noul test video-no-enum-format nu este printre cele sărite; F1 rămâne închis.

Fabrica audiotestsrc există în biblioteca SPA, dar lipsește maparea numelui din configurația contextului. Am copiat configurația în director propriu și am adăugat numai în copia client.conf aliasul audiotestsrc = audiotestsrc/libspa-audiotestsrc. Am reluat întregul catalog pe ambele laptopuri: 96/96 executate, zero SKIP, zero eșecuri. Runtime-urile sunt goale. Nu am schimbat surse sau configurații ale proiectului/sistemului și nu am folosit camera. Dovezi: replay_no_skip.py, CONFIGURATIE-PRIVATA.diff, SKIP-URI-SI-REPETAREA-COMPLETA.json și replay-noskip-{mbp,lenovo}/.

Recomand v2 f42d34f4, arbore 863dd789. F2 rămâne parțial pentru confruntarea sumarului cu rezultatele individuale/JSONL și raportarea skip-urilor. Toate aceste lacune pot fi verificate pe date existente, fără capturi noi. Pragul absolut al camerei rămâne NECONFORM; numărătorile reale se confirmă. F3 și corecturile tabelului sunt închise. Nu am publicat nimic.


## Audit închidere WP !895 — 2026-10-31T17:44:28+02:00

Audit independent. Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-inchidere-wp895-f2-20261031-173433/RAPORT.md

v2 f42d34f4 / arbore 863dd789 rămâne recomandată; surse curate pe ambele laptopuri. F1 și F3 rămân închise; F2a/b/c inițiale remediate. Am repetat controalele 27/27 pe fiecare set de teste, 8/8 pe fiecare set fără SKIP, 22/22 W3 și 14/14 W5; mutația nulă e respinsă în toate cele patru moduri. Cele patru reproduceri originale sunt respinse. Noile jurnale brute confirmă v2 96/96, fără fix 95/96 numai testul nou, zero SKIP, pe fiecare laptop. Manifestele WP 944/944 și PipeWire 1251/1251 conforme pe fiecare.

Două scăpări noi ale uneltelor, reproduse efectiv pe ambele mașini: R1, o eroare a unui client pozitiv consemnată coerent în JSONL/.sum/sumar nu adaugă abatere (W3 rămâne cu aceleași 4 abateri de prag, W5 cu aceleași 2); R2, mascheaza-jurnal.py acceptă un hardlink drept destinație și modifică originalul cu rc 0. R2 testat exclusiv pe fișiere sintetice proprii. Cele 16 JSONL reale nu au evenimente error, deci R1 nu invalidează datele existente. De corectat uneltele și controale izolate; nu cer recompilări sau capturi noi ori schimbări în patch-ul WP.

Camera rămâne NECONFORM la pragul absolut, ~10 fps în ambele brațe; cauza necunoscută. Citirea sudo a jurnalului 17:05–17:15: 743 înregistrări, fără mesaje de spațiu identificate; nu dovedește absența efectelor silențioase ale ENOSPC. Spațiu ~3,0 GB după copiile unice ale noilor jurnale de audit. Nu am șters builduri, schimbat surse/configurații ori publicat. Acceptul tehnic anterior GST/1.6 rămâne; în această rundă am verificat manifestul și continuitatea probelor, nu am refăcut integral acel audit.


## Audit R1/R2 și arhivare MacBook — 2026-10-31T18:23:12+02:00

Audit independent. Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-wp895-arhivare-20261031-180727/RAPORT.md

R1/R2 închise prin cod și reproducătorii anteriori pe ambele laptopuri. W3 24/24, W5 17/17; controalele 27/27 și 8/8 repetate pe seturile ambelor mașini. Manifestele WP 1052/1052, PipeWire 1251/1251 conforme pe fiecare; v2 f42d34f4 / arbore 863dd789 rămâne recomandată. Fără capturi sau compilări noi.

Accept tehnic limitat pentru exact 10 builduri B și 36 directoare proprii de audit, enumerate în DECIZIE-STERGERE.json și APROBARE-C-LISTA.txt. Am păstrat pe Lenovo în ~/arhiva-macbook-31oct/<cale originală> 330 fișiere de metadate/jurnale ale buildurilor, verificate SHA256, și arhiva proprie a celor 36 audituri: 24892 fișiere, 33 symlink-uri, 4507 directoare, zero lipsuri/nepotriviri. Corectură: copiile normale anterioare erau complete numai pentru 22/36; arhiva nouă separată este completă pentru toate 36. Nicio sursă nu a fost ștearsă. Auditul curent rămâne local și este exclus din accept.

Nu aprob blocul A în forma actuală: lipsesc în procedură dependențe Git externe (worktree metadata și alternates); un repository sub retestare-mr-pw-wp-20261026-050201 depinde de ~/chromium-build/.cache/banc-mbp/pipewire/.git/objects. Fără alternates lipsesc obiecte. Căile ~/.cache propuse pentru prune nu există, depozitele reale sunt sub ~/chromium-build/.cache. Fără prune în această curățare; întâi conservarea/verificarea Git din copia arhivată. Inventarul trebuie să compare și căi/tipuri/ținte symlink, nu numai numere. Recomand păstrarea Firefox pentru moment; nu intră în accept. Estimările de spațiu nu sunt garantate, hardlink-urile contează.

Nu am aplicat reparații, modificat ramuri/commituri/configurații/servicii sau publicat; am copiat numai dovezi și metadate în arhiva Lenovo. Nu am executat ștergeri.


## Audit final al blocului A — 2026-10-31T20:37:25+02:00

Audit independent. Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-bloc-A-20261031-200437/RAPORT.md

Accept tehnic pentru exact cele 176 căi din autor/lista-A.txt și DECIZIE-A.json, SHA256 listă 2d8f096ff1b4c11371944e70b82e157f76454b8b24a7c08c14f78301136e9b05. Condiții deja în plan: inventar MacBook refăcut imediat înainte și identitate cu arhiva, scanare sudo cwd/exe/fd/maps fără utilizare/citiri imposibile, oprire la orice eroare, ștergere cale cu cale cu jurnal. Nu am executat ștergerea. Fără prune; Firefox, pw-trimitere-24oct și cele trei Git externe rămân.

Inventare proprii complete pe ambele mașini: 503767 intrări identice, inclusiv conținut SHA256, tipuri, ținte și permisiuni; 406653 fișiere, 94455 directoare, 2642 symlink-uri și 17 FIFO. Circa30,51 miliarde de octeți unici recitiți pe fiecare. Inventarele proprii JSONL au SHA256 e5c93bb0ecab4b102dcfd3ff9775a48966be92e006c4a3171eea92c83c2ff9ff; conversia originalului în formatul autorului coincide exact cu inventarul acestuia. Lista acoperă499352 intrări;4415 păstrate în scope-ul corect. Controale:10/10 comparator inventar,7/7 listă.

Capturi Git proprii în namespace privat read-only, UID1000: VB541/541 identice,487 rezultate comune fsck cu aceleași2 eșecuri preexistente; VA538/541 statusuri identice,494 rezultate comune fsck cu aceleași14 eșecuri. Excepțiile sunt exact6 symlink-uri în3 depozite; țintele au hash-ul din index pe ambele mașini, bloburile lipsesc înVA și sunt accesibile înVB. Controlul metadata-minimal face să dispară `.M` pe copie fără schimbarea datelor. Comparator Git10/10. Zero procese care folosesc lista și zero necitibile la verificarea finală; zero montări rămase sub/home/vik în spațiile obișnuite.

Două greșeli de banc propriu sunt documentate și nu intră în verdict: prima captură Git a păstrat HOME root după setuid (repetată cu mediul corect); o enumerare repetată pe HDD a fost întreruptă numai pentru procesul propriu și înlocuită cu catalogul propriu validat față de inventarul complet. Sursele/depozitele nu au fost modificate. Clarificare: estimarea veche31,19 miliarde octeți era pentruA+B și excludea deja hardlink-urile externe; nu se reaplică integral dupăB. Nicio constatare blocantă, nimic publicat.


## Închidere audit curățenie MacBook — 2026-10-31T20:58:14+02:00

Audit independent. Raport: /home/vik/scripts/pipewire-5363/rezultate/audit-inchidere-curatenie-20261031-204847/RAPORT.md

Audit închis fără constatări blocante. Jurnalele coincid exact cu deciziile proprii: A 176/176, B 10/10, C 36/36 căi unice. Prin lstat toate sunt absente, fără erori de acces. Inventarul final MacBook, scris la 20:44:09 înaintea ștergerii de la 20:44:22, are același SHA256 1832c647… ca inventarul complet verificat independent.

Cele 4413 intrări Git externe sunt prezente și identice cu starea anterioară. WebRTC 8af5a513, WP f42d34f4, pw-trimitere 27d0ed938e și pw-repo 04d6a2bcae păstrate. m-test 8d8f4a1c02 și b16-v3 434b612e4a au buildurile păstrate. Sursele celor 10 builduri vechi au aceleași HEAD-uri și arbori Git accesibili. Firmware fw-cpio/cpio-error-message și fw-143/cpio-hint-1.43.0 accesibile; Firefox, SDK 1.22, P3/P4 și zona driverului prezente. Zero procese folosesc fișierele șterse și zero procese necitibile.

Lenovo: 212 ancore de arhivă prezente (A+C), 330 metadate/jurnale B reverificate SHA256, zero diferențe. Integritatea completă A rămâne cea recitită independent înainte de ștergere; nu am repetat inutil 30,51 GB după operația locală. Index identic: pe MacBook în rezultate/ARHIVA-LENOVO-31oct-INDEX.md, pe Lenovo în ~/arhiva-macbook-31oct/ARHIVA-LENOVO-31oct-INDEX.md.

Spațiu: jurnalul arată 35,1 GB disponibili, compatibil cu df 33 GiB și 85% ocupat; Lenovo df 58 GiB. Nu am făcut ștergeri, reparații, schimbări de servicii sau publicări. Acceptul tehnic WP/stiva PipeWire rămâne neschimbat; nu mai cer verificări pentru această curățenie.
