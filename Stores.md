# Table of Contents
1. [Store Flow Hierarchy](#store-flow-hierarchy)
2. [Store Selection in Navbar](#store-selection-in-navbar)
3. [Listing Products in Ecommerce Page](#listing-products-in-ecommerce-page)

# Store Flow Hierarchy
In the store flow hierarchy, the source folder is represented using (/) and wrapped slashes (/) to denote the folders or components. The higher the index, the more nested or wrapped it is within the lowest index source. For example, the `main.jsx` file, which has an index of 2, is encapsulated inside the `Shop.jsx` file, which has an index of 1.
```
1. Shop.jsx [/contexts/Shop.jsx]
 1.1. ShopReducer.js [/contexts/ShopReducer.js]
2. main.jsx [/main.jsx]
3. App.jsx [/App.jsx]
 3.1. getStore() [/api/store.js]
 3.2. Navbar.jsx [/components/Navbar/index.jsx]
4. ProductTable.jsx [/components/Ecommerce/ProductTable.jsx]
 4.1. getProductsByStoreId() [/api/store.js]
```
___

# Store Selection in Navbar
The following image contains the lists of stores to choose from Navbar.

![image](https://github.com/Zetsy-Store/zetsy-dashboard/assets/102910615/61090157-71c8-4b69-8eb3-3b7bee74e4d7)

Here's the pseudocode for store selection in Navbar.
**1. Store the stores data in store context api [/contexts/Shop.jsx]**
```
//@dev snippet from [/contexts/ShopReducer.js]
export const initialShopState = {
  businessInfo: {},
  customerInfo: {},
  socialInfo: {},
  // @dev shop stores all the stores assigned to the specific user id
  shop: localStorage.getItem("shop")
    ? JSON.parse(localStorage.getItem("shop"))
    : {},
  activeShop: {},
};
```
**2. Step 1 occurs in `App.jsx` while checking if the user already has store or not.**
```
if (isAuthenticated && accessToken) {
  // get shop if user is authenticated
  getStore(accessToken)
    .then((res) => {
      if (res) {
        dispatch({ type: "shop", payload: res });
        dispatch({type: "active-shop", payload: res[0]})
        setHasStore(true);
      } else {
        setHasStore(false);
      }
    })
    .catch((err) => {
     if (err === "Forbidden") {
        toast("Session Expired", { type: "error" });
        setIsAuthenticated(false);
        authDispatch({ type: "logout" });
     }
    });
}
```
Here, the `getStore()` [/api/store.js] function consists of following code.
```
export async function getStore(token) {
  try {
    const user = JSON.parse(localStorage.getItem("user"));
    const response = await axios.get(
      `${import.meta.env.VITE_PRODUCT_MANAGEMENT_URI}/api/v1/store/user/${
        user._id
      }`
      // @note authorization for products are disabled on test
      // {
      //   headers: {
      //     // @note authorization token must include bearer
      //     // e.g. Authorization: `bearer ${token}`,
      //     Authorization: `${token}`,
      //   },
      // }
    );
    const { stores } = response.data;
    return stores;
  } catch (error) {
    throw error.response.data || "Failed to fetch";
  }
}
```
**3. Then, the `getStore()` funtion returns all the store assigned to authenticated user, and if the user has 0 length of stores, it redirects user to create one. The `userId` is passed on the req.params and backend is set as per that.**
```
axios.get(`${import.meta.env.VITE_PRODUCT_MANAGEMENT_URI}/api/v1/store/user/${user._id}`)
```
**4. Now, the returned stores are stored in context in `App.jsx` while checking if user has stores or not.**
```
dispatch({ type: "shop", payload: res });
dispatch({type: "active-shop", payload: res[0]})
```
where the active-shop is automatically index to first store on the array. **Note:** For the user accessibility, the active shop must be the frequently used store as per user.

**5. Finally, Navbar.jsx [/components/Navbar.jsx] calls shop and active shop from the context.**
```
const [{ shop }, dispatchShopData] = useShopContext();
const [activeShop, setActiveShop] = React.useState({});
```
where, activeShop is used within the component for faster change in store for user and at the back it also changes the state of context while changing the store.
```
const handleActiveShop = (shop) => {
  setActiveShop(shop);
  dispatchShopData({ type: "active-shop", payload: shop });
};
```
___
# Listing Products in Ecommerce Page
![image](https://github.com/Zetsy-Store/zetsy-dashboard/assets/102910615/04be1d68-008f-40e9-9314-c3ec90b6461f)
