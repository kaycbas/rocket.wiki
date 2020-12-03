# Frontend Routes
Components are organized as follows:
* `Root`
    * `App`
        * `(Main Components)`

The following routes defined in App will render the main components:

* `/`
    - `Splash`
* `/login`
    - `SessionForm`
* `/signup`
    - `SessionForm`

* `/discover`
    * `MainNav`
    * `Sidebar`
    * `ArticleIndex`
        * `ArticleIndexItem`
* `/list`
    * `MainNav`
    * `Sidebar`
    * `ArticleIndex`
        * `ArticleIndexItem`
* `/archive`
    * `MainNav`
    * `Sidebar`
    * `ArticleIndex`
        * `ArticleIndexItem`
* `/favorites`
    * `MainNav`
    * `Sidebar`
    * `ArticleIndex`
        * `ArticleIndexItem`

* `/read/:articleId`
    * `ArticleNav`
    * `ArticleShow`