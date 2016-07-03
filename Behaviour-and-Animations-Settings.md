##Hide/Show
BottomNavigatinoBar can be hidden/un-hidden at any point of time via Code.
```java
bottomNavigationBar.hide();
bottomNavigationBar.unHide();
```

##Auto - Hide
If BottomNavigationBar is inside Co-ordinator Layout by default it auto-hides when user scrolls down the content and re-appears when user scrolls the opposite way. to turn-off/on this feature.
```java
bottomNavigationBar.setAutoHideEnabled(false);
```