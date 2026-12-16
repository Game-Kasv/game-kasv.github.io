# Hádaj kto

Online hra pre 2 až 12 hráčov s postavami z Marvelu, DC, anime, Simpsonovcov, Harryho Pottera, Star Wars, Pána prsteňov, Stranger Things a Breaking Bad. Jeden hráč si tajne vyberie postavu, ostatní sa pýtajú v chate a tipujú. Kto uhádne, vyberá ďalšiu.

Hra: https://patriksporikpolytechnicka-rgb.github.io/hadaj-kto/

Celá hra je v súbore `index.html`. Hráči sa spájajú priamo cez [PeerJS](https://peerjs.com) (licencia MIT). Keď to sieť nedovolí, správy idú šifrovane cez verejné MQTT servery HiveMQ a EMQX. Hostiteľ musí mať hru otvorenú.

Neoficiálny fanúšikovský projekt, nie je spojený s Marvelom, DC ani tvorcami anime.

## Typy hry

- **Hádaj kto**: jeden vyberie postavu, ostatní sa pýtajú a tipujú.
- **Podvodník** (aspoň 3 hráči): všetci okrem jedného dostanú tú istú postavu, každý povie jedno slovo a hlasuje sa, kto blafuje.
- **Kto som ja?** (aspoň 2): každý má postavu, ktorú nevidí, a pýta sa, kým neuhádne, kto je.
- **Kto z nás?** (aspoň 3): tajné hlasovanie o otázkach.
- **Draft tímov** (aspoň 3): každý si vyberie 3 alebo 5 postáv a hlasuje sa, čí tím by vyhral.
