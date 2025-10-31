# WordPress with Remote Database Setup on AWS EC2

This project demonstrates how to deploy a **WordPress website** on an AWS **Web Server EC2 instance** connected to a remote **Database Server EC2 instance**. The setup includes **LVM (Logical Volume Management)** for flexible storage management and **secure network configuration** between the servers.

---

## 🚀 Project Overview

The project consists of:
- A **Web Server (EC2)** hosting Apache and WordPress
- A **Database Server (EC2)** running MySQL/MariaDB
- Secure communication between the two servers over private IPs
- Logical Volume Management (LVM) setup for scalable storage

---

## 🖥️ Step 1: Create EC2 Instances

1. Log in to the **AWS Management Console**.
2. Launch two EC2 instances (Amazon Linux 2 or RHEL 9 recommended):
   - **Web Server:** `webserver`
   - **Database Server:** `dbserver`
3. Assign both instances to the **same VPC** and **same security group** for private networking.
4. Allow SSH access from your IP.

<img width="1279" height="498" alt="Screen Shot 2025-10-29 at 19 37 51" src="https://github.com/user-attachments/assets/5a4537fe-6ce0-424d-b20a-154a4df6b8f2" />


## 💾 Step 2: Attach and Configure Storage (Web Server)

1. Attach **three additional EBS volumes** to the **Web Server EC2** instance.
2. <img width="1272" height="681" alt="Screen Shot 2025-10-28 at 19 53 08" src="https://github.com/user-attachments/assets/6ab591cc-6682-473c-a10b-d529431e5a12" />

3. Confirm disks are attached:
   ```bash
   lsblk
   ```
   <img width="1262" height="442" alt="Screen Shot 2025-10-28 at 20 14 53" src="https://github.com/user-attachments/assets/5f91b2c4-a074-42eb-8cd4-8f33ee6e985c" />

4. Partition each disk using `gdisk` and create new partitions.
5. <img width="1167" height="490" alt="Screen Shot 2025-10-28 at 20 38 36" src="https://github.com/user-attachments/assets/4b83d26f-3e07-4b41-a4bd-9aa0ea68874c" />

6. Create physical volumes:
   ```bash
   sudo pvcreate /dev/xvdf1 /dev/xvdg1 /dev/xvdh1
   ```
7. Create a volume group:
   ```bash
   sudo vgcreate webdata-vg /dev/xvdf1 /dev/xvdg1 /dev/xvdh1
   ```
8. Verify setup:
   ```bash
   sudo vgdisplay
   ```
9. Create logical volumes:
   ```bash
   sudo lvcreate -n app-lv -L 10G webdata-vg
   sudo lvcreate -n logs-lv -L 5G webdata-vg
   ```
10. Format and mount the volumes:
   ```bash
   sudo mkfs.ext4 /dev/webdata-vg/app-lv
   sudo mkfs.ext4 /dev/webdata-vg/logs-lv
   sudo mkdir -p /var/www/html
   sudo mount /dev/webdata-vg/app-lv /var/www/html
   sudo mkdir -p /var/log/httpd
   sudo mount /dev/webdata-vg/logs-lv /var/log/httpd
   ```
11. Make mounts persistent:
   ```bash
   sudo blkid
   sudo vi /etc/fstab
   ```
   Add the UUIDs for both logical volumes.

<img width="956" height="146" alt="Screen Shot 2025-10-28 at 23 07 12" src="https://github.com/user-attachments/assets/a919ed7b-25b9-4507-bfcd-0b289cd109c1" />
<img width="1122" height="135" alt="Screen Shot 2025-10-28 at 23 10 34" src="https://github.com/user-attachments/assets/21029389-cec3-4f08-98b6-da316bdafda9" />

<img width="1257" height="775" alt="Screen Shot 2025-10-28 at 23 12 25" src="https://github.com/user-attachments/assets/118be8d6-1fde-4fc4-bd34-f45b3f892271" />

## 🌐 Step 3: Install and Configure Apache (Web Server)

```bash
sudo yum install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd
```

---

## 🧩 Step 4: Install and Configure WordPress (Web Server)

1. Download and extract WordPress:
   ```bash
   cd /var/www/html
   sudo wget https://wordpress.org/latest.tar.gz
   sudo tar -xvzf latest.tar.gz
   ```
2. Configure WordPress permissions:
   ```bash
   sudo chown -R apache:apache /var/www/html/wordpress
   sudo chmod -R 755 /var/www/html/wordpress
   ```
3. Rename configuration file:
   ```bash
   sudo cp wordpress/wp-config-sample.php wordpress/wp-config.php
   ```
<img width="1232" height="757" alt="Screen Shot 2025-10-29 at 20 56 39" src="https://github.com/user-attachments/assets/e060ee00-9655-4d67-83a6-51625e649d7d" />



## 🗄️ Step 5: Setup the Database Server

1. On the **DB Server EC2**, install MariaDB or MySQL:
   ```bash
   sudo yum install mariadb-server -y
   sudo systemctl enable mariadb
   sudo systemctl start mariadb
   ```
2. Secure installation:
   ```bash
   sudo mysql_secure_installation
   ```
3. Log in as root:
   ```bash
   sudo mysql -u root -p
   ```
4. Create a WordPress database and user:
   ```sql
   CREATE DATABASE wordpress;
   CREATE USER 'wpuser'@'%' IDENTIFIED BY 'StrongPassword!';
   GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'%';
   FLUSH PRIVILEGES;
   ```
5. Edit `/etc/my.cnf` to allow remote connections:
   ```
   bind-address=0.0.0.0
   ```
6. Restart MariaDB:
   ```bash
   sudo systemctl restart mariadb
   ```
<img width="1220" height="583" alt="Screen Shot 2025-10-29 at 21 04 41" src="https://github.com/user-attachments/assets/0b872c7c-1f01-4ca8-a58a-54d0094356f4" />



## 🔒 Step 6: Configure Security Groups

- On the **DB Server**, open **port 3306** but restrict access to the **Web Server’s private IP address (e.g., 172.31.x.x/32)**.
- On the **Web Server**, open **port 80** to allow web traffic (0.0.0.0/0).

<img width="1267" height="585" alt="Screen Shot 2025-10-29 at 21 46 43" src="https://github.com/user-attachments/assets/5dd13011-c939-4860-bc29-f17efbacddde" />



## 🔗 Step 7: Connect WordPress to Remote Database

1. Edit the WordPress config:
   ```bash
   sudo vi /var/www/html/wordpress/wp-config.php
   ```
   Update the following lines:
   ```php
   define('DB_NAME', 'wordpress');
   define('DB_USER', 'wpuser');
   define('DB_PASSWORD', 'StrongPassword!');
   define('DB_HOST', '172.31.xx.xx');  // Private IP of DB Server
   ```
2. Test connection from the Web Server:
   ```bash
   mysql -h 172.31.xx.xx -u wpuser -p
   SHOW DATABASES;
   ```
<img width="1035" height="489" alt="Screen Shot 2025-10-29 at 21 10 09" src="https://github.com/user-attachments/assets/0d541fc3-5859-4a69-8dab-54f636b7f500" />



## 🌍 Step 8: Access WordPress

From your browser, go to:

```
http://<Web-Server-Public-IP>/wordpress/
```

Follow the on-screen setup to complete WordPress installation.
<img width="1253" height="755" alt="Screen Shot 2025-10-31 at 17 51 37" src="https://github.com/user-attachments/assets/827be88d-b8fa-443c-a79b-a6001ee93f4c" />

---
