# LocalizationManager
This manager can be used to localize strings in your game. If you use it with the UIKeyLocalizationHandler you can update every string within your game with calling a single function.

## Settings
When you apply this manager to a game object you have multiple settings you can apply.
```CS
int currentLanguageID; // You can set the default language with this or read the current language when in play mode
List<TextAsset> languaegFiles; // A list with XML files containing localization strings
```
## Example of use
```CS
// This toggles the localization between 2 languages
private void Update(){
  if (Input.GetKey (KeyCode.Space)){
    LocalizationManager.instance.ChangeLocale(LocalizationManager.instance.currentLanguageID == 1 ? 0 : 1);
  }
  if (Input.GetKey(KeyCode.A)){
    LocalizationManager.instance.ChangeLocale(1);
  }
  if (Input.GetKey(KeyCode.D)){
    LocalizationManager.instance.ChangeLocale(0);
  }
}
```
## Example XML language file
```XML

```