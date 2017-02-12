`RaportESP` zawiera `Zaplaty`. `RaportESP` może zawierać również `DokKasowy`, powiązany z `Zaplatą`.

`Platnosc` może być przy fakturze, zapłacie, rozliczeniu zaliczki. Zawsze wiąże się z `IDokumentPlatny` (patrz `Soneta.Kasa.PlatnoscRow`.

`Platnosc` ma `Rozrachunki` (`RozrachunekIdx`). Rozrachunek może być typu Należność, Zobowiązanie, Wpłata, Wypłata. Płatność ma chyba 0-1 rozrachunków, ale nie wiem od czego to zależy. 

`Soneta.Ksiega.RozliczenieKS` to chyba rozliczenie księgowe, akurat widzę, że w jednej bazie jest pusto.

`RozliczenieSP` - wygląda na faktyczne rozliczenie 2 dokumentów `Dokument` i `Zaplata`, oba typu `IRozliczalny`. Jak się ogląda instancje typów dla `Dokument`, to wychodzi `Soneta.Kasa.Naleznosc` i `Zobowiazanie`, czyli `Soneta.Kasa.Platnosc`.
