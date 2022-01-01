### 1. Initialize `SingleAdapter`
```java
SingleAdapter singleAdapter = new SingleAdapter();
```
### 2. Create your classes that implement from to BindAdapter
```java
class MultiOneAdapter implements BindAdapter<WomanModel, MultiOneAdapter.MultiOneVH> {
...
}
```
```java
class MultiSecondAdapter implements BindAdapter<WomanModel, MultiSecondAdapter.SecondVH> {
...
}
```
If all the views belong to the same model but are differentiated by a particular attribute, then you can override the `filter` method of BindAdapter:
```java
@Override
public boolean filter(WomanModel item) {
    return item.getType() == WomanModel.Type.SECOND;
}
```
### 3. Add the above implementations to `SingleAdapter`
```java
singleAdapter.add(new MultiOneAdapter());
singleAdapter.add(new MultiSecondAdapter());
 ```
### 4. Set the data to `SingleAdapter`
```java
 singleAdapter.set(DataProvider.sampleData());
 ```