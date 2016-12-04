- Harmonogram zadań - [dokumentacja](https://dok.enova365.pl/Topic/6318)
- Harmonogram zadań - [pytania](https://dok.enova365.pl/FAQ/17798)
- [Od czego zależy stan tasków](https://dok.enova365.pl/FAQ/26681) - opisane m.in `IsRealised()`.

Nigdzie nie znalazłem dokumentacji okna *Definicja zadania*. Co się dowiedziałem sam:

- *Ogólne / Widoczne na liście* w definicji zadania - potrzebne, żeby pojawiło się w terminarzu. Angielska nazwa jest lepsza: `IsVisibleInScheduler`.
- Terminarz ręcznie można wywołać tylko dla operatora, który ma opcję *CRM* / *Wyświetlaj przypominacz*.
- *Ustawienia / Akcja* - jeżeli ma być w menu, to musi być *W menu* (`ActionRunAt` == `InMenu`). Wcale nie musi być wybrane *Widoczne na liście* - to co innego. A czy będzie na liście obiektów? Nie wiadomo, zależy od okna. W kontrahentach, DokHandlowe, Towary - nie udało mi się. Na pewno jest widoczne w menu czynności po otwarciu obiektu.

    Funkcja, która jest faktycznie wywoływana to `IsVisibleInMenu(GuidedRow)`, a nie `IsVisibleInMenu()`.

    Akcja typu menu i tak ma domyślnie wyzwalacz i jest wywoływana przy zapisie danych.

###Akcja wywoływana przy zapisie, typu *Action*###

- *Usuń przy realizacji* - Zawsze
- *Warunek aktywności* - True (`IsEnabled`)
- *Algorytm* - Tak
- *Akcja* - Automatyczna
- *Akcja*:

        public override void Action() {
          Task.Status = TaskStatus.Realised;
        }

- Jeżeli nie chcemy, by akcja wykonywała się automatycznie, to można usunąć jej wyzwalacz. I tak łatwo go odtworzyć.

W oknie *Podgląd tabel / Business / Task* można sprawdzić, czy nam się taski nie odkładają. W razie czego ustawić w definicji zadania, żeby usuwał przy realizacji i ręcznie zmienić `Progress`.