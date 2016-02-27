> [Wiki](Home) ▸ [[Documentation]] ▸ **Config**

# Per-component configuration

Each component can have arbitrary configuration settings that will be saved as property files in a folder called `config` inside the current program folder.

Below is a login screen example where login credentials are stored in the view spesific config object.

```kotlin
class LoginScreen : View(), Initializable {
    override val root: BorderPane by fxml()
    val loginController: LoginController by inject()

    @FXML lateinit var usernameField: Label
    @FXML lateinit var passwordField: Label
    @FXML lateinit var loginButton: Button

    override fun initialize(location: URL, resources: ResourceBundle?) {
        usernameField.text = config.string("username")
        passwordField.text = config.string("password")

        loginButton.setOnAction {
            background {
                loginController.tryLogin(usernameField.text, passwordField.text)
            } ui { success ->
                if (success) {

                    with(config) {
                        set("username" to usernameField.text)
                        set("password" to passwordField.text)
                        save()
                    }

                    showMainScreen()
                }
            }
        }
    }

    fun showMainScreen() {
        // hide LoginScreen and show the main UI of the application
    }

}
```
> Login screen with credentials stored in the view spesific config object

The UI is defined in *FXML* and basically contains two textfields and a button. When the view is loaded, we assign username and password values from the config object. These values might be null at this point, if no prior successful login was performed.

We then define the action for the login button. Upon login, it calls the `loginController#tryLogin` function which basically takes the username and password from the input fields, calls out to the service and returns true or false.

If the result is true, we update the username and password in the config object and calls save on it. Finally, we call `showMainScreen` which could hide the login screen and show the main screen of the application.

_Please not that the example is not a best practise for storing sensitive data, it merely illustrates how you can use the config object._

## Data types and default values

`config` also supports other data types. It is a nice practise to wrap multiple operations on the config object in a `with` block. 

```kotlin
// Assign to x, default to 50.0
var x = config.double("x", 50.0)

var showPrices = config.boolean("showPrices", boolean)

with (config) {
    set("x", root.layoutX)
    set("showPrices", showPrices)
    save()
}
```

Next: [[Properties]]