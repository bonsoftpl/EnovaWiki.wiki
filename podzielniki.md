Podzielniki kosztów wymagają oprogramowania _Schematu podzielnika_. Najprościej skopiować to z gotowców enovy: https://dok.enova365.pl/Partners/17942

Trzeba uważać na nazwy podzielników, bo one są w tych przykładach zapisane na stałe.

## Podzielnik krok po kroku

1. Opcje / Podzielniki / Definicje podzielników. Nowy podzielnik, tabela ElemSlownikow. Generuj kod ograniczający listę (by wybrać jeden słownik). Zazwyczaj robi się podzielniki z wybieraniem elementow tabeli CentrumKosztow, wtedy ten krok nie jest potrzebny.
1. Schematy podziałowe / Nowy. Tabela DokEwidencja.
1. Na zakładce Kalkulator schematu wybieramy widocznść DokEwidencji i wpisujemy `return DokEwidencji.Dokument is Amortyzacja`.

Wychodzi coś takiego:

    public static class Schemat_mój {
    public static bool IsVisible(
      DokEwidencji DokEwidencji, 
      IParentZrodlaOpisuAnalitycznego Parent
    ) {
      return DokEwidencji.Dokument is Amortyzacja;
    }
    }

4. Nowy (Element schematu podziałowego). Klikamy Algorytm. Resztę już ustawia się kodem.
1. Wchodzimy w *Kod kalkulatora podzielnika*. Jak tylko przestawimy `IsEnable` na `true` i w `GetKluczeList` zwrócimy `new String[] { "aa" }` - schemat już działa. Można go do woli wywoływać skrótem klawiaturowym. Oczywiście jest on na razie nieprzydatny i nic nie generuje, ale otrzymujemy już komunikat: *Opisy zostały wygenerowane*. Można to powtarzać wielokrotnie i coś sobie logować. Opisy zaczną się zapisywać, gdy wypełnimy wszystkie pola, w tym Wymiar.
1. Pracujemy teraz nad metodą `GetKluczeList`. Powinna ona zwrócić tablicę (koniecznie Array) elementów typu `Soneta.Core.HistoriaPodzielnika.Koszt`, czyli tego co generuje `PodzielnikKosztow.Podziel(Date, decimal, int)`. Może zwrócić również tablicę naszej własnej klasy, zawierającej już spreparowane dane: symbol, wymiar itd.
1. Potem pracujemy nad *Kodem kalkulatora dla klucza*.

## Przykładowy kod podzielnika

    private class PodzElem
    	{
    		public string Symbol;
    		public string Konto;
    		public Decimal Kwota;
    		public string Opis;
    	}
    
    
    public class PodzielnikKalkulator_DokEwidencja : PodzielnikKalkulator {
    
    
    
    private List<PodzElem> ahpk;
    
    public
    PodzielnikKalkulator_DokEwidencja(IPodstawaWymiaruOpisuAnalitycznego
    Podstawa)
    	:base(Podstawa)
    {
    	ahpk = new List<PodzElem>();
    	bool bBlad = false;
    	var dokEwid = (SrodkiTrwaleEwidencja)Row;
    	var dok = (Amortyzacja)dokEwid.Dokument;
    	var srodki = new List<SrodekTrwaly>();
    	foreach (ObrotAmortyzacja poz in dok.Pozycje) {
    		var podz = poz.SrodekTrwaly.Podzielniki.OfType<PodzielnikKosztow>()
    		  .Where(p => p.Nazwa == "TypKup").FirstOrDefault();
    		if (podz == null) {
    		  new Log("bonsoft").WriteLine("Pozycja " + poz.SrodekTrwaly
    			  + " nie ma podzielnika kosztów TypKup");
    			bBlad = true;
    			continue;
    		}
    	  new Log("bonsoft").WriteLine("poz: " +
    poz.SrodekTrwaly.Podzielniki.GetRowType());
    		var podzielniki = podz.Podziel(dok.Data, poz.WartoscBilansowa.Value, 2);
    		foreach (HistoriaPodzielnika.Koszt hpk in podzielniki) {
    			var e = new PodzElem();
    			e.Konto = hpk.ElementPodzialowy.Features["Konto"].ToString();
    			e.Opis = poz.SrodekTrwaly.ToString();
    			e.Kwota = hpk.Wartosc;
    			ahpk.Add(e);
    		}
    	}
    	//throw new Exception("Podzielnik kosztów nie zadziała, "
    	//  + "bo nie wszystkie środki mają wprowadzony podzielnik "
    	//  + "(patrz log bonsoft).");
    }
    
    public Soneta.Core.DokEwidencji DokEwidencji {
    get {
    	return (Soneta.Core.DokEwidencji)Row;
    }
    }
    
    public override bool IsEnable() {
    	return true;
    }
    
    public override Currency GetKwota() {
    	return Currency.Zero;
    }
    
    public override Amount GetIlosc() {
    	return Amount.Zero;
    }
    
    public override IEnumerable GetKluczeList() {
    	return ahpk.ToArray();
    	//new Log("bonsoft").WriteLine("typ kalk: " + Row.GetType());
    	//return new String[] { "raz", "dwa" };
    }
    
    }
    
    
    // W kodzie możesz używać następujacych zmiennych:
    // IPodstawaWymiaruOpisuAnalitycznego : Podstawa
    // DokEwidencji : DokEwidencji
    // Object : Row
    // Session : Session
    // Module : Module

## Przykładowy kod dla klucza

    public class KluczKalkulator_DokEwidencja : KluczKalkulator {
    
    PodzElem e;
    
    public KluczKalkulator_DokEwidencja(Object Row,
    IPodstawaWymiaruOpisuAnalitycznego Podstawa)
    	:base(Row, Podstawa)
    {
    	e = (PodzElem)Row;
    	//new Log("bonsoft").WriteLine("element klucza: " + Row);
    }
    
    public override Currency GetKwotaKlucza() {
    	return new Currency(e.Kwota);
    }
    
    public override Amount GetIloscKlucza() {
    	return Amount.Zero;
    }
    
    public override double GetProporcja() {
    	return 0;
    }
    
    public override string GetWymiar() {
    	return "KUP";
    }
    
    public override Date GetData() {
    	return Date.Today;
    }
    
    public override string GetSymbol() {
    	return e.Konto;
    }
    
    public override string GetOpis() {
    	return e.Opis;
    }
    
    public override IBudzetProjektu GetBudzet() {
    	return null;
    }
    
    public override string GetSymbolPozycjiBudzetu() {
    	return String.Empty;
    }
    
    public override Currency? GetKwotaDodatkowaKlucza() {
    	return null;
    }
    
    public override CentrumKosztow GetCentrumKosztow() {
    	return null;
    }
    
    
    }
    
    
    // W kodzie możesz używać następujacych zmiennych:
    // IPodstawaWymiaruOpisuAnalitycznego : Podstawa
    // Object : Row
    // Session : Session
    // Module : Module
