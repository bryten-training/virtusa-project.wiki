For Routes guards, there are 2 mains service to use to protect private routes:
- AuthGuardService (use to prevent users who not logged in to access certain pages)
- AlreadyAuthService (use to prevent users to go back to Login/Sign Up page if they're already logged in)

Example, prevent users who NOT logged in go to Home page; prevent users who ALREADY logged in go back to Log In and Sign Up:

{ path: "home", component: HomeComponent, canActivate: [AuthGuardService] },
{ path: 'logIn', component: LoginComponent, canActivate: [AlreadyAuthService] },
{ path: 'signUp', component: SignUpComponent, canActivate: [AlreadyAuthService] },