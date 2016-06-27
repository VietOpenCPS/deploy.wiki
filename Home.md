### OpenCPS deploy  

### Giới thiệu
* OpenCPS deploy áp dụng các công nghệ mới để triển khai ứng dụng OpenCPS, với mục đích tự động hóa việc triển khai cho việc sử dụng và kiểm thử.  
* Các công nghệ được sử dụng:  
 * Docker  
 * Ansible  
 * Mariadb  
 * ...  

### Các project đang thực hiện  
* Đóng gói ứng dụng OpenCPS sử dụng Docker images để triển khai cho người dùng Offline  
  * Script và hướng dẫn cài đặt OpenCPS bằng Docker theo mô hình All-in-one: Ứng dụng OpenCPS và database cùng chạy trên một container, link triển khai:   
    https://github.com/VietOpenCPS/deploy/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-tri%E1%BB%83n-khai-%E1%BB%A9ng-d%E1%BB%A5ng-OpenCPS-Offline-cho-ng%C6%B0%E1%BB%9Di-d%C3%B9ng-theo-m%C3%B4-h%C3%ACnh-all-in-one,-t%E1%BA%A5t-c%E1%BA%A3-%C4%91%C3%B3ng-g%C3%B3i-trong-m%E1%BB%99t-container
  * Script và hướng dẫn cài đặt ứng OpenCPS bằng Docker theo mô hình 2 container: Ứng dụng OpenCPS và database chạy trên 2 container khác nhau, link triển khai:  
    https://github.com/VietOpenCPS/deploy/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-tri%E1%BB%83n-khai-%E1%BB%A9ng-d%E1%BB%A5ng-OpenCPS-Offline-cho-ng%C6%B0%E1%BB%9Di-d%C3%B9ng-m%C3%B4-h%C3%ACnh-ch%E1%BA%A1y-2-container  
* Sử dụng MariaDB theo mô hình Master/Slave    
  * Script cài đặt MariaDB theo mô hình Master/Slave  
  * Tài liệu hướng dẫn cài đặt MariaDB theo mô hình Master/Slave  
  * Link tham khảo: https://github.com/VietOpenCPS/deploy/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-c%C3%A0i-%C4%91%E1%BA%B7t-MariaDB-theo-m%C3%B4-h%C3%ACnh-Master-Slave  
