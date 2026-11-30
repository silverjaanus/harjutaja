Seis: OOTAB MERGE'I

# Keel: uus tund „We can do anything" (haru `keel-we-can-do-anything`)

Võrdluslink: https://github.com/silverjaanus/harjutaja/compare/main...keel-we-can-do-anything

Eesmärk: Mia inglise keele kodune ülesanne (eKool, õpetaja Triin Leidsalu, lisatud 23.11), test 1. detsembril: „phrases from the notebook (We can do anything)". Õpetaja kontrollib nagu varem: ütleb eesti keeles, lapsed kirjutavad inglise keeles.

## Mis on tehtud

- `keel/tunnid.js`: uus tund `wcda` (9 fraasi täpselt nii, nagu õpetaja need andis; Silver: jäävad nii). Uusim tund on nimekirjas esimene, seega uuele kasutajale vaikimisi valitud. Kellel on Unit 4 juba valitud (Mia telefon), peab avalehel korra kiibi „We can do anything" valima.
- Eestikeelsed vasted tegi ja kontrollis Fable: „Ta (tüdruk)" → She, „talle (poiss)" → him (eesti „ta" ei ütle sugu); „tunneb" → feels; „punnid" → bumps; „punktkiri" → braille; „oskavad" → can; „väravpall" (EKSS, Paralümpiakomitee „pimedate väravpall"; „väravapall" on vale); „pikk kepp" → long cane; „kelluke" → bell. Põhjendused on `tunnid.js` kommentaaris.
- `keel/app.js`: heli vahemällu iga tunni kaupa (`audioWarmT[tund]`). Vana lipp `audioWarm` tähendas ainult esimest tundi, uue tunni heli poleks muidu võrguta töötanud.
- Heli: `tools/keel_audio.py` tegi 9 lauset ja 33 sõna (14 TTS päringut, hääl Kore, transkriptsiooniga kontrollitud; wcda-09 tehti teist korda, esimene kõlas „bull"). Windowsi Python 3.14-l pole `requests`-i — käivita `uv run --no-project --with requests python keel_audio.py`.
- `sw.js` VERSION tõstetud.
- Testid: `node keel/lause.test.js` (110), `tools/test_keel.py` (uus osa: uus kasutaja saab uusima tunni, vana on valitav, kolm ringi läbi, kõik viis sammu), `tools/test_keel_ekraan.py` (kooli raja lausete arv tuleb uusimast tunnist), homoglüüfide skann PUHAS.

## Kontrollimata

- Sõna „read" heli: transkriptsioon ei erista hääldust „riid" ja „red". Kuula üle (`keel/audio/s/read.mp3`), lauses „to read".
- Fable soovitas sulgudes märke („(tüdruk)", „(poiss)") näidata väiksemalt ja hallilt. Seda ei tehtud — märge on tavalise tekstina.

## Järgmine samm

Merge, siis Mia telefonis: Keel → Kooli laused → kiip „We can do anything".
