# FakeStore API Client

A Python project using Object-Oriented Programming to interact with [FakeStoreAPI](https://fakestoreapi.com/).

## Features
- Fetch users, products, and carts from the API
- Model API data with dedicated classes (`User`, `Product`, `Cart`)
- Select 3 random carts
- For each cart:
  - Retrieve the related user
  - Retrieve the products with quantities
  - Calculate total price
  - Save order info into `Cart_<id>/cart_info.txt`
  - Download and save product images locally

## Technologies
- Python
- `requests`
- `os`
- `random`

## How to Run
1. Install dependencies:
   ```bash
   pip install requests