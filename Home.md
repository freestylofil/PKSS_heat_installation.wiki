Welcome to the PKSS_heat_installation wiki!


4. Model wymiennika ciepła

Moim wstępnym pomysłem jest napisanie modelu w pythonie przy użyciu SciPy do modelowania równań różniczkowych oraz socket do komunikacji po sieci. 
To, co mój model udostępni to wartości temperatur Tpm oraz Tzco. 
To, co potrzebuję od innych to:
* Czas symulacji od grupy z symulatorem
* Wartości Tzm oraz To od grupy z symulacją dostawcy energii (w wymaganiach 'To' występuje ale nie wiem w sumie po co)
* Wartość Fzm od grupy z symulacją dostawcy energii _albo_ grupy z regulatorem wymiennika (do dogadania)
* Wartości Tpco oraz Fzco (zagwozdka) - powiem szczerze, że nie bardzo wiem kto ma mi dostarczyć te wartości (Fzco ma być stałe?) - podejrzewam, że grupa z regulatorem wymiennika , ale to ta grupa musiałaby to wykalkulować na podstawie informacji od grup z budynkami? IMO do omówienia, może nawet na konsultacjach.