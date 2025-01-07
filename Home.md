# Markdown-kieli
Markdown-kielen avulla voidaan luoda dokumentteja, jotka sisältävät tekstejä, kuvia ja hyperlinkkejä. Muotoilu perustuu yksinkertaisiin muotoilumerkkeihin, eli tageihin. Kielen avulla tehtyjä dokumentteja voi upottaa **Web-sivuille**. Myös suosittu ilmainen muistiinpanosovellus **Obsidian** perustuu Markdown-kieleen. 

![chrome_26MnLVd847](https://github.com/user-attachments/assets/c6f7e539-7240-4aa0-96c1-c64e23d64844)

_Obsidian perustuu myös Markdown-kieleen._

## Obsidianin lataaminen
Obsidian on ilmainen kotikäyttäjille ja voittoa tavoittelemattomien organisaatioiden jäsenille. Sen voi ladata [täältä](https://obsidian.md/).

## Powershell-oikeudet
Jotta voi käyttää Visual Studio Codessa virtuaaliympäristöjä, tarvitset oikeudet **PowerShell**-skriptien suorittamiseen. Se tehdään PowerShell -ikkunassa komennolla: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`.

## Koodilohkot
Koodilohkolle ei ole valmista painiketta. Koodilohko alkaa kolmella _backtick_-merkillä ja päättyy kolmeen _backtick_-merkkiin. Alkumerkkien perään voi kirjoittaa ohjelmointikielen nimen: 

```python
print('Hippopotamus')
```
| Sarakeotsikko 1 | Sarakeotsikko 2 |
|---|---|
Arvo 1 | Arvo 2
Arvo A | Arvo B

## HTML-tagit
Markdown-koodin joukkoon voi myös kirjoittaa **HTML-koodia (Hyper Text Markup Language).**
Githubissa normaalit Markdown-kielen ylä- ja alaindeksit eivät toimi, vaan ne pitää korvata HTML-tageilla, esim.:

Huoneen pinta-ala on 25 m<sup>2</sup>.

H<sub>2</sub>O on veden kemiallinen kaava.

> :bulb: Kätevä tapa tuottaa koodia on varastaa se kaverilta tai pistää Github Copilot varastamaan se. Näin saa tehdä!


