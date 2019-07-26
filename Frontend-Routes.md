# Frontend Routes

Component Organization:
* `Root`
    * `App`
        * `NavBar`
        * `Switch` All Main Routes `Switch
        * `Footer`

***

The `routes` below will be defined in `App` and render between the `NavBar` and `Footer`
* `/`
    * `Homepage`
* `/login` 
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/user/:id`
    * `UserProfile`
* `/:user_id/boards`
    * `BoardIndex`
        * `BoardIndexItems`
* `/board/:id`
    * `BoardShow`
        * `ListItem`
            * `CardItem`
* `/card/:id`
    * `CardShow`

