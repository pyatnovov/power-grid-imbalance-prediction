# BP-Piatnytskyi

Plan practickej castí BP:
1. Zber dat ENTSOE API(Generation per type,Total Load,System Imbalance Data)
2. Data understanding (EDA, vizualizácia, korelácie, feature importance)
3. Data preprocessing (odstránenie outlierov, doplnenie chýbajúcich hodnôt, feature engineering)
4. EDA (Distribution of Imbalance, Correlation Heatmap,Scatter Plot: Penetration vs. Imbalance,Analysis of “Extreme Week” (Time Series Zoom-in))
 - Analýza distribúcie cieľovej premennej ukazuje, že nemecký energetický systém je vysoko stabilný v 95 % prípadov (priemerná chyba 78,3 MW). Hlavnou hrozbou však sú zriedkavé extrémne odchýlky (dlhý chvost), ktoré presahujú 208 MW a môžu dosiahnuť 515 MW. Keďže klasická štatistika sa zameriava na priemerné hodnoty, tieto extrémy „ignoruje“. Náš prediktívny model (Random Forest) bude zameraný na predpovedanie týchto kritických 5 % prípadov.

 - Graf kačacej krivky z júla 2023 ilustruje bezprecedentné zaťaženie siete v dôsledku solárnej výroby. Počas dňa klesá čisté zaťaženie na 26,9 GW, ale vo večerných hodinách (po 17:00) rýchlo stúpa na 49 GW. Prevádzkovatelia sú nútení kompenzovať deficit viac ako 22 000 MW vo veľmi krátkom časovom období. Táto obrovská rýchlosť zmeny (Ramp Rate) je kľúčovým destabilizujúcim faktorom, čo vysvetľuje zahrnutie tejto metriky do nášho modelu strojového učenia (ML).

 -Scatter Plot: Penetration vs. Imbalance :
 🔎 Kľúčové pozorovania

    Veľmi slabá pozitívna korelácia

    Červená bodkovaná trendová čiara má mierne stúpajúci sklon.

    To znamená, že so zvyšujúcou sa penetráciou obnoviteľných zdrojov energie (OZE) sa priemerná úroveň nerovnováhy mierne zvyšuje.

    Sklon je však veľmi malý - vzťah je slabý.

    Veľký rozptyl bodov

    Dáta sú vysoko vertikálne rozptýlené na akejkoľvek úrovni penetrácie.

    Pri rovnakom % OZE sa nerovnováha môže pohybovať od takmer 0 do 300+ MW.

    To naznačuje prítomnosť ďalších významných faktorov, ktoré ovplyvňujú nerovnováhu.

    Chýbajúca jasná nelineárna štruktúra

    Neexistujú žiadne známky exponenciálneho alebo prudko rastúceho efektu.

    Ani pri vysokých hodnotách (> 100 %) nedochádza k systematickému explozívnemu rastu nerovnováhy.

    Prítomnosť emisií

    Existujú izolované extrémne hodnoty (> 400–500 MW).

Netvoria trend, ale môžu ovplyvniť regresný odhad.
5. Modelovanie (Napr. Regresia,RandomForest,XGBoost  ( atributi na ucenie : OZE penetration ,Total Load, Absolute Imbalance,OZE_Ramp,Hour,Month,DayOfWeek)) 
6. Vyhodnotenie modelu (MAE, RMSE, R2)
 - Napady pre zlepšenie modelu: 
    - pridať ekonomické faktory(Day-Ahead Market)
    - zahrnúť meteorologické dáta (teplota, vietor, slnečné žiarenie) (Rozdiel medzi Solar_Forecast a Solar_Actual)
    - Zmena typu problému (klasifikácia namiesto regresie)
    - Imbalance_1h_ago ,Imbalance_24h_ago 

    - 
7. Interpretácia výsledkov (Feature importance,Partial Dependence Plot)
8. Záver a odporúčania (zhrnutie zistení, návrhy na zlepšenie modelu, možné aplikácie v praxi)


Popis Atributov:

Total_Generation_MW - Celková skutočná výroba elektrickej energie v megawattoch (MW) v danom časovom okamihu. Agreguje všetky konvenčné aj obnoviteľné zdroje v systéme.

Actual_load_MW - Skutočná spotreba (zaťaženie) elektrickej energie v celej nemeckej sústave v MW.

Total_Import_MW - Sumárny import elektrickej energie do Nemecka v MW z prepojených okolitých krajín (DK, NL, PL, AT, CH, CZ, FR, BE, NO, SE).

Total_Export_MW - Sumárny export elektrickej energie z Nemecka v MW do prepojených okolitých krajín.

Net_Position_MW - Čistá výkonová pozícia (súčet exportu mínus súčet importu) v MW. Kladná hodnota (+) znamená, že Nemecko je čistým exportérom energie. Záporná hodnota (-) indikuje, že Nemecko energiu importuje na pokrytie svojho deficitu.

🎯 Cieľová premenná (Target)
Imbalance - Systémová odchýlka (nerovnováha) v MW, vypočítaná na základe fundamentálnej rovnice: (Generácia + Import) - (Spotreba + Export). Predstavuje rozdiel medzi fyzickým prítokom a odtokom energie v sieti. Kladná hodnota znamená prebytok výkonu v sieti (dlhý systém), záporná hodnota znamená nedostatok výkonu (krátky systém). Toto je hlavná premenná, ktorú sa model snaží predikovať.


Total_RES_Generation_MW - Celková skutočná výroba z obnoviteľných zdrojov energie v MW. Zahŕňa veternú, slnečnú, geotermálnu energiu, biomasu a prietočné vodné elektrárne.

Actual_Solar_MW - Skutočná výroba elektrickej energie zo solárnych (fotovoltických) elektrární v MW.

Actual_Wind_MW - Celková skutočná výroba z veterných elektrární v MW (agregácia pevninských 'Onshore' a morských 'Offshore' parkov).


Forecasted_Load_MW - Plánovaná (predikovaná) spotreba elektrickej energie pre danú hodinu, stanovená deň vopred prevádzkovateľom sústavy (TSO).

Forecast_Solar_MW - Predikovaná výroba zo solárnych elektrární v MW stanovená deň vopred (Day-Ahead).

Forecast_Wind_MW - Predikovaná výroba z veterných elektrární v MW (Onshore + Offshore) stanovená deň vopred (Day-Ahead).


# Feauture enginering

Systémové indikátory a dynamika (Na základe predikcií)
Tieto metriky popisujú očakávaný stav siete a jej fyzikálnu zraniteľnosť.

Forecast_Total_RES_MW - Sumárna predikovaná výroba z nestabilných obnoviteľných zdrojov (Slnko + Vietor) v MW.

Expected_RES_Penetration - Očakávaná penetrácia OZE, vypočítaná ako podiel Forecast_Total_RES_MW voči Forecasted_Load_MW. Tento bezrozmerný parameter slúži pre model ako kľúčový indikátor (proxy) zotrvačnosti siete (System Inertia). Vysoká penetrácia znamená nízku zotrvačnosť a vyššiu náchylnosť siete na extrémne odchýlky.

Forecast_Residual_Load_MW - Očakávané zvyškové zaťaženie (Forecasted_Load_MW mínus Forecast_Total_RES_MW). Predstavuje objem výkonu, ktorý musia dodať konvenčné, dispečersky riaditeľné elektrárne (plyn, uhlie, jadro).

Forecast_Residual_Load_Ramp - Medzihodinová zmena (rampa) očakávaného zvyškového zaťaženia. Zachytáva rýchlosť, akou musia konvenčné zdroje nabiehať alebo odstavovať svoj výkon (indikátor tzv. Duck Curve efektu).



Autoregresné premenné a "Pamäť" systému (Lags & Rolling Windows)
Stav elektrizačnej sústavy má silnú zotrvačnosť. Tieto premenné hovoria modelu, čo sa v sieti dialo v predchádzajúcich hodinách.

Imbalance_lag_1h, Imbalance_lag_2h - Skutočná systémová odchýlka posunutá o 1 a 2 hodiny do minulosti. Slúži na zachytenie aktuálneho "stresu" v sieti (ak bol systém v deficite pred hodinou, pravdepodobne sa to nevyriešilo okamžite).

Imbalance_lag_24h - Systémová odchýlka posunutá o 24 hodín (rovnaký čas včera). Zachytáva denné vzorce správania trhu.

Net_Forecast_Error_lag_1h, Net_Forecast_Error_lag_2h - Čistá chyba predikcie v predchádzajúcich hodinách (Chyba predikcie spotreby mínus Chyba predikcie OZE). Modelu to hovorí, či sa meteorologické modely v danej chvíli mýlia a akým smerom.

Imbalance_rolling_mean_3h - Kĺzavý priemer odchýlky za posledné 3 hodiny. Vyhladzuje krátkodobý šum a ukazuje jasný trend.

Imbalance_rolling_std_3h - Smerodajná odchýlka (volatilita) systému za posledné 3 hodiny. Kritický indikátor nervozity siete: ak odchýlka prudko oscilovala, regulačné rezervy TSO môžu byť vyčerpané.





Časové a cyklické premenné (Temporal Features)
Zabezpečujú, aby algoritmus chápal prirodzenú sezónnosť ľudského správania a počasia.

DayOfWeek - Deň v týždni (0 = Pondelok, 6 = Nedeľa). Umožňuje odlíšiť pracovné dni od víkendov, kedy priemysel mení svoje odberové diagramy.

Hour_sin, Hour_cos - Goniometrická (kruhová) transformácia hodiny v dni. Vďaka tomuto prepočtu model matematicky chápe, že hodina 23:00 a 00:00 sú priamo susediace časy.

Month_sin, Month_cos - Goniometrická transformácia mesiaca v roku. Modelu pomáha zachytiť striedanie ročných období (leto vs. zima), čo priamo ovplyvňuje výkon solárnych a veterných elektrární.