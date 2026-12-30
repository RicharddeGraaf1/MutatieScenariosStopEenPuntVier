1_initieel: 2022-01-01
 - ondertekend: 2021-12-10
 - bekendmaking: 2021-12-12 
2_wijziging: 2022-02-01 
 - ondertekend: 2021-12-14
 - bekendmaking 2021-12-16
3_inhaalbesluit: 2022-01-15 
 - ondertekend: 2022-01-02
 - bekendmaking: 2022-01-03

Er dienen bij het inhaalbesluit veel XPO's afgebroken te worden, omdat anders de volgorde van PUP verkeerd gaat.

1. initieel hoeven we niet te beschrijven.
2. wijziging hoeven we niet te beschrijven. 
3. inhaalbesluit 
3.1 publicatie-xpo’s: gmb niets bijzonders, dc publicatie ook niet
3.2 cvdr-en-cio-xpo's:
- (3.2.1) toekomstige xpo's afbreken
- (3.2.2) toevoegenexpressie xpo van nieuwe toestand inhaalbesluit klaar om te publiceren op datum JWV van inhaalbesluit  bevat consolidatie met toestand op datum JWV inhaalbesluit zonder einddatum, hierbij is het inhaalbesluit verwerkt
- (3.2.3) toevoegenexpressie xpo van toestand ingehaalde besluit klaar om te publiceren op datum JWV van ingehaalde besluit  bevat consolidatie met toestand op datum JWV ingehaalde besluit zonder einddatum, hierbij is de regelingversie in de inhoud vervangen door de regelingversie van het inhaalbesluit en het ingehaalde besluit is nogTeVerwerken
- (3.2.4) bijwerkenexpression xpo van toestand inhaalbesluit klaar om te publiceren op datum JWV van ingehaalde besluit  bevat consolidatie met toestand op datum JWV inhaalbesluit met einddatum, hierbij is het inhaalbesluit verwerkt
3.3 wti-xpo: bijwerkenwork wti met inhaalbesluit
3.4 cvdr-consolidaties --> 
- (3.4.2) nieuwe expressie zonder einddatum
- (3.4.3) 
- (3.4.4) 
3.5 ozon --> nieuwe toestand van inhaalbesluit, hierbij is het inhaalbesluit verwerkt en is er geen einddatum gezet
bestaande toestand van ingehaalde besluit, hierbij is het ingehaalde besluit nogTeVerwerken
de regelingversie ontstaan uit het inhaalbesluit staat in de inhoud

> In de vorm van 1.9.0 (`Toestand`) krijgt de toestand van het inhaalbesluit hier wel meteen een einddatum: de toestand van het ingehaalde besluit volgt er in hetzelfde bericht op. Alleen in de oude vorm (`BekendeToestand`) staat er geen einddatum. `verwerkt` en `nogTeVerwerken` wijzen naar regelingversies.

4. revisie
4.1 publicatie-xpo’s: niet van toepassing
4.2 cvdr-en-cio-xpo's:
- toekomstige xpo's afbreken
- toevoegenexpressie xpo van toestand ingehaalde besluit klaar om te publiceren op datum JWV van ingehaalde besluit  bevat consolidatie met toestand op datum JWV ingehaalde besluit zonder einddatum, hierbij is de regelingversie in de inhoud vervangen door de regelingversie van de revisie en het ingehaalde besluit is verwerkt
- bijwerkenexpression xpo van toestand inhaalbesluit klaar om te publiceren op datum JWV van ingehaalde besluit  bevat consolidatie met toestand op datum JWV inhaalbesluit met einddatum, hierbij is het inhaalbesluit verwerkt
4.3 wti-xpo: niet van toepassing 
4.4 cvdr-consolidaties: 
4.5 ozon: consolidatie xml met:
- bijgewerkte toestand van het inhaalbesluit, hierbij is het inhaalbesluit verwerkt en is er wel een einddatum gezet
- bijgewerkte toestand van ingehaalde besluit, hierbij is het ingehaalde besluit verwerkt
- de regelingversie ontstaan uit de revisie staat in de inhoud