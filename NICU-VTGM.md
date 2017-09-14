# Voor Toediening Gereed Maken van medicatie infusen voor de NICU

Medicatie voorschriften voor de NICU worden door het afspraken systeem vertaald naar een VTGM (Voor toediening gereed maken) voorschrift. Dit geldt voor de medicatie voorschriften die door het systeem worden berekend. Vrije tekst medicatie voorschriften vallen hierbuiten.

Tot maximale 10 simultaan lopende medicatie voorschriften kunnen worden berkend door het systeem.

## Het maken van een berekend voorschrift voor continue lopende medicatie

Een continue lopend medicament bestaat uit de volgende onderdelen:
* De generieke stof naam
* De hoeveelheid van de stof in de oplossing (afhankelijk van de stof)
* De total hoeveelheid oplossing (altijd in ml)
* De naam van de oplossing indien het medicament is doorverdund
* De loopsnelheid van de total hoeveelheid oplossing (altijd in ml/uur)

Vanuit deze basis gegevens wordt door het systeem de volgende berekeningen gedaan:
1. Concentratie = Hoeveelheid stof / Totaal oplossing volume = stof eenheid / ml
2. Dosering afhankelijk van de stof / type medicament = concentratie * loopsnelheid / (indien van toepassing) gewicht (in Kg) = stof eenheid / kg / uur.
3. Afhankelijk van de stof wordt de dosering eenheid bepaald (stof eenheid / evt. kg / tijdeenheid).
4. Het systeem zoekt de correctie factor op om te komen van stof eenheid / kg / uur naar de gewenste dosering eenheid.
5. De dosering wordt met deze factor vermenigvuldigd en getoond aan het systemm.

Om een berekend voorschrift te maken dient de gebuiker de volgende stappen te doorlopen:

1. Via een uitklap lijst kan een medicament op generieke stof naam worden geselecteerd.
2. Het systeem zoekt voor de betreffende generiek op wat de standaar instellingen zijn, het totale oplosvolume, de oplosvloeistof, en de loopsnelheid.
3. De hoeveelheid van de generieke stof kan vervolgens in getal, door een teller of automatisch berekend worden bepaald. De resultante dosering wordt door het systeem berekend en wordt weergegeven.
