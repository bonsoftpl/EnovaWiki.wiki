Weryfikatory umożliwiają sprawdzanie poprawności danych w stylu enovy. Zalety w porównaniu do rzucania `Exception`:

- Uruchamiają się później niż algorytm set danej cechy. Na etapie `set` czasem nie wszystko ma stabilną wartość i jest za wcześnie by sprawdzać poprawność powiązanych danych.
- Uruchamiają się przy zapisie sesji.
- Można ustawić, żeby tylko ostrzegały.

Zasady użycia:

- Weryfikator musi być dodany do sesji. Wymaga to czasem kruczków, np. wykorzystanie algorytmu `set` jakiejś cechy.
- Tworzy się dla niego klasę.

Przykład:

    public string Feature_Symbol(string value) {
      // Tutaj umieść kod wywoływany przed ustawieniem wartości cechy
      // Wartość value można zmieniać
      var v = new SymbolVerifier(Row);
      Session.Verifiers.Add(v);
      return value;
    }
    
    public class SymbolVerifier : Verifier
    {
      private ElemOpisuAnalitycznego m_elem;
      
      public SymbolVerifier(ElemOpisuAnalitycznego elem)
      {
        m_elem = elem;
      }
      
      private string Symbol { get { return m_elem["symbol"].ToString(); } }
      
      public override VerifierType Type { get { return VerifierType.Error; } }
      
      protected override bool IsValid()
      {
        var dokZlec = m_elem["zlecenie"] as DokumentHandlowy;
        if (dokZlec != null)
          return dokZlec.ToString() == Symbol;
        return !String.IsNullOrEmpty(Symbol);
      }
      
      public override string Description
      {
        get {
          if (string.IsNullOrEmpty(Symbol))
            return "Symbol opisu analitycznego nie może być pusty.";
          return "Symbol opisu analitycznego (" + Symbol + ")" +
            " musi być zgodny z numerem dokumentu zlecenia (" +
            (m_elem["zlecenie"] ?? "").ToString() + ").";
        }
      }
      
      public override object Source
      {
        get {
          return m_elem;
        }
      }
    }
    
    
    /* to nic nie daje, bo cecha jako Symbol opisu zawsze jest edytowalna
    public bool IsReadOnlySymbol()
    {
      return Row.Features["zlecenie"] != null;
    }
    */
    
    // W kodzie możesz używać następujacych zmiennych:
    // Row: ElemOpisuAnalitycznego - Wiersz przeliczanej cechy
    // Table: OpisAnalityczny - Tabela wiersza przeliczanej cechy
    // Module: KsiegaModule - Moduł, w którym znajduje się tabela
    // Session: Session - Obiekt sesji dający dostęp do wszystkich danych programu
