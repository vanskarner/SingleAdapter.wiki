## Follow the same steps as the [Basic quick start](https://github.com/vanskarner/SingleAdapter/wiki/Basic-quick-start) and consider the following:

### 1. Create a class that implements BindAdapter and use your DataBinding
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
### 2. Add the BindAdapter implementation
```java
 singleAdapter.add(new GridAdapter ());
```