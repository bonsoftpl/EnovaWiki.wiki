# Płace #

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

## Pobranie daty bieżącego okresu via Reflection ##

Nie pobieramy typu `Soneta.Kadry.Forms.KadryPracownicyViewInfo+PrParams` sposobem normalnym, bezpośrednio, bo to jest typ klasy `Forms`. Do tych klas nie należy się odwoływać w cechach, bo zepsuje to np. serwer enova, ten od enovy multi.

Poniższa konstrukcja przydaje się w cechach algorytmicznych z argumentami, które mogą pobierać dowolne argumenty z kontekstu. W tym przypadku pobieramy argument `Context ctx`.

    FromTo okr = FromTo.Empty;
    ctx.GetTypes().ToList().ForEach(t => {
      //new Log("bonsoft").WriteLine("typ: " + t.ToString());
      if (t.ToString().Equals("Soneta.Kadry.Forms.KadryPracownicyViewInfo+PrParams")) {
        Object oPars = ctx[t];
        var prop = oPars.GetType().GetProperty("Okres");
        if (prop != null)
          okr = (FromTo)prop.GetValue(oPars);
      }  
    });
    if (okr.IsNull)
      return "Brak okresu.";

# Środki Trwałe (Księga Inwentarzowa) #

## Pobranie pierwszego środka dla dokumentu ##

    get {
      var v = Row.Pozycje.CreateView();
      v.Condition = new FieldCondition.Null("SrodekTrwaly", false);
      v.Sort = "Lp";
      v.LoadingRowsCount = 1;
      var obr = (ObrotST)v.GetFirst();
      return obr == null ? null : obr.SrodekTrwaly;
    }
