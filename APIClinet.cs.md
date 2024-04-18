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
## `public IList<RecipesResponse>? SearchUser(int id)`

user id szerinti recept keresés

> int id - user id-ja

***
## ` public IList<RecipesResponse>? GetAllRecipes()`

minden recept kilistázása

***
## `public RecipesResponse? SearchRecipe(int id)`

1 recept adatainak megkerése

> int id - recept id-ja

***
## `public RecipesResponse? UpdateRecipe(UpdateRecipes update)`

recept attained modósítása

> UpdateRecipes update - frisitendő adatok, ebből lesz a body

***
## `public RecipesResponse? DeleteRecipe(int id)`

recept kitörlése

> int id - recept id-ja

***
# Ratings kapcsolódó methods
***
## `public IList<RatingResponse>? GetAllRating()`

ratings kilistázása

***
## `public RatingResponse? GetRating(int id)`

1 rating mekeresése

> int id - rating id-ja

***
## `public RatingResponse? UpdateRating(RatingUpdateResponse update)`

rating adatainak módosítása

 > RatingUpdateResponse update- frisitendő adatok, ebből lesz a body

***
## `public RatingResponse? DeleteRating(int id)`

1 rating kitörlése 

> int id - rating id-ja

***
# Allergens kapcsolódó methods
***
## `public string? GetAllergensForRecipe(int id)`

recept allergens kérdezi le

> int id - recept id-ja

***
# Private methods
***
## `private void EnsureAuthenticated()`

be van jelentkezve a felhasználó ellenőrző, első alkalommal hozzá teszi a bearer token a default request header

***
## `private bool IsAuthenticated()`

token ellenőrző