- Harmonogram zadań - [dokumentacja](https://dok.enova365.pl/Topic/6318)
- Harmonogram zadań - [pytania](https://dok.enova365.pl/FAQ/17798)

Instrukcje do harmonogramu zadań ciągle piszą o *Narzędzia / Opcje / Workflow*. Ciekawe, jak tam wejść, jak nie ma się licencji na Workflow? Czyli dokumentacja nie na wiele się zda. Trudno znaleźć jakieś obejście. Harmonogram automatyczny trzeba podpiąć pod jakieś zadanie, choćby fikcyjne. Więc nie wystarczy w podglądzie tabel zrobić nowy rekord `ScheduleDefinition`, bo taki obiekt nie jest podpięty pod żadne zadanie (`Host` == null).

Zadanie utworzone przy użyciu menu Workflow jest zadaniem typu globalnego (na tabeli `CfgNodes`). Jeżeli ręcznie tworzymy zadanie, to jest ono typu *Przypomnienie*. Nawet jak w środku wybrać definicję zadania systemowego, to i tak nie da się wybrać akcji automatycznej. Akcja automatyczna pochodzi z definicji zadania. A gdyby tak akcję automatyczną zdefiniować w *Przypomnieniu*?

Akcję automatyczną tworzymy w *Inne metody*, z atrybutem `[AutoAction("Nazwa naszej akcji")]`. Ale to już jest napisane w standardowej dokumentacji. Pamiętajmy też zawsze o **aktywowaniu** harmonogramu.