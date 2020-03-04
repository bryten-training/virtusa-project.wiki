For Protected/Guard Routes, there are 2 main services to use to protect private routes:

Open `app-routing.module.ts` file:

* `AuthGuardService` (use to prevent users who not logged in from getting access to certain pages)
* `AlreadyAuthService` (use to prevent users to go back to Login/Sign Up page if they're already logged in)

Specifically for example:

* Prevent users who NOT logged in go to Home page ==> users can only access Home page shown in NavBar until they log in. Otherwise, they'll be redirected back to Login page.
```
{ path: "home", component: HomeComponent, canActivate: [AuthGuardService] }
```
* Once users logged in already, prevent them from accessing Login and SignUp/Register page, until they log out.
```
{ path: 'logIn', component: LoginComponent, canActivate: [AlreadyAuthService] }, 
{ path: 'signUp', component: SignUpComponent, canActivate: [AlreadyAuthService] }
```

For guest users, they can access any pages/routes, so there's no need for `canActivate`.

If certain users like `admin` or `content creator`, there might be some routes which use these 2 services to guard. But in this scenario, my 2 services are prevent users access only once they're logged in or logged out.
If you want to create similar logic, but for user role restriction, create a new service, for example, `RoleProtectedService`, and then later put that inside `canActivate` property of route object in `app-routing.module.ts`