# Markdown-kieli
**Markdown** on sivunkuvauskieli, jolla tuotetaan erilaisisa dokumentteja. Useimmat nykyaikaiset Web-palvelut tukevat **html**:n lisäksi myös `.md`tiedostoja

## Koodikatkelmat
Koodikatkelmille eli snippeteille on oma merkintä, jota ei löydy painikkeista. Se tehdään kolmella `-merkillä.

```python
def on_button_pressed_a():
    global vauhti, temp_x, peli_päällä, taso
    vauhti += -200
    temp_x = x
    if taso == 1:
        led.plot(temp_x, 1)
        basic.pause(100)
        led.unplot(temp_x, 1)
        led.plot(temp_x, 2)
        basic.pause(100)
        led.unplot(temp_x, 2)
        led.plot(temp_x, 3)
        basic.pause(100)
        led.unplot(temp_x, 3)
        led.plot(temp_x, 4)
    if taso == 2:
        led.plot(temp_x, 1)
        basic.pause(100)
        led.unplot(temp_x, 1)
        led.plot(temp_x, 2)
        basic.pause(100)
        led.unplot(temp_x, 2)
        led.plot(temp_x, 3)
        if False == led.point(temp_x, 4):
            peli_päällä = 0
            for index in range(4):
                basic.show_leds("""
                    # # # # #
                    # # # # #
                    # # # # #
                    # # # # #
                    # # # # #
                    """)
                basic.pause(200)
    if taso == 3:
        led.plot(temp_x, 1)
        basic.pause(100)
        led.unplot(temp_x, 1)
        led.plot(temp_x, 2)
        if False == led.point(temp_x, 3):
            peli_päällä = 0
            for index2 in range(4):
                basic.show_leds("""
                    # # # # #
                    # # # # #
                    # # # # #
                    # # # # #
                    # # # # #
                    """)
                basic.pause(200)
    if taso == 4:
        led.plot(temp_x, 1)
        peli_päällä = 0
        if False == led.point(temp_x, 2):
            for index3 in range(4):
                basic.show_leds("""
                    # # # # #
                    # # # # #
                    # # # # #
                    # # # # #
                    # # # # #
                    """)
                basic.pause(200)
        else:
            basic.pause(200)
            for index4 in range(4):
                basic.show_icon(IconNames.HEART)
                basic.pause(200)
    taso += 1
input.on_button_pressed(Button.A, on_button_pressed_a)

def on_button_pressed_b():
    global peli_päällä, temp_x, x, vauhti, y, taso
    peli_päällä = 0
    temp_x = 0
    x = 0
    vauhti = 850
    y = 1
    taso = 1
    for index5 in range(10):
        basic.show_leds("""
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            """)
        basic.pause(200)
    peli_päällä = 1
    basic.show_string("Go!")
input.on_button_pressed(Button.B, on_button_pressed_b)

taso = 0
y = 0
vauhti = 0
x = 0
temp_x = 0
peli_päällä = 0
peli_päällä = 0
temp_x = 0
x = 0
vauhti = 850
y = 1
taso = 1
peli_päällä = 1
basic.show_string("Go!")

def on_forever():
    global x
    while peli_päällä == 1:
        for index6 in range(4):
            x += 1
            led.unplot(x - 1, 0)
            led.unplot(x + 1, 0)
            led.plot(x, 0)
            basic.pause(vauhti)
        for index7 in range(4):
            x += -1
            led.unplot(x - 1, 0)
            led.unplot(x + 1, 0)
            led.plot(x, 0)
            basic.pause(vauhti)
basic.forever(on_forever)

```

## Taulukot ##
Taulukot luodaan pystyviivojen `|` ja tavuviivojen `-` avulla.
| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki.
Backspace | Askelpalautin | Poistaa kirjaimen kursorin vasemmalta puolelta.
Delete | Korjaus | Poistaa kirjaimen kursorin oikealta puolelta.
Space(bar) | Välilyönti | Tyhjä väli tai pelkkä aksenttimerkki.
Tabulator (tab) | Sarkausnäppäin (sarkain) | Tyhjää, esim 4 väliä.
Tilde |Tilde, nasaali, liudentuma | `~`-merkki.
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | ```-merkki. Markdown: koodin alku ja loppu.
Tick | Accent equ | `´`-merkki
Slash | Kauttaviiva | `/`-merkki.
Backslash | Kenoviiva | `\`-merkki.
Control (Ctrl) | Komentonäppäin | Käytetään muiden näppäinten kanssa niiden vaihtoehtoisten ominaisuuksien käyttämiseksi
Alternative (Alt) | 

| Englanti | Suomi | Käyttötarkoitus |
|---|---|---| 
Parentheses (Bracket) | Sulkeet | `(` ja `)`-merkit. Käytetään lisähuomatuksiin ja täydennyksiin. Koodissa käytetään funktioiden nimeämiseen ja kutsumiseen. `Vaihto + 8` ja `Vaihto + 9`
Square bracket | Hakasulkeet | `[` ja `]`-merkit. Käytetään koodissa listojen luomiseen ja listojen osien kutsumiseen. `Komentonäppäin + Alt + 8` ja `Komentonäppäin + Alt + 9`
Curly bracket | Aaltosulkeet | `{` ja `}`-merkit. Käyetään koodissa kirjastojen luomiseen ja käyttämiseen. `Komentonäppäin + Alt + 7` ja `Komentonäppäin + Alt + 0`

> :warning: Githubin markdown ei tue ylä- ja alaindeksejä normaalilla tavalla, vaan joudumme käyttämään **html**-tageja niiden tekemiseen.

## Ala- ja yläindeksit
indeksiin tulevat kirjaimet ja numerot vaativat html-tagien käyttämistä.
Yläindeksi (superscript) saadaan aikaiseksi `<sup> indeksi </sup>` avulla. Alaindeksi (subscript) taas tehdään `<sub> indeksi </sub>` merkinnällä.
Esimerkiksi neliömetri on m<sup>2</sup> tai veden kemiallinen kaava H<sup>2</sup>O

![kuva](https://github.com/user-attachments/assets/74fa91ee-d4f7-4f4a-8ca7-c0c45bafd133)
![kuva](https://github.com/user-attachments/assets/3a864237-13a2-44bb-b5bf-097fe28db679)



