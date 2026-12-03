# Kursinio darbo testavimo įrodymai

Kursinis darbas: „PHP žiniatinklio aplikacijos statinės saugumo analizės automatizavimas CI procese ir papildymas individualia taisykle“ (Kauno kolegija, 2026).

Šiame aplanke saugomi originalūs testavimo įrodymai: Semgrep JSON ir TXT ataskaitos, GitHub Actions vykdymo žurnalai ir ekrano kopijos. Failų turinys nekeistas, pervadinti tik etapų aplankai. Etapų numeriai sutampa su kursinio darbo numeracija (6 priedas).

Susijusios saugyklos:

- Sukurtas įrankis, išbandyta versija v1.0.0: https://github.com/andriuss25/php-sast-automation/tree/v1.0.0
- Tiriamoji aplikacija: https://github.com/andriuss25/Barbershop

| Etapas | Aplankas | Atlikti veiksmai | Commit / PR |
|---|---|---|---|
| 1 | etapas-01-pradinis-bandymas | Pradinės aplikacijos skenavimas auto, p/php ir p/owasp-top-ten konfigūracijomis | [2cf9482](https://github.com/andriuss25/Barbershop/commit/2cf94822d3b6ad524ccf40c7259ed7fb6b98b8ac) |
| 2 | etapas-02-edit-php | edit.php pataisymai ir pakartotinis skenavimas | [407865b](https://github.com/andriuss25/Barbershop/commit/407865b0d7a3cf5e2125493ee38cec852096d97a) |
| 3 | etapas-03-pagrindinis-php | pagrindinis.php pataisymai ir pakartotinis skenavimas | [4016134](https://github.com/andriuss25/Barbershop/commit/40161348d4d1792a37aabb4070109f0180ef2557) |
| 4 | etapas-04-admin-php | admin.php pataisymai ir pakartotinis skenavimas | [1ca0285](https://github.com/andriuss25/Barbershop/commit/1ca028561831f6d2e8c57a69bac79d07a6f0d340) |
| 5 | etapas-05-delete-login-php | delete.php ir login.php pataisymai ir pakartotinis skenavimas | [7a0458b](https://github.com/andriuss25/Barbershop/commit/7a0458bb4976dc984286a5e6277825f14357b71a) |
| 6 | etapas-06-error-kriterijus | Darbo eiga su ERROR filtru ir --error kriterijumi; nesėkmės patikra su pažeidžiama admin.php kopija | [2f08a8e](https://github.com/andriuss25/Barbershop/commit/2f08a8e7ad7c3cc38f5a898c528ea985420cd85e), [89cb70a](https://github.com/andriuss25/Barbershop/commit/89cb70a3aafbb58116f45ae20060370dbcd28b2e) |
| 7 | etapas-07-individuali-taisykle | Individualios taisyklės kūrimas ir derinimas (trys versijos) | [410c5fa](https://github.com/andriuss25/Barbershop/commit/410c5fa13af21df7c608a1b79a49e70f25cf0182), [a87608e](https://github.com/andriuss25/Barbershop/commit/a87608e0e99fa9ea523511a45b15fa98ee5c6275), [412ed2b](https://github.com/andriuss25/Barbershop/commit/412ed2b255beadf87483f0a9a565d4ddcc0edcb8) |
| 8 | etapas-08-dvieju-patikru-eiga | Individuali taisyklė ir dviejų patikrų eiga pagrindinėje šakoje | [3be3e9d](https://github.com/andriuss25/Barbershop/commit/3be3e9d9cbca1a4e1d2fc24e66581a435c57aa47) |
| 9 | etapas-09-sha-ir-auto-patikra | Išorinių veiksmų fiksavimas pilnu SHA ir informacinė „auto“ patikra (trijų patikrų eiga) | [1d46e9d](https://github.com/andriuss25/Barbershop/commit/1d46e9dfe361f43fa3863b2d28f0179a5e63b91b) |
| 10 | etapas-10-tuscias | Išsaugotų failų nėra; trukmės matavimai pakartoti 17 etape | – |
| 11 | etapas-11-pr2 | PR Nr. 2: standartinio radinio sukelta nesėkmė ir pataisymas | [d4eeec4](https://github.com/andriuss25/Barbershop/commit/d4eeec4dfe6524e833ff7f33120c4d60a2e13ccb), [PR #2](https://github.com/andriuss25/Barbershop/pull/2) |
| 12 | etapas-12-xampp-filtravimas | Filtravimo patikros vietinėje XAMPP aplinkoje (ekrano kopijos) | – |
| 13 | etapas-13-t1-t6 | Kontroliuojami pavyzdžiai T1–T6 | [9fda679](https://github.com/andriuss25/Barbershop/commit/9fda67902913692c54ff208b5362274561b7394b) |
| 14 | etapas-14-pradine-aplikacija-custom | Pradinės aplikacijos skenavimas su individualia taisykle | [b2a9a0d](https://github.com/andriuss25/Barbershop/commit/b2a9a0d809f5a0d986181df58646e622957a9d30) |
| 15 | etapas-15-nist | NIST SARD Nr. 103 CWE-89 imties (20 failų) testavimas | [0d1cbbc](https://github.com/andriuss25/Barbershop/commit/0d1cbbc6d306ec332537ba1f4c9f4ac765d4ba06) |
| 16 | etapas-16-pr2-pr3-rezultatai | PR Nr. 2 ir PR Nr. 3 ataskaitos ir žurnalai | [72db847](https://github.com/andriuss25/Barbershop/commit/72db84767d6829ca028cb72180f4fe7c92f7d092), [PR #3](https://github.com/andriuss25/Barbershop/pull/3) |
| 17 | etapas-17-trukmes-matavimai | Semgrep konteinerio versijos fiksavimas (1.185.0) ir penki trukmės matavimai | [bf86f61](https://github.com/andriuss25/Barbershop/commit/bf86f61da86df7ca4ed93c2249698c3faf40b735) |
| 18 | etapas-18-centralizuota-integracija | Centralizuota integracija: rankinis paleidimas Nr. 1, PR Nr. 6, galutinis push Nr. 12 | [cb429e7](https://github.com/andriuss25/Barbershop/commit/cb429e761e22ba6cd4eba3c4ae123d03fc00eea9), [PR #6](https://github.com/andriuss25/Barbershop/pull/6), [2d97753](https://github.com/andriuss25/Barbershop/commit/2d97753207ebf07dd7fbde156e941d2479b1ad2e) |

## Pastabos

- Aplikacijos duomenų bazės klientų ir registracijų duomenys yra demonstraciniai, išgalvoti.
- NIST failai paimti iš NIST SARD Test Suite #103 (https://samate.nist.gov/SARD/test-suites/103) ir nekeisti. Jų antraštėse nurodyta, kad failus galima naudoti, kopijuoti ir platinti išlaikant autorių teisių pranešimą.
- GitHub Actions žurnalai ir artefaktai GitHub sistemoje po kurio laiko automatiškai ištrinami, todėl jų kopijos saugomos čia.
