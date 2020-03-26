# Step 1
* In your Shopify Admin, click on 'Online Store' > 'Themes'
* Under your live theme, click on 'Actions' > 'Edit Code'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step1-1.jpg?v=1585208465)

# Step 2
* Go to the list of files for the theme and click on 'Snippets' section
* Click 'Add a new snippet', name it "bluport-list" and click 'Create snippet'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step2-1.jpg?v=1585208464)
* Go to [this link](https://github.com/alexblusg/shopify-bluport-select/blob/master/bluport-list)
* Copy and paste the entire code into the empty space of the **bluport-list.liquid** snippet
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step2-2.jpg?v=1585208464)
* Click 'Save'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step2-3.jpg?v=1585208465)

# Step 3 [Optional]
* Make a backup of **cart-template.liquid** by going to the list of files for your theme, click 'Add a new section' and title it "cart-template-original", then click 'Create section'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step3-1.jpg?v=1585217904)
* Delete the default code on **cart-template-original.liquid**
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step3-2.jpg?v=1585218788)
* Copy and paste the entire code from **cart-template.liquid** to the new **cart-template-original.liquid** and click 'Save'; **cart-template-original.liquid** will be the original/backup which you can default to if you want to delete our code or revert to the original code easily. 
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step3-3.jpg?v=1585218357)
* Close **cart-template-original.liquid** as we would be working on **cart-template.liquid** and do not want to confuse the two

# Step 4
###  For free Minimal theme
* Go to **cart-template.liquid** (make sure it's not **cart-template-original.liquid** if you made a backup)
* Paste the following 3 lines of code, in the same position as per the screenshot - for ease of finding the line to insert the code, you can do a search (Ctrl-F on your keyboard) and type "cart.note" in the search bar [Note: it should be right below the line of code `</div>`, which is below the line of code that has `{{ cart.note }}`]
>`<!--bluport selection code start-->`<br>
>`{% include 'bluport-list' %}`<br>
>`<!--bluport selection code end-->`

![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step4-1.jpg?v=1585217904)
* Click 'Save'
###  For free Boundless , Debut or Venture theme
* Go to **cart-template.liquid** (make sure it's not **cart-template-original.liquid** if you made a backup)
* Paste the following 3 lines of code, in the same position as per the screenshot - for ease of finding the line to insert the code, you can do a search (Ctrl-F on your keyboard) and type "cart.note" in the search bar [Note: it should be right below the line of code that has `{{ cart.note }}`]
>`<!--bluport selection code start-->`<br>
>`{% include 'bluport-list' %}`<br>
>`<!--bluport selection code end-->`

![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step4-2.jpg?v=1585219503)
* Click 'Save'
* Click 'Customize theme' > 'Cart' > 'Cart pages' under Sections and ensure 'Enable order notes' is checked
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step4-3.jpg?v=1585220284)
* [Additional step for **Boundless** theme only] Go to **theme.liquid**, search for "ajaxcart__note" 
* Below the code with `class="input-full ajaxcart__note"`, paste the following code
>`<p>Go to <a href="/cart">cart</a> if you would like to select a bluPort for self-collection</p>`

![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step4-4.jpg?v=1585220318)

# Step 5
* In **cart-template.liquid**, look for the submit cart/checkout button code, which is usually the line of code that starts with `<button` and has `name="checkout"`
* If there is no _id_ in the line of code, add `id="cart-checkout"` before the closing `>` e.g. `<button type="submit" name="checkout" class="btn">` becomes `<button type="submit" name="checkout" class="btn" id="cart-checkout">`
* If there is an _id_ in the line of code in **cart-template.liquid** but is different from the code in **bluport-list.liquid**, change the code in **bluport-list.liquid** to match the code in **cart-template.liquid** - for example `id="checkoutcart"` and `$("#cart-checkout")` is different, so replace `$("#cart-checkout")` with `$("#checkoutcart")`
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step5-1.jpg?v=1585220982)
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step5-2.jpg?v=1585220982)

# Step 6
* In your 'Settings', go to 'Shipping' and create 1 or more shipping rates for the bluPort delivery
* It is highly recommended to name our delivery method as "bluPort Self-collection" to remind customers that they have to collect at the bluPort they have chosen ("bluPort" is case-sensitive, so ensure that it is not "bluport")
* Append with any other descriptive text as required, e.g. "bluPort Self-collection (Free, no minimum)", "bluPort Self-collection (Same-day delivery)", etc.

# Step 7 [Optional but recommended]
* In your live theme and under 'Actions', click 'Edit languages'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step7-1.jpg?v=1585221611)
* In the search bar, type "Shipping" 
* Under 'Shipping address title' in 'Checkout & system / Checkout contact', type "Shipping address (Enter billing address if bluPort delivery is selected)" or a similarly worded notice, that reminds your customer to fill shipping address up even if bluPort delivery is selected
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step7-2.jpg?v=1585221611)
* The above step will cause the following changes
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step7-3.jpg?v=1585221611)
* Under 'Shipping method notice' in 'Checkout & system / Checkout shipping', type "Ensure desired bluPort was chosen at 'Cart' stage if bluPort method is selected below" or a similarly worded notice to remind customers that they have to make a bluPort selection at the cart page (brand.com/cart)
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step7-4.jpg?v=1585221610)
* The above step will cause the following changes
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step7-5.jpg?v=1585221610)

# Step 8
* In your 'Settings', go to 'Checkout' and find 'Additional scripts' under 'Order processing'
* Copy the code from [here](https://github.com/alexblusg/shopify-bluport-select/blob/master/additional-script) and paste it in 'Additional scripts'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step8-1.jpg?v=1585222039)
* Scroll to the bottom of the code and replace "contact@brand.com" with your business contact email 
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step8-2.jpg?v=1585222039)
* The above code results in the output in the highlighted box below, and will remind customers on the order status page about the bluPort they have chosen to collect at. This should tally with a shipping method that indicates "bluPort Self-collection"
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step8-3.jpg?v=1585222039)