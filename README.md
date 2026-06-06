== Installation ==

1. Download the plugin from github
2. then open any wordpress site and then open plugins menu
3. click on add new plugin and then select the downloaded `books-manager` plugin 
4. Activate the plugin through the 'Plugins' menu in WordPress.
5. The plugin will automatically create three pages: 'Login' (`/login/`), 'Register' (`/register/`), and 'Books Listing' (`/books-listing/`).

== Shortcodes If want to test in other pages  ==

* `[books_list]` - Renders the paginated book listing grid and AJAX search/filters (only visible to logged-in users).
* `[books_login]` - Renders the custom user login card.
* `[books_register]` - Renders the custom user registration card.

== Steps to add the books and login page ==
1. After plugin activate you can see the Books option in left side option menu
2. add few dummy books with Title, Author, Genre, Published Date, Description
3. then open login page in normal view(not from wp dashboard) below there you can see the register option click on register option
4. register new user and after registration login to the page it will redirect to book listing page where you caan see books list
5. if you want to see detail about particular page then click on View Details or title it will redirect you to single book page
