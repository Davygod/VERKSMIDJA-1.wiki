## Welcome to the VERKSMIDJA-1 wiki!
Davygod
# Verkefni 3 (20%)
* [3.1 Arduino hulstur (Tinkercad)](https://www.tinkercad.com/things/5kLJ5toJj1g-super-krunk-jaagub/edit)
* [Mynd1](https://github.com/Davygod/VERKSMIDJA-1/blob/master/20191115_112033.jpg)
* [Mynd2](https://github.com/Davygod/VERKSMIDJA-1/blob/master/20191115_112039.jpg)
* [3.2 Geymslukassi (Inkscape)](https://github.com/Davygod/Verk1/blob/master/drawing.svg)
* [Mynd1](https://github.com/Davygod/VERKSMIDJA-1/blob/master/20191115_110305.jpg)
* [Mynd2](https://github.com/Davygod/VERKSMIDJA-1/blob/master/20191115_110326.jpg)
# Verkefni 4 (5%)
Gerðu eftirfarandi e. tutorials og svaraðu spurningunum.
4.1 Vélbúnaður og blink: Ladyada´s lesson 0, 1 og 2
https://learn.adafruit.com/series/ladyadas-learn-arduino

4.2 LEDs (blink og brauðbretti)
https://learn.adafruit.com/adafruit-arduino-lesson-2-leds/overview

4.3 RGB LEDs
https://learn.adafruit.com/adafruit-arduino-lesson-3-rgb-leds

Skoðaðu einnig:

TinkerCad Projects: Fading LED With Analog Output
TinkerCad Projects: RGB LED Color Mixing
Spurningar:

[1. Hvað er þetta á Arduino og hlutverk þess?](https://github.com/Davygod/VERKSMIDJA-1/blob/master/Arduino.png)


[2. Að hvaða leyti er gagnapinni 13 sérstakur í Arduino Uno?]

[3. Hver er munurinn á digtial og analog input pinnum?]

[4. Hjá sumum digital pinnum er tilda merki (~) fyrir PWM. Hvað er e. Pulse Width Modulation (PWM) og fyrir hvað er það notað?]
Námsmat og skil
Gefið er fullt fyrir rétt svör og lausnir, hálft ef ábótavant. Skilaðu á Innu vefslóð á GitHub Repository Wiki sem inniheldur:

svör við spurningum
[Svar 1: Þetta er 5V aflgjafi og hann er skipulögð framleiðsla frá spennubúnaðinum um Arduino Uno. Þessi kraftur kemur annað hvort frá USB eða DC inntakstengi. Þetta er gefið í 5V spennubúnað um borð. Útgangurinn frá þrýstijafnaranum er tengdur við þennan pinna.]

[Svar 2: Hann er notaður af optiboot hleðslutækinu.]

[Svar 3: Munurinn er sá að digital pinninn er aðeins fær um að greina hvort það er spenna til staðar á pinna eða ekki, meðan output pinninn er tengdur við innri Analog to Digital Converter (ADC) og getur mælt raunverulega spennu á pinnanum.]

[Svar 4: PWM merki er stafræna fermetrabylgja, þar sem tíðnin er stöðug, en það brot af þeim tíma sem merkið er á (vaktunarferlið eða duty cycle) er hægt að breyta á milli 0 og 100%.]

Tenglar á myndbönd sem sýna Arduino, brauðbretti, íhluti og kóða í keyrslu í verkefnum 4.2 og 4.3
Tenglar á kóðaskrárnar í e. repository.
* [Myndband](https://photos.app.goo.gl/XcNrnsHSGganqoBB6)
# Verkefni 5
* [5.1 Pushbutton (Digital Input)
     i. Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)?
     ii. Afhverju þarf pinni 2 að vera tengdur við jörð?
     iii. Breyttu kóðanum þannig að með að ýta á takkann þá er slökkt á LED ljósi sem myndi annars lýsa stöðugt.]
* [Svar 5.1 i: Það mun loga stanslaust á perunni þar sem kóðinn er stilltur á HIGH]
* [Svar 5.1 ii: Til þess að hann fái örugglega LOW]
* [Svar 5.1 iii: Smellið til að sjá](https://www.tinkercad.com/things/j6MHwt9RYlf-pushbutton-digital-input/editel?collectionid=OMOZACHJ9IR8LRE&lessonid=EJ04BAKJFSIZYJU&projectid=OMOZACHJ9IR8LRE#/lesson-viewer)
* [5.2 Potentiometer (Analog Input)
     i. Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
     ii. Hvað gerist ef við tengjum digital skynjara við analog pinna?]
* [Svar 5.2 i: ADC virkar með því að hækka/lækka spennu í eftirfarandi pinna eftir hversu hátt/lágt er stillt]
* [Svar 5.2 ii: Við fáum tvö gildi, annaðhvort 5V eða 0V]
* [5.3 Using the Serial Monitor
     i. Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?]
* [Svar 5.3 i: 'Baud' stendur fyrir hraða í merkjasendingu, en þar sem þetta snýst um Arduino stendur það fyrir bita á sekúndu, þannig að 9600 baud í Serial.begin(9600) er 9600 bitar á sekúndu. Ef breytt verður magninu í Serial.begin breytist sama magnið af bitum á sekúndu.]
* [5.4 Photorestistor (Analog Input) 
     i. Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255

analogWrite(9, map(sensorValue, 0, 1023, 0, 255));]
* [Svar 5.4 i: Til þess stjórna magninu af bilinu sem fer í pinnann.]

* [5.5 Ultrasonic Distance Sensor Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.
     i. Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);](https://www.tinkercad.com/things/5USy33ZuozJ-ultrasonic-distance-sensor/editel?collectionid=OMOZACHJ9IR8LRE&lessonid=EAYGNT8JL6UYXE2&projectid=OMOZACHJ9IR8LRE#/lesson-viewer)
* [svar 5.5 i: 'Timeout' er valskipun sem keyrir púlsinn eftir innsettri míkrósekúndu og sjálfgefna skipunin fyrir hana er ein míkrósekúnda.]
* [Heimild 5.5](https://www.google.com/search?q=what+is+duty+cycle+and+how+is+it+linked+to+frequency&oq=what+is+duty+cycle+and+how+is+it+linked+to+frequency&aqs=chrome..69i57j33.15733j0j7&sourceid=chrome&ie=UTF-8)
* [5.6 Project 5: Mood Cue (server motor) 
     i. Hvers vegna þarf að nota rafþéttir (e. capacitor) og hvað ber að varast við notkun þeirra?
     ii. Afhverju snýst servo motor venjulega aðeins í hálfhring (180 gráður) en ekki í heilan hring (360 gráður)?]
* [Svar 5.6 i: Rafþéttir virka sem höggdeyfir fyrir straum og þeir geta verið hættulegir ef þeir geyma annaðhvort háspennu eða mikið magn af orku sem hægt er að losa á mjög stuttum tíma.]
* [Svar 5.6 ii: Vegna þess að kerfið sem hann er að vinna með snýst aðallega um að breyta snúningshreyfingu í línulega hreyfingu minna en 180 gráður til þess að kortleggja staðsetningu púlsbreiddar.]
* [Heimild 5.6](https://electronics.stackexchange.com/questions/175431/using-a-capacitor-to-properly-power-a-servo)
* [5.7 Project 6: Light Theremin (hátalari og ljósviðnám)
     i. Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)?
     ii. Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert.]
* [Svar 5.7 i: Verkhlutfall lýsir þeim tíma sem merki er í HIGH og tíðnin ákvarðar hversu hratt PMW (púlsbreiddarmótun) lýkur hringrás]
* [Svar 5.7 ii: Hertz (Hz) merkir lotur á sekúndu þ.e.a.s. hversu margir snúningar verða á sekúndu.]