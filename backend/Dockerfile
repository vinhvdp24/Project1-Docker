# Sử dụng image Node.js phiên bản 18-alpine làm nền tảng
FROM node:18-alpine

# Đặt thư mục làm việc bên trong container là /app
WORKDIR /app

# Sao chép file package.json và package-lock.json để tận dụng cache
COPY package*.json ./

# Cài đặt các dependencies
RUN npm install

# Sao chép toàn bộ source code còn lại
COPY . .

# Mở cổng 10000 mà ứng dụng đang chạy
EXPOSE 10000

# Lệnh để khởi chạy ứng dụng
CMD ["node", "server.js"]
