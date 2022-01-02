## Follow the same steps as the [Basic quick start](https://github.com/vanskarner/SingleAdapter/wiki/Basic-quick-start) and consider the following:

### 1. Create your resource to show it in progress: loading_item.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<ProgressBar xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="@dimen/small_spacing"
    android:indeterminate="true"/>
```

### 2. Add layout identifier to singleadapter
```java
 singleAdapter.set(R.layout.loading_item);
```
### 3. Now you can show or hide the progress as needed.
```java
 singleAdapter.showProgress();
```
```java
 singleAdapter.hideProgress();
```
No need to use `hideProgress()` if you set the data in singleAdapter, because it already contains the function of hiding the progress