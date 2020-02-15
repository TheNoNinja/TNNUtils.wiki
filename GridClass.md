# GridClass
This grid class manages the data and logic of a grid.

**For debug you need the Utils.cs script**

## Example
```CS
int gridSizeX = 5;
int gridSizeY = 5;
float tileSize = 1f;
Vector2 gridOffset = new Vector2(0,0);
bool debug = true;

GridClass gearGrid = new GridClass<int>(gridSizeX, gridSizeY, (int i) => 0, tileSize, gridOffset, debug);

int x = 2;
int y = 2;
int changeTo = 1;

print (gearGrid.getObject(2,2));   // Print default 0
gearGrid.setObject(2,2,changeTo);  // Change 0 to 1
print (gearGrid.getObject(2,2));   // Print the new 1
```
GridClass makes use of generics, so you could exchange the int for a bool or even your own class.

## Public Methods
```CS
// To get world position
public Vector2 GetWorldPosition(int x, int y){}

// To get grid cordinates
public void GetCordinates(Vector2 position, out int x, out int y){}

// To see if cordinates fall in grid
public bool ValidateCordinates(int x, int y){}

// Get gridObject
public TGridObject GetObject(int x, int y){}
public TGridObject GetObject(Vector2){}

// Set gridObject
public void SetObject(int x, int y, TGridObject gridObject){}
public void SetObject(Vector2 position, TGridObject gridObject){}

// Get grid width
public int GetGridWidth(){}

// Get grid height
public int GetGridHeight(){}

// Trigger callback for that tile
public void TriggerGridOnTileChanged(int x, int y){}

```