# Products

**Sidebar:** Business → Products · **URL:** `/orders/stock` · **Module:** Products & Stocks · **Who:** Staff and Managers

What the online shop can sell. Products and stock counts come **live from the IMS** (inventory system); nobody edits stock in CREOMS.

![Products](images/products/products.png)

## On the page

- **From IMS** badge and **Open IMS** button (opens the IMS Finished Products page).
- Tiles: **Sizes on sale**, **Reserved by open orders** (released if the order is cancelled), **Low stock** (below 10 left), **Sold out** (checkout blocks at 0).
- Tabs: In store, All sizes, Low stock, Sold out. Search and filter by what the shop shows and by size.
- Columns: Products, Price, Stocks, Reserved, Shop shows. Click a *reserved* count to see which Orders hold that product.
- The table updates live when the IMS pushes new figures.

## Editing a product

Click a product to open **Edit product**. What CREOMS stores (the IMS keeps its own data):

| Field | Who | Notes |
|---|---|---|
| Shop name | Staff, Managers | Up to 120 characters |
| Image | Staff, Managers | JPG/PNG; required before publishing |
| Description | Staff, Managers | Up to 2,000 characters |
| **Shop price** | **Managers** use **Set price**; Staff use **Request approval…** with a suggested price and reason | The IMS price is unchanged |
| In stock, Reserved, Available online | Nobody | Read-only from the IMS |

**Publish to store** puts the product on the storefront; **Remove from store** takes it off.

## Where stock comes from

The IMS pushes each product's figures to CREOMS (`POST /api/internal/ims-stock`) with a signed token. A push older than the stored one is ignored. Packing an Order deducts stock through the storefront; approved write-offs remove damaged stock. See [[Integrations]].
