### 1. Implement BindItem in your model class
```java
public class WomanModel implements BindItem{
    ...
}
```
### 2. Create a class that implements BindAdapter and define your listeners
```java
class MultiListenerAdapter implements BindAdapter<WomanModel, MultiListenerAdapter.ListenerVH> {

    private View.OnClickListener itemListener;
    private View.OnClickListener itemImageListener;
    private View.OnClickListener itemNameListener;

    public void setListeners(View.OnClickListener itemListener,
                             View.OnClickListener itemImageListener,
                             View.OnClickListener itemNameListener) {
        this.itemListener = itemListener;
        this.itemImageListener = itemImageListener;
        this.itemNameListener = itemNameListener;
    }

    @Override
    public ListenerVH onCreateViewHolder(@NonNull ViewGroup parent, LayoutInflater inflater) {
        View view = inflater.inflate(R.layout.linear_item, parent, false);
        return new ListenerVH(view, itemListener, itemImageListener, itemNameListener);
    }

...

    static class ListenerVH extends RecyclerView.ViewHolder {
        ImageView image;
        TextView name;

        ListenerVH(@NonNull View itemView, View.OnClickListener listenerItem,
                   View.OnClickListener listenerImageItem,
                   View.OnClickListener listenerNameItem) {
            super(itemView);
            image = itemView.findViewById(R.id.image);
            name = itemView.findViewById(R.id.name);
            super.itemView.setTag(this);
            image.setTag(this);
            name.setTag(this);
            super.itemView.setOnClickListener(listenerItem);
            image.setOnClickListener(listenerImageItem);
            name.setOnClickListener(listenerNameItem);
        }
    }
}
```
### 3. Add the above implementation to your SingleAdapter with your listeners
```java
        MultiListenerAdapter multiListenerAdapter = new MultiListenerAdapter();
        SingleAdapter singleAdapter = new SingleAdapter();
        multiListenerAdapter.setListeners(itemView -> {
            RecyclerView.ViewHolder viewHolder = (RecyclerView.ViewHolder) itemView.getTag();
            WomanModel item = singleAdapter.getItem(viewHolder.getAdapterPosition());
            showMessage("onClickItem->" + item.toString());
        }, itemImageView -> {
            RecyclerView.ViewHolder viewHolder = (RecyclerView.ViewHolder) itemImageView.getTag();
            WomanModel item = singleAdapter.getItem(viewHolder.getAdapterPosition());
            showMessage("onClickImageItem->" + item.toString());
        }, itemNameView -> {
            RecyclerView.ViewHolder viewHolder = (RecyclerView.ViewHolder) itemNameView.getTag();
            WomanModel item = singleAdapter.getItem(viewHolder.getAdapterPosition());
            showMessage("onClickNameItem->" + item.toString());
        });
        singleAdapter.add(multiListenerAdapter);
        singleAdapter.set(DataProvider.sampleData());
        recyclerView.setAdapter(singleAdapter);
 ```