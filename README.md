# E-Commerce Mobile App

A React Native (Expo) e-commerce application demonstrating product listing, product details, and shopping cart functionality.

## Features

- ✅ Product listing with images, titles, and prices
- ✅ Product details screen with full information
- ✅ Shopping cart with add/remove/update quantity
- ✅ Cart persistence using AsyncStorage
- ✅ Pull-to-refresh functionality
- ✅ Loading and error states
- ✅ Optimized FlatList rendering
- ✅ TypeScript support
- ✅ Context API for state management

## Setup Instructions

1. Install dependencies:
   ```bash
   npm install
   npm install @react-native-async-storage/async-storage
   ```

2. Start the development server:
   ```bash
   npx expo start
   ```

3. Run on your preferred platform:
   - Press `i` for iOS simulator
   - Press `a` for Android emulator
   - Scan QR code with Expo Go app on your device

## Project Structure

```
e-commerce/
├── app/                    # Expo Router screens (file-based routing)
│   ├── _layout.tsx        # Root layout with navigation stack
│   ├── index.tsx          # Product listing screen
│   ├── product/[id].tsx   # Product details screen (dynamic route)
│   └── cart.tsx           # Shopping cart screen
├── components/            # Reusable UI components
│   ├── ProductCard.tsx   # Product item card component
│   ├── CartItem.tsx      # Cart item component with quantity controls
│   └── LoadingSpinner.tsx # Loading indicator component
├── context/              # React Context providers
│   └── CartContext.tsx   # Cart state management
├── services/             # API and external services
│   └── api.ts           # FakeStore API integration
├── types/               # TypeScript type definitions
│   └── index.ts        # Product, CartItem, and Context types
└── utils/              # Utility functions
    └── storage.ts      # AsyncStorage helpers for cart persistence
```

## Libraries Used

- **expo-router**: File-based routing for navigation
- **@react-native-async-storage/async-storage**: Persistent storage for cart data
- **React Context API**: Global state management for cart
- **TypeScript**: Type safety and better developer experience
- **expo-image**: Optimized image loading (built-in with Expo)

## Technical Decisions

### State Management
- Used Context API instead of Redux/Zustand for simplicity and to meet requirements
- Cart state is managed globally and persists to AsyncStorage

### Navigation
- Expo Router provides file-based routing which is cleaner than React Navigation setup
- Dynamic routes for product details using `[id].tsx`

### Performance Optimizations
- FlatList optimization with `removeClippedSubviews`, `maxToRenderPerBatch`, `getItemLayout`
- Image optimization using Expo's Image component
- Memoization where appropriate

### Persistence
- AsyncStorage used for cart persistence as required
- Cart automatically saves on changes and loads on app start

## API

Uses the [FakeStore API](https://fakestoreapi.com/products) for product data:
- Product listing: `GET /products`
- Product details: `GET /products/:id`

## Assumptions

- All prices are in USD
- Cart persists across app restarts
- No authentication required (assessment scope)
- No checkout payment integration (assessment scope)

## Future Enhancements (Out of Scope)

- User authentication
- Payment integration
- Product search and filtering
- Categories navigation
- Order history
- User reviews
- Favorites/wishlist
