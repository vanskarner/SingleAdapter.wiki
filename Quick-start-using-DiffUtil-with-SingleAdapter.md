### DiffUtil is enabled by default. Any change that occurs in the past list will be calculated and animated accordingly.

# Custom DiffUtil
### 1. Implement BindItem in your model class
public class MyModel implement 
### 1. Create your custom DiffUtil extending from BaseDiffCallback
```java
class MyDiff extends BaseDiffCallback<MyModel> {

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

### 2. Set your custom DiffUtil in singleAdapter
```java
 singleAdapter.set(new MyDiff());
```