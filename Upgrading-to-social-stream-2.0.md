# Sass

* Change `application.css` to ` *= require social_stream.css.sass` only. Then, create a `app/assets/stylesheets/social_stream.css.sass` with all the `@import social_stream-base`, `@import social_stream-documents`, etc. directives.

# Deface

Toolbar, sidebar

# Avatars for Rails

Avatars have received an important refactorization. Support for multiple avatars have been dropped

* Check your `config/initializers/avatars_for_rails.rb` if it exists in your application, and compare it with https://github.com/ging/avatars_for_rails/blob/master/lib/generators/avatars_for_rails/templates/initializer.rb
* After running the migrations, you avatars will move to a new location inside the `public/` directory