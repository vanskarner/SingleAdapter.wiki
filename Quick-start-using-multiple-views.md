### 1. Implement BindItem in your model class
```java
public class WomanModel implements BindItem{
    ...
}
```
### 2. Create your classes that implement BinAdapter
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
If all the views belong to the same model but are differentiated by a particular attribute, then you can override the `filter()` method of BindAdapter:
```java
@Override
public boolean filter(WomanModel item) {
    return item.getType() == WomanModel.Type.SECOND;
}
```
### 3. Add the above implementations to SingleAdapter
```java
SingleAdapter singleAdapter = new SingleAdapter();
singleAdapter.add(new MultiOneAdapter());
singleAdapter.add(new MultiSecondAdapter());
```