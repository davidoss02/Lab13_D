# PAwChO – Laboratorium 13+13D
Skriny z poleceniami oraz wynikiem ich działania zostały umieszczone w folderze "skriny".

serwer phpMyAdmin ma być dostępny na porcie 6001 i powinno być możliwe zalogowanie się do niego i założenie testowej bazy. Wobec tego proszę przemyśleć do której sieci powinien być dołączony i uzasadnić dlaczego.

phpMyAdmin powinien być i jest dołączony do obu sieci, ponieważ phpMyAdmin musi komunikować się z MySQL, który jest tylko w sieci backend. Musi być również dostępny z przeglądarki przez port 6001, aby ruch z sieci mógł do niego dotrzeć- stąd musi być też w frontendzie. Będąc tylko w backend- działałby, ale nie byłby dostępny z przeglądarki. Będąc tylko w frontend byłby dostępny z przeglądarki, ale nie łączyłby się z MySQL.


AD Skrin "usuniecie_dodanie_wolumenu"
Usunięcie starego wolumenu i stworzenie od nowa docker compose, ponieważ mysql startuje ze starego wolumenu i nie były zaktualizowane hasła na nowe secrets.