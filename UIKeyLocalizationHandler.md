# UIKeyLocalizationHandler
When this script is attached to a gameObject with TextMeshProUGUI component attached to it with a key as text it will automatically localize it. It also adds a callback for when the language gets updated.

**[LocalizationManager](https://github.com/TheNoNinja/UnityUtils/wiki/LocalizationManager) must be present in the scene for this script to work**

## Public methods
```CS
// Update the text with the new key
public void UpdateKey(string key){}
```