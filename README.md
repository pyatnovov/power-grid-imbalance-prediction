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

