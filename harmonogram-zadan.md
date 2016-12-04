- Harmonogram zadań - [dokumentacja](https://dok.enova365.pl/Topic/6318)
- Harmonogram zadań - [pytania](https://dok.enova365.pl/FAQ/17798)

##Uruchamianie bez licencji Workflow##

Instrukcje do harmonogramu zadań ciągle piszą o *Narzędzia / Opcje / Workflow*. Ciekawe, jak tam wejść, jak nie ma się licencji na Workflow? Czyli dokumentacja nie na wiele się zda. Trudno znaleźć jakieś obejście. Harmonogram automatyczny trzeba podpiąć pod jakieś zadanie, choćby fikcyjne. Więc nie wystarczy w podglądzie tabel zrobić nowy rekord `ScheduleDefinition`, bo taki obiekt nie jest podpięty pod żadne zadanie (`Host` == null).

Zadanie utworzone przy użyciu menu Workflow jest zadaniem typu globalnego (na tabeli `CfgNodes`). Jeżeli ręcznie tworzymy zadanie, to jest ono typu *Przypomnienie*. Nawet jak w środku wybrać definicję zadania systemowego, to i tak nie da się wybrać akcji automatycznej. Akcja automatyczna pochodzi z definicji zadania. A gdyby tak akcję automatyczną zdefiniować w *Przypomnieniu*? Nie da się, tego typa w ogóle nie można edytować.

No to może takie obejście? **Tworzymy jakiegoś taska uruchamianego z menu**, usuwamy wyzwalacz. Odpalamy taska ręcznie spod kontrahenta, a potem zmieniamy jego definicję na automatyczny. *Task definition* jest już obezwładniony, ale spłodził dziecko - obiekt typu *Task*. A ten obiekt może mieć zdefiniowaną akcję automatyczną. To wydaje się działać.

Akcję automatyczną tworzymy w *Inne metody*, z atrybutem `[AutoAction("Nazwa naszej akcji")]`. Ale to już jest napisane w standardowej dokumentacji. Pamiętajmy też zawsze o **aktywowaniu** harmonogramu.

##Logowanie##

W `Web.config` w katalogu `SonetaServer` ustawiamy `eventlog` na 1. Dzięki temu możemy co nieco podejrzeć w *Podglądzie zdarzeń*. Np. pełne stacktrace'y z wyjątków. Filtr na *Źródło* o nazwie *enova*.

- Pisanie do konsoli - widać pomiędzy komunikatami w konsoli soneta serwera. Nie widzę w podglądzie zdarzeń.
- `new Log("bonsoft")` - konsola serwera podaje, że log utworzony (`c`), ale nie umiem go odczytać.
- `Trace.WriteLine` - nie widać efektu.
- `Session.ChangeInfos.Add(null, ChangeInfoType.User, "small info", "big\nbig data");` - to wydaje się jedyną sensowną opcją logowania. W poglądzie tabel *Business / ChangeInfos* widać to jako typ *Inne*.
