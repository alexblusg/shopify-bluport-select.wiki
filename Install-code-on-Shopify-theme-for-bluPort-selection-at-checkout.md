# Step 1
* In your Shopify Admin, click on 'Online Store' > 'Themes'
* Under your live theme, click on 'Actions' > 'Edit Code'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step1-1.jpg?v=1585208465)

# Step 2
* Go to the list of files for the theme and click on 'Snippets' section
* Click 'Add a new snippet', name it **bluport-list** and click 'Create snippet'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step2-1.jpg?v=1585208464)
* Go to [this link](https://github.com/alexblusg/shopify-bluport-select/blob/master/bluport-list)
* Copy and paste the entire code into the empty space of the **bluport-list** snippet
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step2-2.jpg?v=1585208464)
* Click 'Save'
![](https://cdn.shopify.com/s/files/1/0121/2235/7822/files/Step2-3.jpg?v=1585208465)

# Step 3 [Optional]
* Make a backup of **cart-template.liquid** by clicking 'Add a new section' and title it **cart-template-original**, then click 'Create section'
* Copy and paste the entire code from **cart-template.liquid** to the new **cart-template-original.liquid** and click 'Save'; **cart-template-original.liquid** will be the original/backup which you can default to if you want to delete our code or revert to the original code easily. 

# Step 4
###  For free Minimal theme
* Go to the list of files for the theme, click on 'Sections' and click on **cart-template.liquid**
* [Optional] 
* On **cart-template.liquid**, press Ctrl-F on your keyboard and type "cart.note" in the search bar
* Paste the following 3 lines of code, in the same position as per the screenshot
>`<!--bluport selection code start-->`<br>
>`{% include 'bluport-list' %}`<br>
>`<!--bluport selection code end-->`