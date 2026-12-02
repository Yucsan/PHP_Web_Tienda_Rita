# Los Cuadros de Rita 🎨

[Versión en español](README.md)

**Online store for the Peruvian artist Rita Cam**

A real online store project that works as a gallery to exhibit and sell paintings, built with PHP 7, MySQL and Bootstrap 5. Developed by **Fernando Yucsan Chang Cam** for the course module *Backend Development with PHP7 and MySQL*.

## 📸 Project gallery

### 🏠 Home page
<div align="center">
  <img src="assets/imagenes/home.jpg" alt="Home page: hero section" width="800"/>
  <img src="assets/imagenes/3.png" alt="Home page: featured products" width="800"/>
</div>

### 🛒 Shopping
<div align="center">
  <img src="assets/imagenes/17.png" alt="Product catalogue" width="800"/>
  <img src="assets/imagenes/7.png" alt="Shopping cart" width="400"/>
</div>

### 👤 Users
<div align="center">
  <img src="assets/imagenes/6.png" alt="Login form" width="800"/>
  <img src="assets/imagenes/12.png" alt="User profile" width="800"/>
</div>

### 🛡️ Administration panel
<div align="center">
  <img src="assets/imagenes/18.png" alt="Main dashboard" width="800"/>
  <img src="assets/imagenes/19.png" alt="Product management" width="800"/>
  <img src="assets/imagenes/20.png" alt="User management" width="800"/>
</div>

### 📱 Responsive design
<div align="center">
  <img src="assets/imagenes/1.png" alt="Mobile view of the home page" width="200"/>
</div>

---

## 🚀 Main features

### Frontend
- ✅ Responsive design with Bootstrap 5
- ✅ Dynamic main slider with Swiper.js, filled from the database
- ✅ Search
- ✅ Shopping cart with JavaScript and SessionStorage
- ✅ Like system with the Fetch API
- ✅ Sign-up, login and password recovery
- ✅ Editable user profile
- ✅ Message/comment system
- ✅ Dynamic pagination (8 products per page)
- ✅ Purchase process, with simulated card payment

### Backend / dashboard
- ✅ Administration panel
- ✅ User and product management (CRUD)
- ✅ Visual product ordering (drag & drop)
- ✅ Order management
- ✅ Message system
- ✅ Charts with Chart.js
- ✅ Form validation

## 🛠️ Technologies

- **Frontend**: HTML5, CSS3, Bootstrap 5 Beta, JavaScript ES6, Swiper.js, SweetAlert2
- **Backend**: PHP 7, MySQL
- **Dashboard**: Bootstrap 4.6, jQuery, jQuery UI, Chart.js

## 📱 Features in detail

### 🔐 Users
<img src="assets/imagenes/registro.jpg" alt="User system" width="350"/>

- **Simple sign-up**: essential data only, plus email verification
- **Login with remembered session**: 2-year cookie
- **Password recovery**: by email with unique links
- **Editable profile**: personal data, photo, password and address

### 🛒 Shopping cart
<img src="assets/imagenes/13.png" alt="Shopping cart" width="350"/>

- **Managed with JavaScript**: products added and removed dynamically
- **Persistence**: SessionStorage across pages
- **Validation**: no negative quantities
- **Saved orders**: automatic saving

### ❤️ Likes
<img src="assets/imagenes/likes.jpg" alt="Like system" width="350"/>

- Stored in the database through the Fetch API for logged-in users
- LocalStorage for unregistered users
- Filtering with `array_key_exists`
- Updated without reloading the page

### 💳 Purchase process
<img src="assets/imagenes/14.png" alt="Purchase process" width="350"/>

- The address is only requested at the time of purchase
- Payment methods: card (simulated) and cash on delivery
- Automatic email when the order is completed
- Order statuses: saved, on its way, paid

### 🛡️ Administration
<img src="assets/imagenes/dragdrop.jpg" alt="Drag and drop product ordering" width="350"/>

- Dashboard with charts of the most-liked products
- User management: activate and deactivate accounts
- Product ordering by drag & drop with jQuery UI Sortable, compatible with mobile (jQuery UI Touch Punch)
- Replies to user messages

## 🗄️ Database structure

<img src="assets/imagenes/basedatos2.jpg" alt="Database structure" width="350"/>

- **Users**: personal data, addresses, statuses
- **Products**: full information, customisable order
- **Orders**: purchase history
- **Likes**: favourites by user
- **Messages**: enquiries about products
- **Content**: biography and dynamic texts

## 🔧 Installation and setup

**Requirements**: PHP 7.0 or later, MySQL 5.7 or later, a web server (Apache/Nginx), and the `mysqli` extension with mail sending configured.

1. Clone the repository
2. Configure the database in the connection files
3. Import `Base de datos SQL/loscuadrosderita_com_store_db.sql` (test data with fictitious emails; admin login: `admin@example.com` / `demo1234`; the other accounts, `usuarioN@example.com`, use the same password)
4. Configure a mail server for sending emails
5. Adjust the paths in the configuration files

**Development notes**: likes only work on hosting (CORS issue locally). The local URL is set at line 1049 of `productos.php`. SweetAlert2 is loaded through `include()` for early alerts.

## 📊 Project status

**✅ Completed**: frontend, users and authentication, shopping cart, administration panel, purchase process (without a real payment gateway), likes and messages.

**🔄 Pending**
- Control panel for the slider content
- Dynamic editing of the "About me" texts
- CSS improvements for small devices
- Stripe payment integration
- Customisation of SweetAlert2 alerts
- Security improvements in forms

## 📝 Developer's note

*"I consider the project functional. What I am most proud of is the visual product ordering system, which changes the display order simply by dragging and dropping, keeping every feature intact."*

**Fernando Chang**

For questions about the project, contact me through the GitHub repository.
