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
(För admin: `/auth/github/redirect/admin`)

När användaren har klickat på knappen byts den till en progress spinner och en ny knapp att klicka på när inloggning är klar hos GitHub. Den anropar checkClick som kontrollerar användarens status.

```
checkClick() {
    this.httpService.checkUser()
    .subscribe((res) => {
      if (res.user_type == "customer") {
        this.loginEvent.emit("clicked");
        (Här kan setUser användas med res.id)
      }
    });
  }
```
```
checkUser() {
    const checkUrl = this.baseUrl + "auth/github/check-usertype";
    return this.http.get<any>(checkUrl, { withCredentials: true });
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
    if (res.user_type == "customer") {
      this.auth = true;
      (Här kan setUser användas med res.id)
    }
  });
}
```
## Hantera customer_id
Jag sätter user id i en variabel i httpService så att den bor där, redo att skickas med i alla requests.
Funktion som kan användas för att sätta den:
```
setUser(user: number) {
  this.user = user;
}
```
Sedan använder jag this.user direkt från httpService i requests, t ex:
```
putStart(id: number) {
    const scooterUrl = this.baseUrl + "scooters/" + id;
    let data = {
      "customer_id": this.user
    }
    return this.http.put<any>(scooterUrl, data)
```