## Follow the same steps as the [Basic quick start](https://github.com/vanskarner/SingleAdapter/wiki/Basic-quick-start) and consider the following:

### 1. Create your classes that implement BinAdapter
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
### 2. Add the above implementations to SingleAdapter
```java
singleAdapter.add(new MultiOneAdapter());
singleAdapter.add(new MultiSecondAdapter());
```