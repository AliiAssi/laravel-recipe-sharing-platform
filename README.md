# Recipe sharing platform

A website where people share recipes, built with Laravel 11, Blade and Bootstrap.

## What it does

**Anyone can:**

- browse all recipes, and see the top rated ones
- search by ingredient, category, cuisine, cooking time and difficulty
- read reviews

**With an account, you can also:**

- add recipes with a photo, and edit or delete your own
- save favorites
- rate and review recipes
- add categories
- edit your profile and change your password

Everyone gets an email when a new recipe is added. Emails are sent by a background worker, so a slow mail server never holds up the page.

## Run it

You need PHP 8.2, Composer and Node.js.

```bash
git clone https://github.com/AliiAssi/laravel-recipe-sharing-platform.git
cd laravel-recipe-sharing-platform
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run build
php artisan serve
```

Then open http://localhost:8000. The default database is SQLite, so there is nothing to set up. Say yes if `migrate` offers to create the file.

The seed adds one account: `test@example.com`, with the password `abc123`. Add a category first, then your first recipe.

**Emails:** run `php artisan queue:work` in a second terminal, or they stay in the queue. By default they are written to `storage/logs/laravel.log`. To really send them, change the `MAIL_` settings in `.env`.

## Where things are

| Path | What it is |
|---|---|
| `app/Http/Controllers` | Recipes, ratings, reviews, favorites, categories and profiles |
| `app/Notifications/NewRecipeNotification.php` | The new recipe email |
| `database/migrations` | The database tables |
| `resources/views` | The Blade pages |
