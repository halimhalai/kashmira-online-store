# Kashmira Online Store

Online store for scarves, makhna and hijab accessories. Live: https://kashmira.co.in

> Source code is private (client work). This repository shows what the project does.

![Home page](screenshots/home.png)
*Home page*

![Shop](screenshots/shop.png)
*Shop*

![Product page](screenshots/product.png)
*Product page*

![Phone view](screenshots/phone.png)
*Phone view*

![Admin home page editor](screenshots/admin-editor.webp)
*Admin home page editor*

## For customers
- Catalogue with search, sorting and filters
- Dozens of colours per product, each with its own photos
- Coupons and offers such as Buy 1 Get 1
- Sign in with a mobile number and password
- Wishlist, reviews, order history and return requests
- WhatsApp alerts for new launches, only if they opt in

## For the admin
The home page is built from sections the admin controls. They can add, hide and reorder sections, change the theme, preview on desktop and phone, then publish. Earlier versions are saved, so a change can be rolled back. No code change needed.

## Stack
C#, .NET 8, EF Core, MySQL, React, Tailwind CSS

## Architecture

```mermaid
flowchart LR
  C[Customer: mobile number + password] --> F[React + Tailwind storefront]
  F --> API[.NET 8 API] --> DB[(MySQL)]
  AD[Admin editor: sections, theme, preview, versions] --> API
  API -.->|opt-in alerts| WA[WhatsApp]
```

## Project structure (high level)

```text
Kashmira Online Store
|-- Storefront   React + Tailwind: catalogue, offers, wishlist, reviews, orders, returns
|-- Admin        section editor: carousel, banner grid, shelves, reels, gallery
|-- API          .NET 8 + EF Core
`-- Database     MySQL
```
