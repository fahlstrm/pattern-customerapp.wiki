## Login-component

I `login.component.html` visas knapp för att logga in med GitHub om användaren inte har påbörjat inloggning. Den triggar funktionen loginClick i `login.component.ts` som öppnar en ny flik med en url som kommer från backend. Variabeln loggedIn ligger i `login.component.ts` och används för att kontrollera om inloggning är påbörjad eller inte.

```
loginClick() {
    this.httpService.githubRedirect()
    .subscribe((res) => {
      this.loggedIn = !this.loggedIn;
      window.open(res.login_url);
    });
  }
```
```
githubRedirect() {
    const redirectUrl = this.baseUrl + "auth/github/redirect";
    return this.http.get<any>(redirectUrl);
  }
```

När användaren har klickat på knappen byts den till en progress spinner och en ny knapp att klicka på när inloggning är klar hos GitHub. Den anropar checkClick som kontrollerar användarens status.

```
checkClick() {
    this.httpService.checkUser()
    .subscribe((res) => {
      if (res.user_type == "user") {
        this.loginEvent.emit("clicked");
      }
    });
  }
```
```
checkUser() {
    const checkUrl = this.baseUrl + "auth/github/check-usertype";
    return this.http.get<any>(checkUrl);
  }
```
Om användaren är behörig emittas det till `app.component.ts`, som styr med variabeln `auth` om startsidans html ska visa inloggningsskärm eller släppa in användaren.
```
loginClick() {
    this.auth = !this.auth;
  }
```
För att användaren inte ska få inloggningsskärm om sidan laddas om kontrolleras `checkUser()` även i app.components ngOnInit.
```
ngOnInit() {
    this.checkClick();
  }

checkClick() {
  this.httpService.checkUser()
  .subscribe((res) => {
    if (res.user_type == "user") {
      this.auth = true;
    }
  });
}
```
## Återstår
+ Vi behöver även få tillbaka user_id tillsammans med user_type, vilket ska läggas till i backend. Då behöver användarens ID sparas på lämpligt ställe (t ex i httpService för enkel tillgång) i samband med inloggning.
+ Vi har fel användarnamn i databasen så det går inte att logga in, har lagt en issue på det. Har därför inte kunnat testa om något av detta fungerar!