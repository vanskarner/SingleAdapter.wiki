## DiffUtil is enabled by default. Any change that occurs in the past list will be calculated and animated accordingly. Follow the same steps as the [Basic quick start](https://github.com/vanskarner/SingleAdapter/wiki/Basic-quick-start) and consider the following:


# Custom DiffUtil
### 1. Implement BindItem in your model class
```java
public class MyModel implements BindItem{
    public int id;
    ...
}
```
### 2. Create your custom DiffUtil extending from BaseDiffCallback
```java
public class MyDiff extends BaseDiffCallback<MyModel> {

    @Override
    public boolean areItemsTheSame(@NonNull MyModel oldItem, @NonNull MyModel newItem) {
        return oldItem.id == newItem.id
    }

    @SuppressLint("DiffUtilEquals")
    @Override
    public boolean areContentsTheSame(@NonNull MyModel oldItem, @NonNull MyModel newItem) {
        return oldItem.equals(newItem);
    }

}
```

### 3. Set your custom DiffUtil in singleAdapter
```java
 singleAdapter.set(new MyDiff());
```