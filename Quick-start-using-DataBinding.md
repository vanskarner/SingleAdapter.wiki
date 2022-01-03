### 1. Implement BindItem in your model class
```java
public class WomanModel implements BindItem{
    ...
}
```
### 2. Create a class that implements BindAdapter and use your DataBinding
```java
class GridAdapter implements BindAdapter<WomanModel, GridAdapter.GridVH> {

    @Override
    public GridVH onCreateViewHolder(@NonNull ViewGroup parent, LayoutInflater inflater) {
        return new GridVH(GridItemBinding.inflate(inflater, parent, false));
    }

    ...

    static class GridVH extends RecyclerView.ViewHolder {
        GridItemBinding binding;

        GridVH(@NonNull GridItemBinding binding) {
            super(binding.getRoot());
            this.binding = binding;
        }
    }

}
```
### 3. Add BindAdapter implementation
```java
SingleAdapter singleAdapter = new SingleAdapter();
singleAdapter.add(new GridAdapter());
```