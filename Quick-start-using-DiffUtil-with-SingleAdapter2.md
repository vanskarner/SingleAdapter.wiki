### DiffUtil is enabled by default. Any change that occurs in the past list will be calculated and animated accordingly.

# Custom DiffUtil
### 1. Implement BindItem in your model class
```java
public class MyModel implements BindItem{
    public int id;
    ...
}
```
### 2. Initialize `SingleAdapter`
```java
SingleAdapter singleAdapter = new SingleAdapter();
```
### 3. Create your custom DiffUtil extending from BaseDiffCallback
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

### 4. Set your custom DiffUtil in singleAdapter and set the data
```java
 singleAdapter.set(new MyDiff());
 singleAdapter.set(DataProvider.sampleData());
```