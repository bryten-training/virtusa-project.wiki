To get User info data (username, first/last name, email, role/userType), use `AccountsService` from `app/accounts/services/accounts.service`.

In your component, inject this service into the constructor:
```
constructor(private accountsService: AccountsService) { }
```

And inside `ngOnInit()`, user data can be accessed via `getBehaviorSubject()`, which gets the BehaviorSubject to be subscribed to. `Auth` is the custom class type, contained current user info, can be viewed its shape inside `app/accounts/models/auth.model.ts`:
```
ngOnInit(): void {
    this.accountsService.getBehaviorSubject().subscribe((auth: Auth) => {
      // print out user info
      console.log('HOME COMP: ' + JSON.stringify(auth.currentUser, null, 2));

      // set currentUser for your component (if needed)
      this.currentUser = auth.currentUser;

      // do other things with user role ....
    })
  }
```