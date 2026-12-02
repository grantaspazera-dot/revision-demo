# Demo v5: 1–8 žingsniai pagal skaidres (NEDIEGTA, nepush'inta)

Šaka `feature/vadovo-vaizdas` (tik vietinė). `main` ir demo.revision.lt nekeisti.

- 0 žingsnis (Pradžia) paliktas kaip paskelbtas (struktūra), išskyrus eksporto formuluotę (žr. žemiau).
- 1–8 žingsniai perrašyti kliento keliu: problema → sprendimas → **Nauda klientui**. Tonas paprastas, be bauginimo.
- Kiekviename 1–8 žingsnyje juosta: „Inventorizacija gali būti paprasta ir aiški. Programą galite nuomotis iš mūsų bet kada.“
- 8 žingsnis: pirmos inventorizacijos paketų pavyzdžiai MINI 560 €, VID. 730 €, MAXI 3 520 €/d. (be PVM; MAXI + transportas nuo Kauno) ir „Vėliau – savarankiškai“ A 260 €, B 310 €, C 520 €. Tai tik pavyzdžiai, ne galutinis pasirinkimas. Konkretus pasiūlymas – 9 žingsnio forma (privalomas tik el. paštas, kaip jau gyvoje versijoje).
- Atsarginė kopija: `/workspace/demo-revision/step3-2026-12-02/BACKUP-repo-pries-step3-2026-12-02/`
- Peržiūros: `/workspace/demo-revision/preview-step3/`
- Atšaukimas: nepush'inta; šaką galima atmesti.

## 2026-12-02 (vėliau): naujausi Prekių PRO ekranai ir eksportas

Šaltinis: `/workspace/demo-revision/prekiu-pro-screens-2026-12-02/` (demo duomenys „Demo klientas, UAB“, WEB Worker 0c6936fd, skeneris V80). Seno deklo kadrai pakeisti, kur tinka. Ekranai suspausti į WebP, dideli, su lightbox.

Naudojami failai (`site/assets/img/`):
- 1 žingsnis: `web-01-import.webp`, `web-01c-likuciai.webp`
- 2 žingsnis: `skeneris-02-skenavimas.webp` + miniatiūros `skeneris-01-lokacijos.webp`, `skeneris-03-kiekis.webp`, `skeneris-04-uzdarymas.webp`
- 3 žingsnis: `web-07-vadovo-vaizdas.webp` (/pro/m/, atnaujinimas kas 30 s), `web-02-lokacijos.webp`, `web-07c-vadovo-statistika.webp`, `web-07b-darbai.webp`
- 4 žingsnis: `skeneris-05-patikra.webp`, `web-03-skirtumai.webp`, `web-04-protokolas.webp` (Koregavimo protokolas, stulpelis „Skirtumas, €“)
- 5 žingsnis: `web-05-statistika.webp` (sumos ir %)
- 7 žingsnis: `skeneris-02`, `web-02`, `web-01` + `web-01b-nomenklatura.webp`, `web-03`, `web-06-eksportas.webp` (Ataskaitos: Excel ir PDF)

Šioje Prekių PRO versijoje **nėra** atskiro eksporto į buhalterinę programą – tik Excel ir PDF. 0–8 žingsniuose visur, kur anksčiau skambėjo atskiras „eksportas į buhalterinę programą“, perrašyta: **„Excel / PDF failas, kurį galite perduoti buhalterijai“**. Funkcija neišgalvota.

Paruošta, bet į demonstraciją neįdėta (kad 4 žingsnis neliktų perkrautas): `web-04c-protokolo-statistika.webp` (ir šaltinyje dar yra `web-04b` filtrai).

Vis dar trūksta kadrų su „Demo klientas, UAB“: prisijungimas / aktyvacija, „Prekė nerasta“ / nauja prekė, sinchronizavimas / „Neišsiųsta“, inventorizacijų sąrašas webe.
