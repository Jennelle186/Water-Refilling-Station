# Water Refilling Station Ordering System

> A web platform where customers find nearby water refilling stations and place orders, and station owners manage their products and incoming orders.

![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-38B2AC?logo=tailwindcss&logoColor=white)

**Live demo:** [Water Refilling Station](https://next-js-supabase-roan.vercel.app/)

![Water Refilling Station landing page](docs/landing-page.png)

---

## The Problem

Small water refilling businesses usually take orders by phone or text and track them on paper. Customers have no easy way to see which stations are nearby or what they offer.

## Features

### Customers
- Landing page listing registered water refilling stations
- View each station's details and water types
- Add items to a cart and place an order with delivery information
- Printable **PDF invoice** for each order

### Station Owners
- Secure account with login, password reset, and update password
- Create and edit their station profile
- Manage the **water types** and prices they sell
- Dashboard of **all orders for their station**

## Tech Stack

| Layer | Technologies |
|---|---|
| **Framework** | Next.js 14 (App Router, Server Components) |
| **Language** | TypeScript |
| **Backend** | Supabase (PostgreSQL, Auth) |
| **UI** | Tailwind CSS, shadcn/ui, Radix UI, Headless UI, Heroicons |
| **Data tables** | TanStack Table |
| **Documents** | `@react-pdf/renderer` for invoices |

## Technical Highlights

- **Multi-tenant data model**: each station owner sees only their own orders, filtered by their user ID
- **Relational queries** across `orders`, `customers`, `order_items`, and `water_type` in one Supabase call
- **Database views** (`water_station_view`) for clean read models
- **Server-side session checks** decide whether a visitor sees the public landing page or the owner dashboard

## Getting Started

```bash
git clone https://github.com/Jennelle186/Water-Refilling-Station.git
cd Water-Refilling-Station
npm install
```

Create `.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

```bash
npm run dev   # http://localhost:3000
```

## Project Structure

```text
app/
  Orders/              cart, customer info, order form, PDF invoice
  OrdersByStation/     station owner's order dashboard
  water_station/       create / edit station profile
  water-station-list/  public station directory
  waterTypes/          manage products and prices
  login/ reset-password/ update-password/ auth/
components/            shared UI
```

---

Built as a course project for my Master's in Information Technology.
**Author:** Ceed Jennelle Lorenzo · [LinkedIn](https://www.linkedin.com/in/ceed-jennelle-lorenzo-49729a242/)
