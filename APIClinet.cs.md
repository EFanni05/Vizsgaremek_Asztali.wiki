Ez az osztály felelős az API kapcsolat teremtéséhez, minden amit használ az alkalmazás itt található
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

a bejelentkezett user adat lekérdezése _profil_

***
## `public IList<UsersResponse>? GetAllUsers()`

minden felhsználót vissza ad kivéve a bejenkezettet usert

***
## `public UsersResponse? GetUser(int id)`

egy usert add vissza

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

megadott felhasználó frissítése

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

1 recept adatainak megjelenítése

> int id - recept id-ja

***
## `public RecipesResponse? UpdateRecipe(UpdateRecipes update)`

recept adatainak módosítása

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

1 rating megkeresése

> int id - rating id-ja

***
## `public RatingResponse? UpdateRating(RatingUpdateResponse update)`

rating adatainak módosítása

 > RatingUpdateResponse update- frisitendő adatok, ebből lesz a body

***
## `public RatingResponse? DeleteRating(int id)`

1 rating kitőrlése 

> int id - rating id-ja

***
# Allergens kapcsolódó methods
***
## `public string? GetAllergensForRecipe(int id)`

recipe allergens kérdezi le

> int id - recept id-ja

***
# Private methods
***
## `private void EnsureAuthenticated()`

autentikáció ellenőrző, első alkalommal hozzá teszi a bearer token a default request header

***
## `private bool IsAuthenticated()`

token ellenőrző