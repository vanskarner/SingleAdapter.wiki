### 1. Implement BindItem in your model class
```java
public class WomanModel implements BindItem{
    ...
}
```
### 2. Create a class that implements BindAdapter and define your listeners
```java
class MultiListenerAdapter implements BindAdapter<WomanModel, MultiListenerAdapter.ListenerVH> {

    private OnClickMultiListener listener;

    public void setListener(OnClickItemListener listener) {
        this.listener = listener;
    }

    @Override
    public ListenerVH onCreateViewHolder(@NonNull ViewGroup parent, LayoutInflater inflater) {
        View view = inflater.inflate(R.layout.linear_item, parent, false);
        return new ListenerVH(view, listener);
    }

...

    static class ListenerVH extends RecyclerView.ViewHolder {
        ImageView image;
        TextView name;

        ListenerVH(@NonNull View itemView, OnClickMultiListener listener) {
            super(itemView);
            image = itemView.findViewById(R.id.image);
            name = itemView.findViewById(R.id.name);
            itemView.setOnClickListener(view -> listener.onClickItem(getAdapterPosition()));
            image.setOnClickListener(view -> listener.onClickImageItem(getAdapterPosition()));
            name.setOnClickListener(view -> listener.onClickNameItem(getAdapterPosition()));
        }
    }

    public interface OnClickMultiListener {
        void onClickItem(int position);

        void onClickImageItem(int position);

        void onClickNameItem(int position);
    }

}
```
### 3. Add the above implementation to your SingleAdapter with your listeners
```java
MultiListenerAdapter multiListenerAdapter = new MultiListenerAdapter();
SingleAdapter singleAdapter = new SingleAdapter();
multiListenerAdapter.setListener(new MultiListenerAdapter.OnClickMultiListener() {
    @Override
    public void onClickItem(int position) {
        WomanModel item = singleAdapter.getItem(position);
        showMessage("onClickItem->" + item.toString());
    }

    @Override
    public void onClickImageItem(int position) {
        WomanModel item = singleAdapter.getItem(position);
        showMessage("onClickImageItem->" + item.toString());
    }

    @Override
    public void onClickNameItem(int position) {
        WomanModel item = singleAdapter.getItem(position);
        showMessage("onClickNameItem->" + item.toString());
    }
});
singleAdapter.add(multiListenerAdapter);
singleAdapter.set(DataProvider.sampleData());
recyclerView.setAdapter(singleAdapter);
 ```