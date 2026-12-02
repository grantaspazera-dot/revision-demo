# Demo v5: trumpas kainos pavyzdys + 9 žingsnis „Gauti komercinį pasiūlymą“ (NEDIEGTA)

Šaka `feature/komercinis-pasiulymas` (tik vietinė, nepush'inta). `main` ir demo.revision.lt nekeisti.

- 8 žingsnis: be skaičiuoklių ir atvirų kainų lentelių; du orientaciniai pavyzdžiai (1 600 € + transportas; 260 €), mygtukas „Gauti komercinį pasiūlymą“.
- 9 žingsnis (naujas): klausimai su pasirinkimo mygtukais + kontaktas. POST `https://os.revision.lt/api/public/questionnaire` (esamas REVISION OS kelias; laiškas grantas@revision.lt per Gmail, jei OS Gmail prijungtas).
- track.js: `window.revTrack` (žingsnių ir formos įvykiai kaip `click`), `data-go` href dabar `/#N` (backend anksčiau atmesdavo `#N`).
- Poraštė: nebeteigia „niekas nesiunčiama“ (netiesa nuo 2026-11-27 sekimo).
- Atsarginė kopija prieš pakeitimus: /workspace/demo-revision/BACKUP-repo-pries-komercini-2026-12-02/
- Atšaukimas: git revert šio commit.

## 0 žingsnis (Pradžia) perdarytas (2026-12-02)
3 klausimai su atsakymais → 10 dažnų problemų su sprendimais ir 6 sprendimų grupės → 3 „Pavyzdinio atvejo“ kortelės (be skaičių ir klientų) → 8 DUK → „Ko Jums reikia?“ (Programos nuoma pirma ir paryškinta; mygtukai „Žiūrėti demo →“ ir „Gauti komercinį pasiūlymą“ → #9).

## 0 žingsnis: 1–3 problemų sarkazmas (2026-12-02)
1–3 problemos perrašytos pagal Granto tekstą (Šerloko Holmsas, kaltojo paieška, užkalbino ir nepasižymėjo). Sprendimų grupės tos pačios.

## 9 žingsnis: privalomas tik el. paštas (2026-12-02)
Formoje privalomas tik teisingas el. paštas. Vardas, įmonė ir 1 klausimas nebūtini. Jei tušti, į OS siunčiama „(nenurodyta)“, nes backend vis dar reikalauja vardo ir įmonės (backend nekeistas).
