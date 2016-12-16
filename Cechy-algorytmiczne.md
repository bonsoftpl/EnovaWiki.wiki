#Płace#

## Wyplaty - Suma dodatków oprócz ocechowanych ##

    public Currency Feature_KwotaWKosztyWydz {
      get {
        // W praktyce ta formuła jest zła, bo sumuje też zasiłki.
        RowCondition cond = new FieldCondition.Equal("Definicja.Features.nieWKoszty", false);
        cond &= new FieldCondition.Equal("Definicja.Algorytm.Potracenie", false);
        var wart = Row.Elementy[cond].OfType<WypElement>()
                     .Select(we => we.Wartosc).Sum();
        return new Currency(wart, Row.Wartosc.Symbol);
      }
    }
