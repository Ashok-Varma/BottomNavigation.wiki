#Sync Bottom Navigation Bar with SnackBar.
Bottom Navigation automatically syncs with snackBar without any code.
#Sync Bottom Navigation Bar with FAB.
Bottom Navigation Bar can sync with FAB.
##Setup
* Both FAB and BottomNavigationBar Should be in Same Coordinator Layout.
* Link all both components using setFab() Method on bottomNavigationBar

**Code Snippet**
```java
FloatingActionButton fabHome = (FloatingActionButton) findViewById(R.id.fab_home);
BottomNavigationBar bottomNavigationBar = (BottomNavigationBar) findViewById(R.id.bnb);
bottomNavigationBar.setFab(fabHome);
```