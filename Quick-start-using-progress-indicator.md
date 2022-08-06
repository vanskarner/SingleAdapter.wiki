## Follow the same steps as the [Basic quick start](https://github.com/vanskarner/SingleAdapter/wiki/Basic-quick-start) and consider the following:

### 1. SingleAdapter already has a default layout for progress, but if you want to set a custom one you can use:
```java
 singleAdapter.set(R.layout.custom_progress);
```
### 2. Now you can show or hide the progress as needed.
```java
 singleAdapter.setVisibleProgress(true);//to show progress
```
```java
 singleAdapter.setVisibleProgress(false);//to hide progress
```
No need to use `setVisibleProgress(false)` if you set the data in singleAdapter, because it already contains the function of hiding the progress