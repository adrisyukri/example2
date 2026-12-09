# 👋 Welcome to Example2

A web app built with **Laravel** and **Livewire**. It comes with sign-in, registration, two-factor authentication, passkeys, and a user settings page ready to use.

## 🧰 What you need

- PHP 8.3 or newer
- [Composer](https://getcomposer.org/)
- Node.js and npm

## 🚀 Getting started

1. **Clone the project**

   ```bash
   git clone <your-repo-url>
   cd example2
   ```

2. **Run the setup command**

   ```bash
   composer setup
   ```

   This one command does everything for you: it installs the packages, creates your `.env` file, generates the app key, sets up the database, and builds the front-end files.

3. **Start the app**

   ```bash
   composer dev
   ```

   Then open [http://localhost:8000](http://localhost:8000) in your browser. 🎉

## 🗄️ Database

The project uses **SQLite** by default, so there's nothing extra to install. If you'd like to use MySQL or another database, update the `DB_*` settings in your `.env` file and run:

```bash
php artisan migrate
```

## ✅ Running tests

```bash
composer test
```

This checks code style, runs type checks, and runs the test suite.

## 🧹 Keeping the code tidy

```bash
composer lint
```

This automatically formats the code using Laravel Pint.

## 📁 Where things live

| Folder        | What's inside                     |
| ------------- | --------------------------------- |
| `app/`        | Models, Livewire components, logic |
| `resources/`  | Views (Blade), CSS, and JavaScript |
| `routes/`     | Web page routes                   |
| `database/`   | Migrations, factories, and seeders |
| `tests/`      | Automated tests                   |

## 🤝 Contributing

1. Create a new branch for your change
2. Make your changes and run `composer test`
3. Open a pull request

## 📄 License

This project is open-source under the [MIT license](https://opensource.org/licenses/MIT).
