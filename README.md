# Jugaadu 👕

**Jugaadu** is a full-stack ecommerce website for a unisex clothing brand — built from scratch with HTML, Firebase, and Razorpay. Live at **[jugaadu.shop](https://www.jugaadu.shop)**.

This project is open for contributions — whether you're fixing a bug, improving the UI, or adding a new feature, PRs are welcome!

---

## ✨ Features

- 🛍️ Browse and shop unisex clothing collections
- 🔐 User authentication (Firebase Auth)
- 🗄️ Real-time product & order data (Firebase Database)
- 💳 Secure checkout with Razorpay payment integration
- 📱 Responsive design for mobile and desktop
- 🛒 Cart and order management

> _Update this list to match what's actually implemented — add/remove items as needed._

---

## 🖥️ Live Demo

🔗 [www.jugaadu.shop](https://www.jugaadu.shop)

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend / Database | Firebase (Auth + Realtime Database / Firestore) |
| Payments | Razorpay |
| Hosting | _Add your host here (e.g. Firebase Hosting, Netlify, Vercel)_ |

---

## 📂 Project Structure

```
jugaadu/
├── index.html
├── /pages          # Other HTML pages (product, cart, checkout, etc.)
├── /css             # Stylesheets
├── /js              # JavaScript (Firebase config, Razorpay integration, app logic)
├── /assets          # Images, icons, fonts
└── README.md
```

> _Adjust this tree to reflect your actual folder layout._

---

## 🚀 Getting Started

### Prerequisites

- A [Firebase](https://firebase.google.com/) project (Auth + Database enabled)
- A [Razorpay](https://razorpay.com/) account with API keys
- A modern web browser
- (Optional) [VS Code Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) or similar for local development

### Installation

1. **Clone the repo**
   ```bash
   git clone https://github.com/mohse-ai/jugaadu.git
   cd jugaadu
   ```

2. **Add your Firebase config**

   Create/update your Firebase config file (e.g. `js/firebase-config.js`):
   ```js
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT.firebaseapp.com",
     databaseURL: "YOUR_DATABASE_URL",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_PROJECT.appspot.com",
     messagingSenderId: "YOUR_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```

3. **Add your Razorpay key**

   In your checkout script, add your Razorpay key ID:
   ```js
   const options = {
     key: "YOUR_RAZORPAY_KEY_ID",
     // ...other options
   };
   ```

4. **Run locally**

   Open `index.html` with Live Server, or simply open it directly in your browser.

> ⚠️ **Never commit real API keys or secrets.** Use a `.env` or a config file excluded via `.gitignore` for production deployments.

---

## 🤝 Contributing

Contributions are what make open source great. Any contribution you make is **greatly appreciated**.

1. Fork the project
2. Create your feature branch
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. Commit your changes
   ```bash
   git commit -m "Add AmazingFeature"
   ```
4. Push to the branch
   ```bash
   git push origin feature/AmazingFeature
   ```
5. Open a Pull Request

### Ideas to contribute
- 🐛 Bug fixes
- 🎨 UI/UX improvements
- ⚡ Performance optimizations
- 📝 Documentation improvements
- ✅ Tests

Please open an issue first for major changes, so we can discuss what you'd like to change.

---

## 📋 Roadmap

- [ ] Add product search & filters
- [ ] Wishlist feature
- [ ] Order tracking
- [ ] Admin dashboard for inventory management
- [ ] Email notifications on order confirmation

> _Edit this list to reflect your real plans — great for signaling to contributors what's needed._

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

> _Add a LICENSE file to your repo if you haven't already — MIT is a common, contributor-friendly choice._

---

## 📬 Contact

**Mohnish Senapati**

- GitHub: [https://github.com/mohse-ai/jugaadu](https://github.com/mohse-ai/jugaadu)
- Live Site: [www.jugaadu.shop](https://www.jugaadu.shop)

---

<p align="center">Made with ❤️ for Jugaadu</p>
