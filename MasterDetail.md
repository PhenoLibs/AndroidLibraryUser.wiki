# ItemFragment
### Description
A fragment representing item content.  This fragment is contained in either a `ListActivity` in two-pane mode or in an `ItemActivity` in one-pane mode.
### `mstrdtl_item_fragment.xml`
-  Contains `masterDetailItemContentTextView`, `upItemButton`, `changeItemButton`, and `downItemButton`.
### `ItemFragment.java`
-  Depends on `mstrdtl_item_fragment.xml`.
-  Depends on `Item`.  Displays `Item` content.  May move or delete `Item` or change `Item` content.
-  Expects position to be passed as argument.  Uses position to `get()` `Item`.
-  Expects `CollapsingToolbarLayout` id to be passed as argument.  If it is passed then `ItemFragment` uses it to set the `CollapsingToolbarLayout`'s title.  If it is not passed then `ItemFragement` does nothing (it will not break).



# ItemActivity
### Description
An activity representing item content.  This activity is only used in one-pane mode.  In two-pane mode item content is presented side-by-side with a list of items in a `ListActivity`.
### `mstrdtl_item_activity.xml`
-  Contains `CollapsingToolbarLayout`.

### `ItemActivity`
-  Depends on `mstrdtl_item_activity.xml`.
-  Depends on `ItemFragment`.  Creates `ItemFragment`.
-  Expects position to be passed as argument.  Passes position as argument to `ItemFragment`.
-  Passes `CollapsingToolbarLayout` id to `ItemFragment`.
-  Does not implement `ItemFragment.Getter`.  Subclasses must implement.
-  Is abstract.  Subclasses must implement `listActivityClass()`.



# mstrdtl_list_item.xml
-  `LinearLayout` that contains `masterDetailListItemPositionTextView` and `masterDetailListItemTitleTextView`.
-  This layout is inflated/created by the `Adapter` and then passed to the `ViewHolder` constructor as the `itemView` parameter.
-  It *is* the `itemView`.



# ViewHolder
-  Holds `itemView`.  `itemView` is created by the `Adapter`.  The `Adapter` holds the `itemView` only long enough to pass it to the `ViewHolder` constructor as the `itemView` parameter.  Once `itemView` is passed the `Adapter` throws away all knowledge of the `itemView`: the `Adapter` does not hold the `itemView`.
-  `ViewHolder` depends on `mstrdtl_list_item.xml`.  `ViewHolder` finds `masterDetailListItemPositionTextView` and `masterDetailListItemTitleTextView`.
-  `ViewHolder` uses `org.wheatgenetics.javalib.mstrdtl.Item`.  `bind()` uses `item` parameter to set `positionTextView` text and `titleTextView` text.
-  `bind()` binds `onClickListener` parameter to `itemView`.  `bind()` holds `itemView` which holds `onClickListener`.  `onClickListener` is created by the `Adapter`.  The `Adapter` holds the `onClickListener` only long enough to pass it to `bind()` as the `onClickListener` parameter.  Once `onClickListener` is passed the `Adapter` throws away all knowledge of the `onClickListener`: the `Adapter` does not hold the `onClickListener`.



# Adapter
-  Depends on `mstrdtl_list_item.xml`.  Depends on `ViewHolder`.  Inflates/creates `mstrdtl_list_item.xml` and then passes it to the `ViewHolder` constructor.  Does not hold `mstrdtl_listItem.xml`.
-  Creates `ViewHolder`.
-  Uses `org.wheatgenetics.javalib.mstrdtl.Items`.  Holds `items`.  Gets `item` from `items` so it can be passed to `ViewHolder.bind()` so `ViewHolder.bind()` can set `TextView` texts.
-  Creates `onClickListener` and then binds it to `ViewHolder`.  Does not hold `onClickListener`.
-  Is abstract.  Subclasses must implement `makeOnClickListener()`.



# TwoPaneAdapter
-  Subclass of Adapter.
-  Depends on `Item`, `Items`, and `ItemFragment`.



# OnePaneAdapter:
-  Abstract subclass of `Adapter`.
-  Depends on `Item`, `Items`, and `ItemFragment`.



# mstrdtl_list_container.xml
-  Depends on `mstrdtl_list_item.xml`.



# ListActivity
### Description
An activity representing a list of items.  This activity has different presentations for one-pane and two-pane mode.  In one-pane mode, the activity presents a list of items which, when tapped, opens an `ItemActivity` that presents item content.  In two-pane mode, the activity presents the list of items and item content side-by-side using two vertical panes.
### `mstrdtl_list_activity.xml`
-  Depends on `mstrdtl_list_container.xml`.
### `ListActivity.java`
-  Depends on `mstrdtl_list_activity.xml`, `Items`, `Adapter`, `TwoPaneAdapter`, `ItemFragment`, `OnePaneAdapter` and `Item`.
-  Is abstract.  Subclasses must implement `items()` and `makeOnePaneAdapter()`.
