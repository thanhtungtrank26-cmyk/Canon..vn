# Canon..vn
{
  "name": "amora-shop",
  "version": "1.0.0",
  "description": "Amora Digital Shop",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "multer": "^1.4.5-lts.1"
  }
}
PORT=3000
ADMIN_PASSWORD=admin123
require('dotenv').config();
const express = require('express');
const multer = require('multer');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

// Đảm bảo các thư mục lưu trữ tồn tại
['storage/uploads', 'storage/deliveries', 'uploads'].forEach(dir => {
  if (!fs.existsSync(dir)) fs.mkdirSync(dir, { recursive: true });
});

app.use(express.json());
app.use(express.static('public'));
app.use('/uploads', express.static('uploads'));

// Cấu hình lưu tệp tải lên
const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, 'storage/deliveries/'),
  filename: (req, file, cb) => cb(null, Date.now() + '-' + file.originalname)
});
const upload = multer({ storage });

// Dữ liệu mẫu lưu tạm trên RAM
let products = [
  { id: 1, name: 'Gói Tài Nguyên Thiết Kế VIP', price: 150000, deliveryFile: '' }
];
let orders = [];

// API lấy danh sách sản phẩm
app.get('/api/products', (req, res) => {
  res.json(products);
});

// API Admin thêm sản phẩm & tệp giao hàng
app.post('/api/admin/products', upload.single('file'), (req, res) => {
  const { name, price, password } = req.body;
  if (password !== (process.env.ADMIN_PASSWORD || 'admin123')) {
    return res.status(401).json({ error: 'Sai mật khẩu quản trị' });
  }
  const newProduct = {
    id: Date.now(),
    name,
    price: Number(price),
    deliveryFile: req.file ? req.file.filename : ''
  };
  products.push(newProduct);
  res.json({ success: true, product: newProduct });
});

// API Khách đặt hàng
app.post('/api/orders', (req, res) => {
  const { productId, customerName } = req.body;
  const product = products.find(p => p.id == productId);
  if (!product) return res.status(404).json({ error: 'Không tìm thấy sản phẩm' });

  const order = {
    id: 'ORD-' + Math.floor(1000 + Math.random() * 9000),
    customerName,
    productName: product.name,
    deliveryFile: product.deliveryFile,
    status: 'Đã thanh toán'
  };
  orders.push(order);
  res.json({ success: true, order });
});

// API Tải tệp giao hàng
app.get('/api/download/:filename', (req, res) => {
  const filePath = path.join(__dirname, 'storage/deliveries', req.params.filename);
  if (fs.existsSync(filePath)) {
    res.download(filePath);
  } else {
    res.status(404).send('Tệp không tồn tại.');
  }
});

app.listen(PORT, () => {
  console.log(`Amora Shop đang chạy tại http://localhost:${PORT}`);
});
body { font-family: Arial, sans-serif; max-width: 800px; margin: 40px auto; padding: 0 20px; background: #f9f9fb; color: #333; }
header { display: flex; justify-content: space-between; align-items: center; border-bottom: 2px solid #eee; padding-bottom: 10px; }
.card { background: #fff; padding: 20px; margin: 15px 0; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
button { background: #e91e63; color: white; border: none; padding: 10px 15px; border-radius: 5px; cursor: pointer; }
button:hover { background: #c2185b; }
input { padding: 8px; margin: 5px 0; width: 100%; box-sizing: border-box; }
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Amora Shop</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Amora Shop</h1>
    <a href="/admin.html">Trang Quản Trị</a>
  </header>
  <h2>Danh sách sản phẩm</h2>
  <div id="product-list"></div>
  <div id="order-result"></div>
  <script src="app.js"></script>
</body>
</html>
async function loadProducts() {
  const res = await fetch('/api/products');
  const products = await res.json();
  const container = document.getElementById('product-list');
  container.innerHTML = products.map(p => `
    <div class="card">
      <h3>${p.name}</h3>
      <p>Giá: <strong>${p.price.toLocaleString()} VNĐ</strong></p>
      <button onclick="buyProduct(${p.id})">Mua ngay</button>
    </div>
  `).join('');
}

async function buyProduct(productId) {
  const customerName = prompt('Nhập tên của bạn để nhận hàng:');
  if (!customerName) return;

  const res = await fetch('/api/orders', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ productId, customerName })
  });
  const data = await res.json();
  if (data.success) {
    const downloadLink = data.order.deliveryFile 
      ? `<a href="/api/download/${data.order.deliveryFile}">Tải tệp sản phẩm tại đây</a>` 
      : 'Sản phẩm không đính kèm tệp.';
    document.getElementById('order-result').innerHTML = `
      <div class="card" style="border-left: 4px solid green;">
        <h4>Đặt hàng thành công! Mã đơn: ${data.order.id}</h4>
        <p>${downloadLink}</p>
      </div>
    `;
  }
}

loadProducts();
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Amora Shop - Admin</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Quản Trị Amora Shop</h1>
    <a href="/">Về Trang Chủ</a>
  </header>
  <div class="card">
    <h3>Thêm sản phẩm mới</h3>
    <form id="add-product-form">
      <input type="password" id="password" placeholder="Mật khẩu Admin (mặc định: admin123)" required>
      <input type="text" id="name" placeholder="Tên sản phẩm" required>
      <input type="number" id="price" placeholder="Giá bán (VNĐ)" required>
      <label>Tệp giao hàng cho khách (tùy chọn):</label>
      <input type="file" id="file">
      <button type="submit">Đăng sản phẩm</button>
    </form>
  </div>
  <script src="admin.js"></script>
</body>
</html>
document.getElementById('add-product-form').addEventListener('submit', async (e) => {
  e.preventDefault();
  const formData = new FormData();
  formData.append('password', document.getElementById('password').value);
  formData.append('name', document.getElementById('name').value);
  formData.append('price', document.getElementById('price').value);
  const fileInput = document.getElementById('file');
  if (fileInput.files[0]) {
    formData.append('file', fileInput.files[0]);
  }

  const res = await fetch('/api/admin/products', {
    method: 'POST',
    body: formData
  });
  const data = await res.json();
  if (data.success) {
    alert('Thêm sản phẩm thành công!');
    e.target.reset();
  } else {
    alert(data.error || 'Có lỗi xảy ra');
  }
});

