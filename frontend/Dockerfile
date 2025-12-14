# Sử dụng image Nginx làm web server
FROM nginx:stable-alpine

# Sao chép toàn bộ nội dung của thư mục frontend vào thư mục mặc định của Nginx
COPY . /usr/share/nginx/html

# Mở cổng 80 (cổng mặc định của Nginx)
EXPOSE 80

# Lệnh mặc định của Nginx sẽ tự động chạy để phục vụ các file
CMD ["nginx", "-g", "daemon off;"]
