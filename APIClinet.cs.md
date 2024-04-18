Ey osztály felelős a API kapcsolat teremtéshez, minden ami használ az alkalmazás itt található
***
## `public APIClient(string baseAddress)`

ez a class constructor-ja, beállítja a base uri és az alapértelmezett dolgokat

> string baseAddress - API base URL-je

***
# Users kapcsolódó methods
***

## `public void Login(string email, string password)`

bejenkeztető method
> string email - felhasználó emailje

> string password - felhasználó jelszava 


***
## `public void LogOut()`

kijelentkeztető method

***
## `public MeResponse? Me()`

a bejelnkezett user adat lekérdezése _profil_

***
## `public IList<UsersResponse>? GetAllUsers()`

minden felhsználót adja vissza kivéve a bejenkezettet

***
## `public UsersResponse? GetUser(int id)`

egy user add vissza

> int id - user id-ja

***
## ` public UsersResponse? DeleteUser(int id)`

user kitörlése 

> int id - user id-ja

***
## `public UsersResponse? UpdateMe(UpdateUserResponse update)`

saját profil módosítása

> UpdateUserResponse update - frisitendő adatok, ebből lesz a body

***
## `public UsersResponse? UpdateAdminUser(UpdateUserResponse update)`

minden felhasználó frissítés

> UpdateUserResponse update - frisitendő adatok, ebből lesz a body

***
## `public IList<UsersResponse>? SearchUser(string searchString)`

szöveg szerint user keresés

> string searchString - keresendő szöveg

***
# Recipe kapcsolódó methods
***
