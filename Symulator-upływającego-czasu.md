> Symulator upływającego czasu. Ze względu nadługie stałe czasowe modelowanych obiektów oraz pracę w trybie symulacyjnym na wielu komputerach niezbędne jest posiadanie źródła określającego wspólny czas symulacyjny dla wszystkich stanowisk. Upływ  czasu  dla  potrzeb  symulacji  będzie  szybszy  w  stosunku do   czasu astronomicznego. Celem zadania jest zaimplementowanie serwera SNTP/NTP(Simple Network  Time  Protocol/  Network  Time  Protocol) stanowiącego wzorzec czasu dla wszystkich stanowisk. Udostępnione zostaną biblioteki umożliwiające odczyt stempli czasowych.

***
Format SNTP za https://tools.ietf.org/html/rfc4330

                     1                   2                   3
       0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9  0  1
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |LI | VN  |Mode |    Stratum    |     Poll      |   Precision    |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                          Root  Delay                           |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                       Root  Dispersion                         |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                     Reference Identifier                       |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                                                                |
      |                    Reference Timestamp (64)                    |
      |                                                                |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                                                                |
      |                    Originate Timestamp (64)                    |
      |                                                                |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                                                                |
      |                     Receive Timestamp (64)                     |
      |                                                                |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                                                                |
      |                     Transmit Timestamp (64)                    |
      |                                                                |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                 Key Identifier (optional) (32)                 |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |                                                                |
      |                                                                |
      |                 Message Digest (optional) (128)                |
      |                                                                |
      |                                                                |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+


***

Wstępnie mamy udostępniać przyspieszony wzorzec czasu dla pozostałych stanowisk. Zadanie narzuca metodę: ma to być serwer SNTP. W związku z moduł będzie udostępniał wzorzec czasu za pomocą protokołu SNTP. Do realizacji zadania proponuję język C++. Należy wspólnie ustalić jaki wspóczynnik przyspieszenia będzie odpowiedni. Serwer może funkcjonować w trybie broadcast albo unicast (do ustalenia który będzie lepszy/wygodniejszy).


***

### Do skonsultowania z prowadzącym
* Do odczytu po stronie klienta ma być udostępniona biblioteka - nie wiadomo w jakim języku programowania będzię ją można wykorzystać
* Czy przy realizacji zadania można wykorzystywać tylko "gołe" sockety, czy można użyć jakieś biblioteki dostarczającej przyjemniejsze API.
