In the backend, you MUST select a **Main Product** or else the widget will not function as intended, like so:

![5](https://github.com/WildWomble/wild-pack-elementor/assets/83188038/703d764c-48c6-4271-9ddc-93fa67eea0f4)


***


The widget will use the product of your choice to be added to cart with the chosen variations, example:

![1](https://github.com/WildWomble/wild-pack-elementor/assets/83188038/6b74ebd7-9809-4d20-a4eb-0111651e007d)


***


Upon choosing all the steps, the add to cart button will show up (it is sticky)

![2](https://github.com/WildWomble/wild-pack-elementor/assets/83188038/a0ae1160-3f78-4771-b5a3-0b1584905842)


***


Once clicked, it will tell you that the product has been added to cart with its choices.

![3](https://github.com/WildWomble/wild-pack-elementor/assets/83188038/6cb02c97-47b2-4899-87c3-96df2c9fd283)


***


In the cart, the **Main Product** is added with the chosen variations:

The price will be that from the **Main Product**

![4](https://github.com/WildWomble/wild-pack-elementor/assets/83188038/a0261529-6c75-465b-a69c-1512ecc7999f)

NOTE: Most themes will NOT display the variations chosen in the cart/checkout page, you can use a function like the following to make them visible on the frontend.

```
function modify_woocommerce_get_item_data( $item_data, $cart_item ) {

    $variations = $cart_item['variation'];

	$output = null;

	$output = "<ul style='list-style-type: none'>";
    foreach ( $variations as $key => $value ) {
		$output .= "<li><span style='font-weight: bold'>{$key}</span>: <span>{$value}</span></li>";
    }

	$output .= "</ul>";
    echo $output;
}
add_filter( 'woocommerce_get_item_data', 'modify_woocommerce_get_item_data', 99, 2 );
```