## Powtórne użycie sesji do zapisu

Nie można powtórnie użyć tej samej sesji do zapisu. Powoduje to powstanie błędu `Soneta.Business.AccessWriteDeniedException: Brak prawa do zapisu danych.`

A więc poniższy kod nie zadziała:

      var se = cont.GetInstance<Session>();
      using (var t = se.Logout(true)) { 
        CRMModule.GetInstance(se).Kontrahenci[50].Adres.Ulica = DateTime.Now.ToString();
        t.Commit();
      }
      se.Save();
      using (var t = se.Logout(true)) {
        CRMModule.GetInstance(se).Kontrahenci[50].Adres.Ulica = DateTime.Now.ToString();
        t.Commit();
      }
      se.Save();

Wywali się na drugiej linii przypisującej wartość do `Ulica`.